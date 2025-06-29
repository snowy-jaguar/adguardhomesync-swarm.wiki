# Linux & Mac
```bash
export LOG_LEVEL=info
export ORIGIN_URL=https://192.168.1.2:3000
export ORIGIN_USERNAME=username
export ORIGIN_PASSWORD=password
# export ORIGIN_COOKIE=Origin-Cookie-Name=CCCOOOKKKIIIEEE
export REPLICA1_URL=http://192.168.1.3
export REPLICA1_USERNAME=username
export REPLICA1_PASSWORD=password
# export REPLICA_COOKIE=Replica-Cookie-Name=CCCOOOKKKIIIEEE

# run once
adguardhomesync-swarm run

# run as daemon
adguardhome-sync run --cron "0 */2 * * *"
```

## Systemd Service

> Verified on Ubuntu Linux 24.04

Assume you have downloaded the the `adguardhomesync-swarm` binary to `/opt/adguardhomesync-swarm`.

Create systemd service file `/opt/adguardhomesync-swarm/adguardhomesync-swarm.service`:

```
[Unit]
Description = AdGuardHome Sync (Swarm)
After = network.target

[Service]
ExecStart = /opt/adguardhomesync-swarm/adguardhomesync-swarm --config /opt/adguardhomesync-swarm/adguardhomesync-swarm.yaml run

[Install]
WantedBy = multi-user.target

```

Create a configuration file `/opt/adguardhomesync-swarm/adguardhomesync-swarm.yaml`, please follow [Config file](#config-file-1)
section below for details.

Install and enable service:

```bash
sudo cp /opt/adguardhomesync-swarm/adguardhomesync-swarm.service /etc/systemd/system/

sudo systemctl enable adguardhomesync-swarm.service

sudo systemctl start adguardhomesync-swarm.service

```

Then you can check the status:

```bash
sudo systemctl status adguardhomesync-swarm.service

```

If web UI has been enabled in configuration (default port is 8080), can also check the status via
`http://<server-IP>:8080`

# Windows
Windows

```bash
@ECHO OFF
@TITLE AdGuardHomeSyn-Swarm

REM set LOG_LEVEL=debug
set LOG_LEVEL=info
REM set LOG_LEVEL=warn
REM set LOG_LEVEL=error

set ORIGIN_URL=http://192.168.1.2:3000
set ORIGIN_USERNAME=username
set ORIGIN_PASSWORD=password
# set ORIGIN_COOKIE=Origin-Cookie-Name=CCCOOOKKKIIIEEE

set REPLICA1_URL=http://192.168.2.2:3000
set REPLICA1_USERNAME=username
set REPLICA1_PASSWORD=password
# set REPLICA1_COOKIE=Replica-Cookie-Name=CCCOOOKKKIIIEEE

set FEATURES_DHCP_SERVER_CONFIG=false
set FEATURES_DHCP_STATIC_LEASES=false

# run once
adguardhomesync-swarm run

# run as daemon
adguardhomesync-swarm run --cron "0 */2 * * *"
```