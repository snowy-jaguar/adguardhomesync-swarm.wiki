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
<username>\n<password>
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

| Name                             | Type   | Description                          | Deprecated | Replacement                      | Deprecated In |
| -------------------------------- | ------ | ------------------------------------ | ---------- | -------------------------------- | ------------- |
| ORIGIN\_URL                      | string | URL of AdGuard Home origin instance  |            |                                  |               |
| ORIGIN\_WEB\_URL                 | string | Web UI URL                           | ✅          | ORIGIN\_WEB\_URL                 | v0.6.0        |
| ORIGIN\_API\_PATH                | string | API base path                        | ✅          | ORIGIN\_API\_PATH                | v0.6.0        |
| ORIGIN\_USERNAME                 | string | Username for the origin instance     |            |                                  |               |
| ORIGIN\_PASSWORD                 | string | Password for the origin instance     |            |                                  |               |
| ORIGIN\_COOKIE                   | string | Authentication cookie                |            |                                  |               |
| ORIGIN\_REQUEST\_HEADERS         | map    | Extra headers as `key:value` pairs   |            |                                  |               |
| ORIGIN\_INSECURE\_SKIP\_VERIFY   | bool   | Skip TLS verification                | ✅          | ORIGIN\_INSECURE\_SKIP\_VERIFY   | v0.6.0        |
| ORIGIN\_AUTO\_SETUP              | bool   | Auto-setup origin if not initialized |            |                                  |               |
| ORIGIN\_INTERFACE\_NAME          | string | Network interface name               |            |                                  |               |
| ORIGIN\_DHCP\_SERVER\_ENABLED    | bool   | Enable DHCP server                   |            |                                  |               |
| REPLICA#\_URL                    | string | Replica URL                          |            |                                  |               |
| REPLICA#\_WEB\_URL               | string | Replica Web UI URL                   | ✅          | REPLICA#\_WEB\_URL               | v0.6.0        |
| REPLICA#\_API\_PATH              | string | Replica API path                     | ✅          | REPLICA#\_API\_PATH              | v0.6.0        |
| REPLICA#\_USERNAME               | string | Replica username                     |            |                                  |               |
| REPLICA#\_PASSWORD               | string | Replica password                     |            |                                  |               |
| REPLICA#\_COOKIE                 | string | Replica auth cookie                  |            |                                  |               |
| REPLICA#\_REQUEST\_HEADERS       | map    | Replica headers                      |            |                                  |               |
| REPLICA#\_INSECURE\_SKIP\_VERIFY | bool   | Skip TLS check                       | ✅          | REPLICA#\_INSECURE\_SKIP\_VERIFY | v0.6.0        |
| REPLICA#\_AUTO\_SETUP            | bool   | Auto-init replica                    | ✅          | REPLICA#\_AUTO\_SETUP            | v0.6.0        |
| REPLICA#\_INTERFACE\_NAME        | string | Interface name                       | ✅          | REPLICA#\_INTERFACE\_NAME        | v0.6.0        |
| REPLICA#\_DHCP\_SERVER\_ENABLED  | bool   | DHCP server toggle                   |            |                                  |               |
| CRON                             | string | Cron expression for sync interval    |            |                                  |               |
| RUN\_ON\_START                   | bool   | Run on container start               | ✅          | RUN\_ON\_START                   | v0.6.0        |
| PRINT\_CONFIG\_ONLY              | bool   | Print config then exit               | ✅          | PRINT\_CONFIG\_ONLY              | v0.6.0        |
| CONTINUE\_ON\_ERROR              | bool   | Continue if sync errors occur        | ✅          | CONTINUE\_ON\_ERROR              | v0.6.0        |
| API\_PORT                        | int    | API port                             |            |                                  |               |
| API\_USERNAME                    | string | AdGuard Sync API username            |            |                                  |               |
| API\_PASSWORD                    | string | AdGuard Sync API password            |            |                                  |               |
| API\_DARK\_MODE                  | bool   | Dark mode for UI                     | ✅          | API\_DARK\_MODE                  | v0.6.0        |
| API\_METRICS\_ENABLED            | bool   | Enable Prometheus metrics            |            |                                  |               |
| API\_METRICS\_SCRAPE\_INTERVAL   | int64  | Metrics polling interval             |            |                                  |               |
| API\_METRICS\_QUERY\_LOG\_LIMIT  | int    | Max query log entries for metrics    |            |                                  |               |
| API\_TLS\_CERT\_DIR              | string | TLS cert directory                   |            |                                  |               |
| API\_TLS\_CERT\_NAME             | string | TLS cert filename                    |            |                                  |               |
| API\_TLS\_KEY\_NAME              | string | TLS key filename                     |            |                                  |               |
| FEATURES\_DNS\_ACCESS\_LISTS     | bool   | Sync DNS ACLs                        | ✅          | FEATURES\_DNS\_ACCESS\_LISTS     | v0.6.0        |
| FEATURES\_DNS\_SERVER\_CONFIG    | bool   | Sync DNS server configuration        | ✅          | FEATURES\_DNS\_SERVER\_CONFIG    | v0.6.0        |
| FEATURES\_DNS\_REWRITES          | bool   | Sync DNS rewrites                    |            |                                  |               |
| FEATURES\_DHCP\_SERVER\_CONFIG   | bool   | Sync DHCP config                     | ✅          | FEATURES\_DHCP\_SERVER\_CONFIG   | v0.6.0        |
| FEATURES\_DHCP\_STATIC\_LEASES   | bool   | Sync DHCP static leases              | ✅          | FEATURES\_DHCP\_STATIC\_LEASES   | v0.6.0        |
| FEATURES\_GENERAL\_SETTINGS      | bool   | Sync general settings                | ✅          | FEATURES\_GENERAL\_SETTINGS      | v0.6.0        |
| FEATURES\_QUERY\_LOG\_CONFIG     | bool   | Sync query log options               | ✅          | FEATURES\_QUERY\_LOG\_CONFIG     | v0.6.0        |
| FEATURES\_STATS\_CONFIG          | bool   | Sync stats config                    | ✅          | FEATURES\_STATS\_CONFIG          | v0.6.0        |
| FEATURES\_CLIENT\_SETTINGS       | bool   | Sync client-specific settings        | ✅          | FEATURES\_CLIENT\_SETTINGS       | v0.6.0        |
| FEATURES\_SERVICES               | bool   | Sync services config                 |            |                                  |               |
| FEATURES\_FILTERS                | bool   | Sync filtering rules                 |            |                                  |               |
| FEATURES\_THEME                  | bool   | Sync UI theme                        |            |                                  |               |