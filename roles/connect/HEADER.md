[[_TOC_]]

# Ansible Role to install Posit Connect

Highlights

- Smart restarts on configuration file changes
- Support for multiple authentication providers (PAM, OAuth2/OIDC, SAML, LDAP)
- Artifactory support for air-gapped environments
- Automatic secure-cookie-key generation
- Modular gcfg configuration templating

## Outbound Connectivity

| Purpose                                 | URL                                                                     | Note                                                  |
| --------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------- |
| Download Posit Connect                  | <https://cdn.posit.co>                                                  | Unless using Artifactory                              |
| Download R interpreter (arm64)          | <https://devxy-r-builds.fsn1.your-objectstorage.com>                    | Optional dependency: `devxy.data_science_core.r`      |
| Download R interpreter (amd64)          | <https://cdn.posit.co>                                                  | Optional dependency: `devxy.data_science_core.r`      |
| Infer latest release & Download release | <https://api.github.com/repos/quarto-dev/quarto-cli>                    | Optional dependency: `devxy.data_science_core.quarto` |
| Download miniconda                      | <https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh> | Optional dependency: `devxy.data_science_core.python` |
| Download Python                         | <https://repo.anaconda.com>                                             | Optional dependency: `devxy.data_science_core.python` |

## Logging and Data Retention

The role writes the audit log and the content log to files by default, in addition to the service and access logs.
It installs `logrotate` and manages `/etc/logrotate.d/rstudio-connect`, replacing the file the Connect package ships.
Each log set to an absolute file path gets its own rotation entry, so moving a log through the `connect_logging_*` variables keeps it rotated.
Set `connect_logrotate_enabled: false` to leave rotation to the package or to your own configuration.
A Connect package upgrade may overwrite the file, and the next role run restores it.

### Log files

| Log                  | Location (role default)                                        | Content                                                   | Retention (role default)                                          | Controlled by                                                    |
| -------------------- | -------------------------------------------------------------- | --------------------------------------------------------- | ----------------------------------------------------------------- | ---------------------------------------------------------------- |
| Service log          | `/var/log/rstudio/rstudio-connect/rstudio-connect.log`         | Server events, warnings and errors                        | Rotated daily, 180 files kept (6 months), compressed              | `connect_logging_service_log`, `connect_logrotate_service_log_*` |
| Access log           | `/var/log/rstudio/rstudio-connect/rstudio-connect.access.log`  | HTTP requests: client IP, user, timestamp, path, status   | Rotated daily, 180 files kept (6 months), compressed              | `connect_logging_access_log`, `connect_logrotate_access_log_*`   |
| Audit log            | `/var/log/rstudio/rstudio-connect/rstudio-connect.audit.log`   | Audit events in JSON: actor, action, target, timestamp    | Rotated monthly, 12 files kept (12 months), compressed            | `connect_logging_audit_log`, `connect_logrotate_audit_log_*`     |
| Content log          | `/var/log/rstudio/rstudio-connect/rstudio-connect.content.log` | stdout and stderr of content processes                    | Rotated daily or at 500 MB, 180 files kept (6 months), compressed | `connect_logging_content_log`, `connect_logrotate_content_log_*` |
| Job and process logs | `/var/lib/rstudio-connect/jobs/`                               | stdout and stderr of every content process, render, build | 30 days, or the newest 1000 jobs per content item                 | Connect defaults `Jobs.OldestCompleted`, `Jobs.MaxCompleted`     |

The content log needs Connect 2026.03.0 or later; set `connect_logging_content_log: ''` for older versions.
Content output can include whatever an application prints, including personal data, so review the content log retention against your data protection requirements.
The 500 MB limit takes effect at the next logrotate run, which is daily on most systems.
A rotation triggered by the size limit counts toward the 180 kept files, so a content log that often exceeds 500 MB covers less than 6 months.

### Data in the Connect database

| Data                                  | Content                                                    | Retention                                   | Controlled by                                    |
| ------------------------------------- | ---------------------------------------------------------- | ------------------------------------------- | ------------------------------------------------ |
| Audit entries                         | User, group, content and settings changes, with actor      | Indefinitely, cannot be disabled            | Not configurable                                 |
| Instrumentation (usage) data          | Content visits and Shiny sessions per user, with timestamp | Indefinitely, also after content is deleted | `connect_metrics_instrumentation_data_retention` |
| SQLite backups (SQLite provider only) | Full copy of the database, taken every 24 h                | 3 backups                                   | Connect default `SQLite.BackupRetentionLimit`    |

