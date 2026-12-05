# Operate pgw

Converted from the pgw docs at https://docs.pgw.sipmicro.services. The docs site has the latest version.

## Contents

- [Security in pgw](#security-in-pgw) (https://docs.pgw.sipmicro.services/security)
  - [What pgw stores](#what-pgw-stores)
  - [What pgw does for you](#what-pgw-does-for-you)
  - [Protect the master key](#protect-the-master-key)
  - [Open only the ports that pgw needs](#open-only-the-ports-that-pgw-needs)
  - [Allow a browser page to call the admin API](#allow-a-browser-page-to-call-the-admin-api)
  - [Allow the PBX to send calls to pgw](#allow-the-pbx-to-send-calls-to-pgw)
  - [REGISTER ban](#register-ban)
  - [Block banned addresses with fail2ban](#block-banned-addresses-with-fail2ban)
- [Tune the host for many devices](#tune-the-host-for-many-devices) (https://docs.pgw.sipmicro.services/tune-the-host)
  - [Raise the open-file limit](#raise-the-open-file-limit)
  - [Raise the UDP receive buffer](#raise-the-udp-receive-buffer)
  - [Keep the path to the PBX open](#keep-the-path-to-the-pbx-open)
- [Check the health of pgw](#check-the-health-of-pgw) (https://docs.pgw.sipmicro.services/health-checks)
  - [Check pgw from its host](#check-pgw-from-its-host)
  - [How /readyz decides](#how-readyz-decides)
- [Upgrade pgw](#upgrade-pgw) (https://docs.pgw.sipmicro.services/upgrade)
  - [Before you begin](#before-you-begin)
  - [Upgrade pgw](#upgrade-pgw)
  - [Check that it works](#check-that-it-works)
  - [Upgrade managed mode from 0.3.1 or earlier](#upgrade-managed-mode-from-031-or-earlier)
  - [Upgrade per-user upstreams from 0.4.0 or earlier](#upgrade-per-user-upstreams-from-040-or-earlier)
  - [Roll back an upgrade](#roll-back-an-upgrade)
- [Back up, move, or restore pgw](#back-up-move-or-restore-pgw) (https://docs.pgw.sipmicro.services/backup-move-restore)
  - [What to back up](#what-to-back-up)
  - [Back up the data folder](#back-up-the-data-folder)
  - [Move pgw to another host](#move-pgw-to-another-host)
  - [Move a folder that pgw init set up](#move-a-folder-that-pgw-init-set-up)
  - [Restore pgw after the host is lost](#restore-pgw-after-the-host-is-lost)
  - [Check that it works](#check-that-it-works)

## Security in pgw

*What pgw stores and how it protects it, which ports to open, and how pgw stops password guessing.*

pgw is reachable from the internet, it holds the keys that can push to every one of your users, and it sits in front of your PBX's registrar. Most of its protection is built in and needs no setup. The rest is yours to do:

1. [Protect the master key](#protect-the-master-key), because it decrypts everything else.
2. [Open only the ports that pgw needs](#open-only-the-ports-that-pgw-needs), and keep the admin API local.
3. [Tell pgw which addresses your PBX sends from](#allow-the-pbx-to-send-calls-to-pgw), so that nobody else can send calls through it.
4. [Review the REGISTER ban](#register-ban), which stops password guessing against your PBX.

### What pgw stores

pgw keeps its records in one database file, `pgw.db`, in `data_dir`.

| Data | Protection |
|---|---|
| Push credentials: APNs keys, Firebase service accounts, VAPID private keys | Encrypted with AES-256-GCM. Each tenant has its own data key, which the master key encrypts. |
| SIP passwords, in managed mode only | Encrypted like the push credentials. In passthrough mode, pgw never sees a password. |
| Kamailio database passwords, with a Kamailio user source only | Encrypted like the push credentials. |
| Push tokens | Never sent to the PBX, never returned by the API, and never logged. |
| API keys | Stored as SHA-256 hashes. pgw shows a key once, when it creates it. |
| Push log | One record for each push, without the token, kept for 7 days by default (`push_event_retention_days`). |

Someone who copies `pgw.db` without the master key gets no push credentials and no passwords.

### What pgw does for you

- **It isn't an open relay.** pgw refuses, with `403`, any call or other request on the PBX listener that doesn't come from an upstream's allowed addresses, and it never answers a REGISTER there. A request from an app goes only to that app's PBX.
- **Push tokens stay inside pgw.** pgw removes the push parameters from everything that it sends to the PBX.
- **Logs and API answers carry no secrets.** pgw drops tokens, push parameters, and credentials from every log line. The API returns none of them, except a web app's VAPID key when you export it for a backup. Logs do show each device's SIP address and its User-Agent, which can contain a name such as `Alice's iPhone`, so treat them as personal data.
- **Registrations are rate-limited.** One source address can send 5 REGISTERs a second, with a burst of 10. Above that, pgw answers `503` with `Retry-After: 5`. Change the rate with `register_rate_per_ip`.

### Protect the master key

The master key is a base64-encoded 32-byte key. pgw reads it from the file that `PGW_MASTER_KEY_FILE` names, or from the variable `PGW_MASTER_KEY`. It has no setting in `config.yaml`, so that it never ends up in a configuration repository.

- **Use the file.** A variable is inherited by child processes and can appear in crash reports.
- **Set the file's mode to `600` or `400`.** pgw refuses to start with a key file that its group or other users can access.
- **Back up the key separately from `pgw.db`.** Someone who holds both can decrypt every stored credential, and someone who holds only one can't.

> **Warning:** If you lose the master key, pgw can't decrypt the push credentials or the stored passwords. You then start with an empty `data_dir` and create the tenant, apps, upstreams, and users again.

A test setup keeps the key in a `.env` file instead, which `pgw init` creates with mode `600`. Keep the file out of version control. Except on Windows, pgw refuses to start with a master key from a `.env` file that other users can read. See [The .env file](https://docs.pgw.sipmicro.services/reference/env-file).

### Open only the ports that pgw needs

| Listener | Default | Who must reach it |
|---|---|---|
| Apps | `0.0.0.0:5061`, TLS 1.2 or later | The internet. |
| Browser apps | Off. Set `app_wss_listen` to turn it on. | The internet. |
| PBX | `0.0.0.0:5060`, UDP and TCP | Your PBX only. Close it to everyone else with a firewall. |
| Admin API, metrics, and health checks | `127.0.0.1:8080`, plain HTTP | Only the pgw host itself. |

> **Warning:** The admin API has no TLS. Keep `admin_listen` on `127.0.0.1`. To manage pgw from another host, use an SSH tunnel or put a TLS reverse proxy in front of it.

### Allow a browser page to call the admin API

A browser blocks a web page from reading the admin API's answers, because pgw sends no CORS headers by default. pgw accepts `admin_cors_origins` only after 0.4.0. To let one page call the API, list the page's origin:

```yaml
admin_cors_origins:
  - https://docs.example.com
```

Each request still needs an API key. An entry of `*` allows a page on any site. The setting doesn't move the API, which stays on `admin_listen`, without TLS. For the playground in these docs, see [Use the playground](https://docs.pgw.sipmicro.services/api/introduction#use-the-playground).

### Allow the PBX to send calls to pgw

pgw accepts calls and other requests on the PBX listener only from the addresses in the upstream's `invite_source_cidrs`. You can leave the list empty only when the upstream's host is an IP address. pgw then accepts requests from that address. Any other address gets 403 Forbidden.

**Step 1. Set the PBX's addresses**

When you create the upstream, list the addresses that the PBX sends from. A PBX cluster needs the address of every node.

```bash
pgw upstream create --name office --host pbx.example.com --invite-source-cidrs 192.0.2.10/32
```

**Step 2. Find a missing address**

If calls get 403 Forbidden, watch the SIP traffic on the pgw host while you call the app. The source address of the INVITE is the one to add.

```bash
sudo tcpdump -n udp port 5060
```

**Step 3. Update the list**

Give the whole new list. It replaces the old one, and the change applies at once.

```bash
pgw upstream update --id <upstream-id> --invite-source-cidrs 192.0.2.10/32,192.0.2.11/32
```

### REGISTER ban

The PBX sees every REGISTER come from pgw, so it can't tell a password guesser from a legitimate device. pgw counts the REGISTERs from each source address that the PBX, or pgw in managed mode, refuses for bad credentials. After 10 within 10 minutes, pgw bans the address for 15 minutes. Its REGISTERs get 503 with `Retry-After` and don't reach the PBX. An IPv6 source counts by its /64 prefix.

- A refresh over a connection that registered the same account, with the same username, still reaches the PBX, so registered devices keep working.
- Devices behind the same NAT address share the ban. If many devices share an address, raise `register_auth_failures`.
- Behind a TCP proxy that hides the devices' addresses, every device shares the proxy's address, so set `register_auth_failures: 0`.
- pgw tracks at most 65,536 source addresses. While the table is full, pgw logs `register ban table full` and doesn't count new addresses.
- A restart of pgw clears every ban.

To change the ban, set `register_auth_failures`, `register_auth_failure_window`, and `register_ban`. To see the active bans, run `pgw ban list`. To lift a ban at once, run `pgw ban lift --source <address>`. Both commands need the bootstrap token, in `PGW_BOOTSTRAP_TOKEN` or `--token`.

### Block banned addresses with fail2ban

pgw's ban covers only REGISTERs. To block a banned address at the firewall, point fail2ban at pgw's log line `register source banned`. Keep the block short. It also cuts off the devices already registered from that address, and a carrier-grade NAT address can hold many users.

**Step 1. Create the filter**

Create `/etc/fail2ban/filter.d/pgw.conf`. The pattern depends on `log_format`.

**text (default)**

```ini
[Definition]
failregex = msg="register source banned".* banned_source=<HOST>
```

**json**

```ini
[Definition]
failregex = "msg":"register source banned".*"banned_source":"<HOST>"
```

The filter matches IPv4 addresses. For an IPv6 source, `banned_source` holds a /64 prefix, such as `2001:db8:1:2::/64`, which the filter doesn't match. Block an IPv6 prefix with a firewall rule of your own.

**Step 2. Create the jail**

Create `/etc/fail2ban/jail.d/pgw.conf`. Set `bantime` to no longer than `register_ban`.

```ini
[pgw]
enabled = true
backend = systemd
journalmatch = _SYSTEMD_UNIT=pgw.service
filter = pgw
maxretry = 1
bantime = 15m
```

**Step 3. Reload fail2ban**

```bash
sudo fail2ban-client reload
```

## Tune the host for many devices

*Set the open-file limit, the UDP receive buffer, and the keepalive that pgw depends on when it serves many devices.*

A default Linux host runs pgw well for a few thousand devices. Beyond that, pgw usually reaches a limit of the host or the network before it runs out of CPU or memory: the open-file limit, the UDP receive buffer, or an idle timeout on the path to the PBX. Each one has a symptom that you can check for, so change only the setting whose symptom you see.

### Raise the open-file limit

Every app with an open connection takes one open file, and Linux limits how many a process can have. When the limit is reached, new apps can't connect. pgw tells you at startup when the limit is lower than `app_max_connections` plus 1,000:

```text
time=2026-11-16T02:53:19.853+03:00 level=WARN msg="open-file limit below app_max_connections; raise LimitNOFILE or lower app_max_connections" limit=61440 app_max_connections=250000 headroom=1000
```

**Step 1. Set the limit in the unit**

Set the limit in the `[Service]` section of the systemd unit. The unit in [Run pgw under systemd](https://docs.pgw.sipmicro.services/deploy/systemd) already has this line.

```ini
LimitNOFILE=1048576
```

**Step 2. Restart pgw**

```bash
sudo systemctl daemon-reload
sudo systemctl restart pgw
```

**Step 3. Check the limit**

```bash
grep 'open files' /proc/$(pidof pgw)/limits
```

The log no longer shows the warning.

### Raise the UDP receive buffer

From a PBX that uses UDP, pgw receives every call and every registration answer on one socket. A burst, such as when the PBX restarts and many devices register again, can overflow that socket's buffer, and the kernel silently drops what doesn't fit. The symptom is calls and registrations that time out during busy moments.

A PBX that uses TCP doesn't have this problem, so you can set the upstream's `transport` to `tcp` instead of doing these steps.

**Step 1. Check for drops**

```bash
netstat -su | grep -i 'receive buffer errors'
```

A count that grows means that the buffer is too small.

**Step 2. Raise the buffer**

Set the default and the maximum receive buffer. Start with 4 MiB.

```bash
printf 'net.core.rmem_default = 4194304\nnet.core.rmem_max = 4194304\n' | sudo tee /etc/sysctl.d/90-pgw.conf
sudo sysctl --system
```

**Step 3. Restart pgw**

pgw's socket gets the new default when pgw starts.

```bash
sudo systemctl restart pgw
```

### Keep the path to the PBX open

Firewalls and NAT devices forget a connection that stays silent. Typical limits are 30 seconds for UDP through a NAT, and several minutes for TCP through a cloud firewall. If a firewall or NAT device forgets the path between pgw and the PBX, the PBX's next call doesn't arrive, and nothing in either log says why.

pgw prevents this by itself. It sends each upstream an OPTIONS request every `keepalive_seconds`, 30 by default, which keeps the path open. The answer also feeds the metric `pgw_upstream_up`, so you see when the PBX stops responding. Follow these rules for `keepalive_seconds`:

- Keep the keepalive on when a NAT, a firewall, or a cloud network sits between pgw and the PBX.
- Set `keepalive_seconds` below the shortest idle limit on the path.
- Set it to `0` only when pgw and the PBX share a network without such devices, or when you don't want the PBX to log every OPTIONS.

## Check the health of pgw

*Use the /healthz and /readyz endpoints on the admin listener for liveness and readiness checks.*

A supervisor needs to know when to restart pgw, and a monitor needs to know when to alert. `/healthz` tells the supervisor whether the process runs, and `/readyz` tells the monitor whether pgw can take calls right now. Both answer over plain HTTP without an API key, on `127.0.0.1:8080` by default.

| Endpoint | Use it for | Returns |
|---|---|---|
| `GET /healthz` | Liveness | `200 ok` while the process runs. |
| `GET /readyz` | Readiness | `200 ready` when pgw has started and every readiness check passes. Otherwise `503`. |

### Check pgw from its host

```bash
curl -i http://127.0.0.1:8080/healthz
curl -i http://127.0.0.1:8080/readyz
```

A healthy gateway answers both with `200`.

```text
HTTP/1.1 200 OK
Content-Type: text/plain; charset=utf-8
Date: Sun, 15 Nov 2026 23:52:40 GMT
Content-Length: 3

ok

HTTP/1.1 200 OK
Content-Type: text/plain; charset=utf-8
Date: Sun, 15 Nov 2026 23:52:40 GMT
Content-Length: 6

ready
```

### How /readyz decides

While pgw starts or stops, `/readyz` answers `503` with the body `not ready`. Once pgw has started, each request runs the following checks in parallel.

| Check | Passes when |
|---|---|
| `sip` | pgw can open a TCP connection to the app listener, `app_listen`. |
| `store` | The database answers. |
| `cert` | The app listener's certificate hasn't expired. |

A check that takes longer than 1 second fails with `timed out`. When a check fails, `/readyz` answers `503` with the name and error of each failed check, one per line.

```text
HTTP/1.1 503 Service Unavailable
Content-Type: text/plain; charset=utf-8
Date: Sun, 15 Nov 2026 23:59:28 GMT
Content-Length: 50

cert: certificate expired at 2026-11-01T00:00:00Z
```

## Upgrade pgw

*Upgrade pgw to a new release, switch managed upstreams to per-user registration, and roll an upgrade back.*

To upgrade, you replace the binary and restart pgw. pgw updates its database by itself when a new release first starts. An earlier release can still read the updated database, so you can roll back without restoring anything.

### Before you begin

Read the [release notes](https://docs.pgw.sipmicro.services/release-notes) for each release since yours, and act on the entries marked **Breaking**.

If you use managed mode and the running release is 0.3.1 or earlier, also do [Keep per-device registration during the upgrade](#keep-per-device-registration-during-the-upgrade) before you start pgw again.

If a managed upstream uses per-user registration and the running release is 0.4.0 or earlier, also do [Upgrade per-user upstreams from 0.4.0 or earlier](#upgrade-per-user-upstreams-from-0-4-0-or-earlier) before you start pgw again.

### Upgrade pgw

pgw is down between the stop and the start, so calls that arrive in that time fail. Apps connect again when they next register or wake.

**Step 1. Stop pgw and copy the data folder**

The copy is your way back if the database is ever damaged. Copy `data_dir` to a folder that doesn't exist yet, because `cp` copies into an existing folder instead of replacing it:

```bash
sudo systemctl stop pgw
sudo cp -a /var/lib/pgw /var/lib/pgw.before-upgrade
```

**Step 2. Replace the binary and start pgw**

Install the new release over `/usr/local/bin/pgw`, as in [Install pgw on a server](https://docs.pgw.sipmicro.services/deploy/install#install-pgw). Then start pgw:

```bash
sudo systemctl start pgw
```

### Check that it works

```bash
pgw version
pgw binding list
```

`pgw version` shows the new release, and the list shows the devices that were registered before the upgrade.

### Upgrade managed mode from 0.3.1 or earlier

Releases up to 0.3.1 register one contact for each device at the PBX. Later releases register one contact for each user by default. If the default changed under a running install, the PBX would hold both kinds of contact at once and could refuse the new one. So you keep the old behavior during the upgrade, and switch afterward, one upstream at a time.

#### Keep per-device registration during the upgrade

Before you start the new release, add this line to the `[Service]` section of `/etc/systemd/system/pgw.service`, and reload systemd:

```ini
Environment=PGW_MANAGED_REGISTRATION=per_device
```

```bash
sudo systemctl daemon-reload
```

Without it, a PBX that refuses contacts over its limit refuses the user's new contact. After five refusals in a row, pgw removes the user's devices, and they get no calls until the old contacts expire at the PBX and the apps register again.

Set the variable in the environment, not in `config.yaml`, so that a rollback doesn't need to remove it.

> **Warning:** While a managed upstream uses the gateway default, don't restart pgw with a different value of `managed_registration` or `PGW_MANAGED_REGISTRATION`. To change how an upstream registers, run `pgw upstream update` on the running gateway.

#### Switch to per-user registration

Switch after pgw has run for at least the upstream's `max_expires`, 3600 seconds by default. By then, the running pgw has itself registered every device contact that the PBX holds, so it can remove each one.

**Step 1. Leave room at the PBX**

During the switch, the PBX holds the user's device contacts and the user's new contact at once. Give each account room for at least `max_bindings_per_aor` plus 1 contacts, plus one for each other phone on the account. For the setting, see the page for your PBX: [Asterisk](https://docs.pgw.sipmicro.services/pbx/asterisk#leave-room-for-one-more-contact) or [FreeSWITCH](https://docs.pgw.sipmicro.services/pbx/freeswitch#configure-the-sip-profile).

Without the room, the PBX refuses the user's contact, and the user can lose calls. See [Choose how pgw registers devices](https://docs.pgw.sipmicro.services/upstreams/set-up-managed-mode#choose-how-pgw-registers-devices).

**Step 2. Switch each managed upstream**

```bash
pgw upstream update --id <upstream-id> --managed-registration per_user
```

**Step 3. Check the log**

pgw logs `registration of the previous mode removed at the upstream`, with the user's `aor`, for each device contact that it removes. The switch is done when the log has this line for every device of every user.

The upstream's own setting now overrides `PGW_MANAGED_REGISTRATION`. Remove the variable only after every managed upstream has its own setting.

### Upgrade per-user upstreams from 0.4.0 or earlier

After 0.4.0, pgw registers each user under a new contact at the PBX. The PBX keeps the user's old contact until it expires, at most the upstream's `max_expires` after the last renewal. Until then, the user holds two contacts at the PBX.

Before you start the new release, give each user room at the PBX for one more contact, or remove the users' contacts at the PBX. Otherwise, a PBX at its contact limit refuses the user's new contact. After five refusals in a row, pgw removes the user's devices, and they get no calls until the old contact expires and the apps register again. Skip this if no managed upstream uses per-user registration.

### Roll back an upgrade

To roll back, run the earlier release on the same `data_dir`. It keeps what the new release stored, and ignores what it doesn't support. For example, a release before 0.4.0 ignores upstream domains, so REGISTERs to those domains get `404 Unknown Domain` until you upgrade again.

#### Roll back with managed upstreams

If you use managed mode, do the following before you roll back, while the new release still runs and before you remove any key from `config.yaml`.

**Keep the gateway default.** If `config.yaml` sets `managed_registration` and the service doesn't set `PGW_MANAGED_REGISTRATION`, set the variable to the same value in `/etc/systemd/system/pgw.service`, and run `sudo systemctl daemon-reload`. Otherwise, the gateway default changes if the new release restarts after you remove the key.

**Return per-user upstreams to per-device.** Skip this if no managed upstream uses per-user registration. An upstream without its own `managed_registration` uses the gateway default, which is `per_user` unless `PGW_MANAGED_REGISTRATION` or `managed_registration` sets `per_device`.

**Step 1. Leave room at the PBX**

Give each user room at the PBX for every device plus the user's contact, as in [Switch to per-user registration](#switch-to-per-user-registration). Otherwise the PBX refuses a device's contact while the user's contact holds the slot, and the earlier release removes the device after five refusals.

If the earlier release also registers one contact per user, and you roll back from a release after 0.4.0 to 0.4.0 or earlier, its contact differs from the new release's. Give each user room for one more contact, or remove the users' contacts at the PBX. Until the new release's contact expires at the PBX, at most `max_expires` later, calls that the PBX sends to that contact fail.

**Step 2. Switch each upstream back**

If the new release still runs, switch each managed upstream to per-device registration.

```bash
pgw upstream update --id <upstream-id> --managed-registration per_device
```

Wait until the log shows `registration of the previous mode removed at the upstream` for each user.

If the new release doesn't run, remove the users' contacts at the PBX, or wait up to the upstream's `max_expires` for them to expire. Calls to a user fail until the earlier release registers the user's devices again, which it does at `managed_renewals_per_second` devices a second at each upstream.

If the new release didn't run during the rollback, keep the raised contact limit at the PBX until after the next upgrade. An upstream with its own `per_user` setting keeps that setting. At its first start, the next upgrade registers that upstream's users with one contact each, while the PBX still holds the earlier release's device contacts.

#### Roll back pgw

**Step 1. Remove the settings that the earlier release doesn't know**

pgw exits with `field <key> not found` when `config.yaml` has a key that it doesn't know. Remove each key that the earlier release lacks. See [Configuration keys by release](#configuration-keys-by-release).

**Step 2. Stop pgw and install the earlier release**

```bash
sudo systemctl stop pgw
```

Install the earlier release over `/usr/local/bin/pgw`.

**Step 3. Restore the copy, only if the database is damaged**

Skip this step to roll back in place, which is the normal case. The copy lacks everything added since the upgrade, so devices that registered for the first time since then get no calls until their apps register again.

```bash
sudo rsync -a --delete /var/lib/pgw.before-upgrade/ /var/lib/pgw/
```

**Step 4. Start pgw**

```bash
sudo systemctl start pgw
```

#### Configuration keys by release

The table lists the release that first accepted each key, for the keys added in 0.3.2 or later.

| Key | First release |
|---|---|
| `managed_refresh_push`, `managed_registration`, `sip_log`, `sip_log_format`, `webpush_hosts` | 0.3.2 |
| `log_format` | 0.3.3 |
| `log_color` | 0.4.0 |
| `admin_cors_origins` | After 0.4.0 |

To keep a setting for the next upgrade, set its `PGW_*` environment variable instead. An earlier release ignores variables that it doesn't know.

## Back up, move, or restore pgw

*Back up pgw's data folder and master key, move pgw to another host, and restore it after the host is lost.*

pgw has no cluster and no external database, so a backup is a copy of the data folder and of the master key that decrypts what is in it. Without the key, pgw can't read the push credentials and managed mode passwords in the data folder, and without the data folder, the key restores nothing. With both, you can rebuild pgw on any host under the same hostname, and no app or PBX needs a change.

> **Warning:** Never run two pgw instances on the same data. Both would renew the same registrations and push to the same devices. On one host, pgw locks `data_dir`, and a second process exits with `data_dir is in use by another pgw process`. pgw can't lock a copy on another host.

### What to back up

The first two rows are essential. You can re-create the others.

| Item | Where | Needed for |
|---|---|---|
| `data_dir` | `/var/lib/pgw` | Tenants, apps, upstreams, users, and devices, in `pgw.db`. While pgw runs, `pgw.db-wal` and `pgw.db-shm` hold recent changes, and the three files belong together. |
| Master key | The file that `PGW_MASTER_KEY_FILE` names, or `.env` when you set pgw up with `pgw init` | Push credentials and managed mode passwords. |
| Configuration | `/etc/pgw/config.yaml` | Settings, such as `hostname` and the listeners. |
| TLS certificate and key | `tls_cert_file`, `tls_key_file` | The app listener. You can also get a new certificate for the same name. |
| Bootstrap token | `/etc/pgw/bootstrap.env` | `pgw cert reload` and the `pgw ban` commands. The systemd unit doesn't start without the file. You can also create a new token. |

### Back up the data folder

Copy `data_dir` while pgw is stopped, so that the database files match each other. The stop lasts a few seconds, and apps connect again when they next register or wake. Copy to a folder that doesn't exist yet, because `cp` copies into an existing folder instead of replacing it:

```bash
sudo systemctl stop pgw
sudo cp -a /var/lib/pgw /var/backups/pgw-data
sudo systemctl start pgw
sudo ls -1 /var/backups/pgw-data
```

The copy holds one database file. After a clean stop, pgw has merged its recent changes into `pgw.db`, so no `-wal` or `-shm` file remains:

```text
pgw.db
pgw.lock
selfsigned.crt
selfsigned.key
```

To back up while pgw runs, take a filesystem snapshot that captures all three database files at the same moment.

### Move pgw to another host

Before the move, lower the TTL of the hostname's DNS record, so that the change in step 6 takes effect quickly.

**Step 1. Install pgw on the new host**

Follow [Install pgw on a server](https://docs.pgw.sipmicro.services/deploy/install) up to the configuration file. Don't start pgw.

**Step 2. Copy the secrets and configuration**

Copy the master key, `config.yaml`, and `bootstrap.env` to the new host, and keep the key file and `bootstrap.env` at mode `600`.

**Step 3. Stop pgw on the old host**

```bash
sudo systemctl stop pgw
sudo systemctl disable pgw
```

**Step 4. Copy the data folder**

```bash
sudo rsync -a /var/lib/pgw/ new-host:/var/lib/pgw/
```

On the new host, make the `pgw` user its owner.

```bash
sudo chown -R pgw:pgw /var/lib/pgw
```

**Step 5. Install the TLS certificate**

Copy the files that `tls_cert_file` and `tls_key_file` name from the old host to the same paths, and keep their owner, group, and mode, so that the `pgw` user can read them. pgw then starts with the certificate that apps already trust. After DNS points at the new host, set up renewal there as in [Install a TLS certificate](https://docs.pgw.sipmicro.services/deploy/tls).

**Step 6. Point DNS at the new host**

Point the hostname's DNS record at the new host. If a PBX reaches pgw by IP address through `upstream_hostname`, change that setting too. If the PBX's own address changes, update the upstream's `invite_source_cidrs`.

**Step 7. Start pgw on the new host**

```bash
sudo systemctl enable --now pgw
```

After the start:

- Apps connect to the new host when they next register or wake. A call that arrives first still gets a call push, because the copied data holds the device.
- In managed mode, pgw renews every device's registration at the PBX from the new host, at `managed_renewals_per_second`.
- PBXs reach the new host once DNS changes.

### Move a folder that pgw init set up

A folder from `pgw init` holds everything pgw needs: `.env` with the master key, `config.yaml`, `tenant.yaml`, and the `data` folder. To move it, copy the folder and run pgw from the copy.

**Step 1. Stop pgw on the old computer**

In the terminal that runs `./pgw serve`, press Ctrl+C.

**Step 2. Copy the folder**

Copy the whole folder, with the `data` folder inside it, for example:

```bash
rsync -a pgw-test/ new-computer:pgw-test/
```

**Step 3. Restrict .env**

On the new computer, make `.env` readable by you only. `pgw serve` refuses a `.env` that other users can read.

```bash
chmod 600 pgw-test/.env
```

**Step 4. Update the address**

If the new computer has another address, set `hostname` in `config.yaml` to it, and change the outbound proxy in your app. pgw makes a new self-signed certificate for the new hostname when it starts.

**Step 5. Start pgw from the copy**

```bash
cd pgw-test
./pgw serve
```

To run pgw as a service instead, follow [Install pgw on a server](https://docs.pgw.sipmicro.services/deploy/install). The systemd unit reads the master key from a key file, not from `.env`. In the step that creates the master key, write the `PGW_MASTER_KEY` value from `.env` to the key file instead of a new key, because only that key reads the copied database. Then copy the `data` folder to the service's `data_dir`.

### Restore pgw after the host is lost

| You have | Do this |
|---|---|
| A copy of `data_dir` and the master key | Follow the move steps, and skip stopping the old host. Use only a copy taken while pgw was stopped, or a snapshot of all three database files from the same moment. |
| The master key, but no database | Start pgw with an empty `data_dir`, and create the tenant, apps, upstreams, and users again. Devices get no calls until their apps register again. |
| No master key | Start with a new key and an empty `data_dir`, and set everything up again. |

### Check that it works

1. Run `pgw binding list`. Devices appear as their apps register.
2. Check `pgw_upstream_up` in `/metrics` for each upstream with a keepalive. The value is `1` when the PBX answers.
3. Call a device whose app is closed. It rings after a push.
