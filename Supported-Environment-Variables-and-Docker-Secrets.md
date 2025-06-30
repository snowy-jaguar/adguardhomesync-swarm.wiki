## Supported Environment Variables and Docker Secrets

This project wraps [Bakito's AdguardHome-Sync](...) to enable full Docker Swarm compatibility, with a strong emphasis on managing configuration via secrets.

All environment variables listed below can be set in the following ways:

- As traditional environment variables (in upper, lower, or camel case)
- As **Docker Swarm secrets**, either:
  - Using the exact variable name
  - Or prefixed with `ADGUARDHOMESYNC_`

The container's entrypoint will automatically convert secrets to environment variables.

### 🧪 Example Secret Names

- `ORIGIN_URL`
- `origin_url`
- `ADGUARDHOMESYNC_ORIGIN_URL`

For replicas, replace `#` with the replica index: e.g. `REPLICA1_URL`, `REPLICA2_PASSWORD`, etc.

---

## 🔁 Shared and Consolidated Credentials

### Shared Credentials

To avoid duplicating secrets for each replica, you may define:

- `adguardhome-shared-username`
- `adguardhome-shared-password`
- `adguardhomesync-shared-targets` (e.g., `origin,replica1,replica3`)

These will map the same credentials to the listed instances.

### Consolidated Credentials

You can define a single secret with newline-separated values:

```bash
<username>
<password>
```

Named like:

- `origin-credentials`
- `replica2-credentials`
- `replica99-credentials`

The container will parse these to set `<INSTANCE>_USERNAME` and `<INSTANCE>_PASSWORD`.

---

## 🔒 Secret Hierarchy and Resolution Order

Secrets and environment variables are resolved in the following order (highest priority first):

1. Explicit `*_USERNAME` / `*_PASSWORD` values (env vars or secrets)
2. Shared credentials (if listed in `ADGUARDHOMESYNC_SHARED_TARGETS`)
3. Consolidated credentials (e.g. `origin-credentials`, `replica1-credentials`)

You can override shared or consolidated credentials by explicitly setting individual secrets.

---

## 🧩 Secrets Mapping Table

| Secret Name                      | Maps To Environment Variables            | Notes                                               |
| -------------------------------- | ---------------------------------------- | --------------------------------------------------- |
| `origin-credentials`             | `ORIGIN_USERNAME`, `ORIGIN_PASSWORD`     | Newline-separated: `<user>\n<pass>`                 |
| `replica1-credentials`           | `REPLICA1_USERNAME`, `REPLICA1_PASSWORD` | Supports any `REPLICA#` index                       |
| `adguardhome-shared-username`    | `*_USERNAME` for listed targets          | Requires `adguardhomesync-shared-targets`           |
| `adguardhome-shared-password`    | `*_PASSWORD` for listed targets          | Requires `adguardhomesync-shared-targets`           |
| `adguardhomesync-shared-targets` | (list)                                   | Comma-separated: `origin,replica1,replica2`         |
| `ORIGIN_USERNAME`, etc.          | Direct variable mapping                  | Case-insensitive, `ADGUARDHOMESYNC_` prefix allowed |

---

## Environment Variables Table

| Name                             | Type   | Description                          | Deprecated (in vX.X.X) | Replacement                      |
| -------------------------------- | ------ | ------------------------------------ | ----------------------- | -------------------------------- |
| ORIGIN_URL                      | string | URL of AdGuard Home origin instance  |                         |                                  |
| ORIGIN_WEBURL                  | string | Deprecated: Web UI URL               | ✅ (v0.6.0)              | ORIGIN_WEB_URL                  |
| ORIGIN_WEB_URL                 | string | Web UI URL                           |                         |                                  |
| ORIGIN_APIPATH                 | string | Deprecated: API base path            | ✅ (v0.6.0)              | ORIGIN_API_PATH                 |
| ORIGIN_API_PATH                | string | API base path                        |                         |                                  |
| ORIGIN_USERNAME                 | string | Username for the origin instance     |                         |                                  |
| ORIGIN_PASSWORD                 | string | Password for the origin instance     |                         |                                  |
| ORIGIN_COOKIE                   | string | Authentication cookie                |                         |                                  |
| ORIGIN_REQUEST_HEADERS         | map    | Extra headers as `key:value` pairs   |                         |                                  |
| ORIGIN_INSECURE_SKIP_VERIFY   | bool   | Skip TLS verification                |                         |                                  |
| ORIGIN_AUTO_SETUP              | bool   | Auto-setup origin if not initialized |                         |                                  |
| ORIGIN_INTERFACE_NAME          | string | Network interface name               |                         |                                  |
| ORIGIN_DHCP_SERVER_ENABLED    | bool   | Enable DHCP server                   |                         |                                  |
| REPLICA#_URL                    | string | Replica URL                          |                         |                                  |
| REPLICA_WEBURL                 | string | Deprecated: Replica Web UI URL       | ✅ (v0.6.0)              | REPLICA#_WEB_URL                |
| REPLICA#_WEB_URL               | string | Replica Web UI URL                   |                         |                                  |
| REPLICA_APIPATH                | string | Deprecated: Replica API path         | ✅ (v0.6.0)              | REPLICA#_API_PATH               |
| REPLICA#_API_PATH              | string | Replica API path                     |                         |                                  |
| REPLICA#_USERNAME               | string | Replica username                     |                         |                                  |
| REPLICA#_PASSWORD               | string | Replica password                     |                         |                                  |
| REPLICA#_COOKIE                 | string | Replica auth cookie                  |                         |                                  |
| REPLICA#_REQUEST_HEADERS       | map    | Replica headers                      |                         |                                  |
| REPLICA_INSECURE_SKIP_VERIFY  | bool   | Deprecated: skip TLS check           | ✅ (v0.6.0)              | REPLICA#_INSECURE_SKIP_VERIFY   |
| REPLICA#_INSECURE_SKIP_VERIFY | bool   | Skip TLS check                       |                         |                                  |
| REPLICA_AUTOSETUP              | bool   | Deprecated: auto-init replica        | ✅ (v0.6.0)              | REPLICA#_AUTO_SETUP             |
| REPLICA#_AUTO_SETUP            | bool   | Auto-init replica                    |                         |                                  |
| REPLICA_INTERFACENAME          | string | Deprecated: Interface name           | ✅ (v0.6.0)              | REPLICA#_INTERFACE_NAME         |
| REPLICA#_INTERFACE_NAME        | string | Interface name                       |                         |                                  |
| REPLICA#_DHCP_SERVER_ENABLED  | bool   | DHCP server toggle                   |                         |                                  |
| CRON                             | string | Cron expression for sync interval    |                         |                                  |
| RUNONSTART                      | bool   | Deprecated: run on container start   | ✅ (v0.6.0)              | RUN_ON_START                    |
| RUN_ON_START                   | bool   | Run on container start               |                         |                                  |
| PRINTCONFIGONLY                 | bool   | Deprecated: print config then exit   | ✅ (v0.6.0)              | PRINT_CONFIG_ONLY               |
| PRINT_CONFIG_ONLY              | bool   | Print config then exit               |                         |                                  |
| CONTINUEONERROR                 | bool   | Deprecated: continue on error        | ✅ (v0.6.0)              | CONTINUE_ON_ERROR               |
| CONTINUE_ON_ERROR              | bool   | Continue if sync errors occur        |                         |                                  |
| API_PORT                        | int    | API port                             |                         |                                  |
| API_USERNAME                    | string | AdGuard Sync API username            |                         |                                  |
| API_PASSWORD                    | string | AdGuard Sync API password            |                         |                                  |
| API_DARKMODE                    | bool   | Deprecated: dark mode                | ✅ (v0.6.0)              | API_DARK_MODE                   |
| API_DARK_MODE                  | bool   | Dark mode for UI                     |                         |                                  |
| API_METRICS_ENABLED            | bool   | Enable Prometheus metrics            |                         |                                  |
| API_METRICS_SCRAPE_INTERVAL   | int64  | Metrics polling interval             |                         |                                  |
| API_METRICS_QUERY_LOG_LIMIT  | int    | Max query log entries for metrics    |                         |                                  |
| API_TLS_CERT_DIR              | string | TLS cert directory                   |                         |                                  |
| API_TLS_CERT_NAME             | string | TLS cert filename                    |                         |                                  |
| API_TLS_KEY_NAME              | string | TLS key filename                     |                         |                                  |
| FEATURES_DNS_ACCESSLISTS       | bool   | Deprecated: DNS ACLs                 | ✅ (v0.6.0)              | FEATURES_DNS_ACCESS_LISTS       |
| FEATURES_DNS_ACCESS_LISTS     | bool   | Sync DNS ACLs                        |                         |                                  |
| FEATURES_DNS_SERVERCONFIG      | bool   | Deprecated: DNS server config        | ✅ (v0.6.0)              | FEATURES_DNS_SERVER_CONFIG      |
| FEATURES_DNS_SERVER_CONFIG    | bool   | Sync DNS server configuration        |                         |                                  |
| FEATURES_DNS_REWRITES          | bool   | Sync DNS rewrites                    |                         |                                  |
| FEATURES_DHCP_SERVERCONFIG     | bool   | Deprecated: DHCP config              | ✅ (v0.6.0)              | FEATURES_DHCP_SERVER_CONFIG     |
| FEATURES_DHCP_SERVER_CONFIG   | bool   | Sync DHCP config                     |                         |                                  |
| FEATURES_DHCP_STATICLEASES     | bool   | Deprecated: DHCP static leases       | ✅ (v0.6.0)              | FEATURES_DHCP_STATIC_LEASES     |
| FEATURES_DHCP_STATIC_LEASES   | bool   | Sync DHCP static leases              |                         |                                  |
| FEATURES_GENERALSETTINGS       | bool   | Deprecated: General settings         | ✅ (v0.6.0)              | FEATURES_GENERAL_SETTINGS       |
| FEATURES_GENERAL_SETTINGS      | bool   | Sync general settings                |                         |                                  |
| FEATURES_QUERYLOGCONFIG        | bool   | Deprecated: Query log config         | ✅ (v0.6.0)              | FEATURES_QUERY_LOG_CONFIG       |
| FEATURES_QUERY_LOG_CONFIG     | bool   | Sync query log options               |                         |                                  |
| FEATURES_STATSCONFIG           | bool   | Deprecated: Stats config             | ✅ (v0.6.0)              | FEATURES_STATS_CONFIG           |
| FEATURES_STATS_CONFIG          | bool   | Sync stats config                    |                         |                                  |
| FEATURES_CLIENTSETTINGS        | bool   | Deprecated: Client settings          | ✅ (v0.6.0)              | FEATURES_CLIENT_SETTINGS        |
| FEATURES_CLIENT_SETTINGS       | bool   | Sync client-specific settings        |                         |                                  |
| FEATURES_SERVICES               | bool   | Sync services config                 |                         |                                  |
| FEATURES_FILTERS                | bool   | Sync filtering rules                 |                         |                                  |
| FEATURES_THEME                  | bool   | Sync UI theme                        |                         |                                  |