`connect_metrics_instrumentation_data_retention` (for example `730d`) deletes older usage data permanently.
Connect applies it only when it runs schema migrations during an upgrade, not continuously.

### Metrics and telemetry

Legacy RRD resource metrics (deprecated since Connect 2026.03.0) are stored under `/var/lib/rstudio-connect/metrics` with no documented retention limit.
With `connect_otel_enabled`, Connect also persists OpenTelemetry signals under `/var/log/rstudio/rstudio-connect/otelsignals`, rotated at 50 MB and kept for at most 30 days or 5 files.
Data sent to an OTLP endpoint or scraped by Prometheus (`connect_metrics_prometheus_listen`) is retained according to that external system.

Sources: [Logging](https://docs.posit.co/connect/admin/logging/), [Auditing](https://docs.posit.co/connect/admin/auditing/), [Operational metrics](https://docs.posit.co/connect/admin/operational-metrics/), [Configuration appendix](https://docs.posit.co/connect/admin/appendix/configuration/).

## Example Configuration

### Basic Installation with Password Authentication

```yaml
- hosts: connect_servers
  roles:
    - role: devxy.posit.connect
      vars:
        connect_general_version: '2025.12.1'
        connect_auth_provider: password
```

### OAuth2/OIDC Authentication (e.g., Azure AD, Okta)

```yaml
- hosts: connect_servers
  roles:
    - role: devxy.posit.connect
      vars:
        connect_general_version: '2025.12.1'
        connect_auth_provider: oauth2
        connect_auth_oauth2_client_id: 'your-client-id'
        connect_auth_oauth2_client_secret: '{{ vault_oauth2_secret }}'
        connect_auth_oauth2_openid_issuer: 'https://login.microsoftonline.com/your-tenant-id/v2.0'
        connect_auth_oauth2_register_on_first_login: true
```

### SAML Authentication

```yaml
- hosts: connect_servers
  roles:
    - role: devxy.posit.connect
      vars:
        connect_general_version: '2025.12.1'
        connect_auth_provider: saml
        connect_auth_saml_idp_metadata_url: 'https://idp.example.com/metadata'
        connect_auth_saml_sp_entity_id: 'https://connect.example.com'
```

### LDAP Authentication

```yaml
- hosts: connect_servers
  roles:
    - role: devxy.posit.connect
      vars:
        connect_general_version: '2025.12.1'
        connect_auth_provider: ldap
        connect_auth_ldap_server_address: 'ldaps://ldap.example.com:636'
        connect_auth_ldap_bind_dn: 'cn=service-account,ou=services,dc=example,dc=com'
        connect_auth_ldap_bind_password: '{{ vault_ldap_password }}'
        connect_auth_ldap_user_search_base_dn: 'ou=users,dc=example,dc=com'
```

### Full Stack with R, Python, and PostgreSQL

```yaml
- hosts: connect_servers
  roles:
    - role: devxy.data_science_core.r
      vars:
        r_version: '4.4.2'
    - role: devxy.data_science_core.python
      vars:
        python_version: '3.12'
    - role: devxy.posit.connect
      vars:
        connect_general_version: '2025.12.1'
        connect_r_executables:
          - /opt/R/4.4.2/bin/R
        connect_python_executables:
          - /opt/python/3.12/bin/python3
        connect_database_provider: postgres
        connect_database_host: 'postgres.example.com'
        connect_database_name: 'rsconnect'
        connect_database_username: 'rsconnect'
        connect_database_password: '{{ vault_db_password }}'
```

### Artifactory Download (Air-Gapped Environments)

```yaml
- hosts: connect_servers
  roles:
    - role: devxy.posit.connect
      vars:
        connect_general_version: '2025.12.1'
        connect_artifactory_enabled: true
        connect_artifactory_base_url: 'https://artifactory.example.com/artifactory'
        connect_artifactory_repository: 'posit-local'
        connect_artifactory_connect_path: 'connect'
        connect_artifactory_username: '{{ vault_artifactory_user }}'
        connect_artifactory_password: '{{ vault_artifactory_password }}'
```

### Behind a Reverse Proxy (SSL Termination)

```yaml
- hosts: connect_servers
  roles:
    - role: devxy.posit.connect
      vars:
        connect_general_version: '2025.12.1'
        connect_server_address: 'https://connect.example.com'
        connect_http_listen: ':3939'
        connect_http_force_secure: true
        connect_http_no_warning: true
```
