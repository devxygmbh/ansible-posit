[[_TOC_]]

# Ansible Role to install Posit Workbench

✨️ Highlights

- Creation of localhost SSL certificates for secure launcher communication (via `mkcert`)
- Automatic encoding of secrets
- Idempotent creation of `secure-cookie-key` and `session-rpc-key`
- Smart restarts on configuration file changes

## Outbound Connectivity

| Purpose                                 | URL                                                                     | Note                                                  |
| --------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------- |
| Download Workbench                      | <https://s3.amazonaws.com>                                              |                                                       |
| Installation of additional fonts        | <https://github.com/>                                                   |                                                       |
| Download of `mkcert`                    | <https://dl.filippo.io>                                                 | to create self-signed certs for localhost             |
| Download of Jupyter packages            | <https://pipy.org>                                                      |                                                       |
| Download R interpreter (arm64)          | <https://devxy-r-builds.fsn1.your-objectstorage.com>                    | Optional dependency: `devxy.data_science_core.r`      |
| Download R interpreter (amd64)          | <https://cdn.posit.co>                                                  | Optional dependency: `devxy.data_science_core.r`      |
| Infer latest release & Download release | <https://api.github.com/repos/quarto-dev/quarto-cli>                    | Optional dependency: `devxy.data_science_core.quarto` |
| Download miniconda                      | <https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh> | Optional dependency: `devxy.data_science_core.python` |
| Download Python                         | <https://repo.anaconda.com>                                             | Optional dependency: `devxy.data_science_core.python` |

## Logging and Data Retention

The role turns on the HTTP access log, console input auditing and session auditing by default, and keeps logs for 6 months.
Workbench rotates its own logs through `logging.conf`: each log rotates daily or at 5 MB, and rotated files are deleted after 180 days.
The HTTP access and error logs are written by Workbench's built-in nginx, which `logging.conf` does not cover, so the role installs `logrotate` and manages `/etc/logrotate.d/rstudio-server` for them.
Set `workbench_logrotate_enabled: false` to leave those two files unrotated or to rotate them yourself.

### Log files

| Log             | Location (role default)                                       | Content                                                                                | Retention (role default)                             | Controlled by                                                          |
| --------------- | ------------------------------------------------------------- | -------------------------------------------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------------------------- |
| Server logs     | `/var/log/rstudio/rstudio-server/` (`rserver.log` and others) | Server events, warnings and errors                                                     | Rotated daily or at 5 MB, deleted after 180 days     | `workbench_logging_*`                                                  |
| Launcher logs   | `/var/log/rstudio/launcher/`                                  | Launcher and plugin events, warnings and errors                                        | Rotated daily or at 5 MB, deleted after 180 days     | `workbench_logging_*`                                                  |
| Session logs    | `~/.local/share/rstudio/log/` in each user's home             | IDE session events, warnings and errors                                                | Rotated daily or at 5 MB, deleted after 180 days     | `workbench_logging_*`                                                  |
| HTTP access log | `/var/log/rstudio/rstudio-server/rserver-http-access.log`     | Requests: client IP, timestamp, request line, status, referer, user agent              | Rotated daily, 180 files kept (6 months), compressed | `workbench_server_server_access_log`, `workbench_logrotate_http_log_*` |
| HTTP error log  | `/var/log/rstudio/rstudio-server/rserver-http-error.log`      | nginx warnings and errors                                                              | Rotated daily, 180 files kept (6 months), compressed | `workbench_logrotate_http_log_*`                                       |
| Console audit   | `/var/lib/rstudio-server/audit/r-console/`, one file per user | Commands users type in R and Positron consoles, with user and timestamp                | Rolled over at 50 MB per user, 6 months kept         | `workbench_server_monitor_audit_r_console*`                            |
| Session audit   | `/var/lib/rstudio-server/audit/r-sessions/r-sessions.csv`     | Logins, logouts, failed logins, session start, suspend and exit, uploads and downloads | Up to 1 GB, 13 months kept                           | `workbench_server_monitor_audit_r_sessions*`                           |

Console auditing records input only.
Set `workbench_server_monitor_audit_r_console: all` to also record console output, which can include data the code prints, or `none` to turn it off.
Posit recommends keeping 13 months of session audit data with named user licenses, so the role keeps that default.

### Data in the Workbench databases

| Data                                   | Content                                                    | Retention                                     | Controlled by                        |
| -------------------------------------- | ---------------------------------------------------------- | --------------------------------------------- | ------------------------------------ |
| Audit database (`audit-database.conf`) | Session and job history per user: IDE, project, timestamps | Indefinitely, no documented retention setting | `workbench_audit_database_*`         |
| Local launcher jobs                    | Job records and unspecified job output                     | 24 hours after the job completes              | Workbench default `job-expiry-hours` |
| Monitor data (RRD)                     | CPU and memory metrics per server and user                 | No documented retention limit                 | `workbench_server_monitor_*`         |

Sources: [Logging](https://docs.posit.co/ide/server-pro/admin/server_management/logging.html), [Auditing](https://docs.posit.co/ide/server-pro/admin/auditing_and_monitoring/auditing_configuration.html), [Audit database](https://docs.posit.co/ide/server-pro/admin/database/audit/database.html), [Local launcher plugin](https://docs.posit.co/ide/server-pro/admin/job_launcher/local_plugin.html), [rserver.conf reference](https://docs.posit.co/ide/server-pro/admin/reference/rserver_conf.html).
