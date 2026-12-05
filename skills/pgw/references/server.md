# Install pgw on a server

Converted from the pgw docs at https://docs.pgw.sipmicro.services. The docs site has the latest version.

## Contents

- [Install pgw on a server](#install-pgw-on-a-server) (https://docs.pgw.sipmicro.services/deploy/install)
  - [Before you begin](#before-you-begin)
  - [Install pgw](#install-pgw)
  - [Create the tenant](#create-the-tenant)
- [Run pgw under systemd](#run-pgw-under-systemd) (https://docs.pgw.sipmicro.services/deploy/systemd)
  - [Create the unit](#create-the-unit)
  - [Read the log](#read-the-log)
  - [Restart or reload pgw](#restart-or-reload-pgw)
- [Install a TLS certificate](#install-a-tls-certificate) (https://docs.pgw.sipmicro.services/deploy/tls)
  - [Before you begin](#before-you-begin)
  - [Get and install the certificate](#get-and-install-the-certificate)
  - [Check that it works](#check-that-it-works)
  - [Reload the certificate](#reload-the-certificate)
  - [Watch the expiry](#watch-the-expiry)

## Install pgw on a server

*Install the pgw binary on a Linux host, create its user, folders, master key, and bootstrap token, start it, and create the first tenant.*

If you haven't seen pgw work yet, run the [quickstart](https://docs.pgw.sipmicro.services/quickstart) first. It takes less time and needs nothing that this page sets up.

The install puts files in these places:

| Path | What it holds |
|---|---|
| `/usr/local/bin/pgw` | The binary. pgw is one file with no dependencies. |
| `/etc/pgw/` | The configuration file, the master key, and the bootstrap token. |
| `/var/lib/pgw/` | The database. This folder and the master key are what you back up. |

### Before you begin

- A 64-bit Linux host, amd64 or arm64, with systemd, a public IP address, and a DNS name, such as `pgw.example.com`.
- These ports open on the host:

  | Port | From | For |
  |---|---|---|
  | 5061/tcp | Apps | SIP over TLS |
  | 5060/udp, 5060/tcp | Your PBX | SIP |

- A PBX that the host can reach.

### Install pgw

**Step 1. Download and check the binary**

Download the binary for your platform, such as `pgw-linux-amd64`, and the `SHA256SUMS` file from the [download page](https://pgw.sipmicro.services/#download). Then verify the checksum.

```bash
sha256sum --check --ignore-missing SHA256SUMS
```

Each file that you downloaded shows `OK`.

**Step 2. Install the binary**

```bash
sudo install -m 755 pgw-linux-amd64 /usr/local/bin/pgw
pgw version
```

```text
pgw v0.4.0 (9d1b63c)
```

**Step 3. Create the user and folders**

pgw needs no root rights, so give it a system user of its own. That user owns the data folder and can read the configuration folder:

```bash
sudo useradd --system --home /var/lib/pgw --shell /usr/sbin/nologin pgw
sudo install -d -o pgw -g pgw -m 700 /var/lib/pgw
sudo install -d -o root -g pgw -m 750 /etc/pgw
```

**Step 4. Create the master key**

pgw encrypts the push credentials and SIP passwords in its database with the master key, 32 random bytes in base64. Anyone who has the key file and the database can read those secrets, so make the key file readable only by the `pgw` user:

```bash
openssl rand -base64 32 | sudo tee /etc/pgw/master.key >/dev/null
sudo chown pgw:pgw /etc/pgw/master.key
sudo chmod 600 /etc/pgw/master.key
```

pgw doesn't start when the key file's group or other users have any access.

> **Warning:** Back up the master key. Without it, pgw can't read the credentials that it stored.

**Step 5. Create the bootstrap token**

The bootstrap token is the server's own password. It authorizes the few commands that belong to no tenant: creating the first tenant, reloading the certificate, and managing bans. It must have at least 32 characters:

```bash
echo "PGW_BOOTSTRAP_TOKEN=$(openssl rand -base64 32)" | sudo tee /etc/pgw/bootstrap.env >/dev/null
sudo chmod 600 /etc/pgw/bootstrap.env
```

**Step 6. Create the configuration file**

Besides the master key, pgw needs only its `hostname` to start. Create `/etc/pgw/config.yaml`, and set `hostname` to the DNS name that apps connect to:

```yaml
hostname: pgw.example.com
data_dir: /var/lib/pgw
```

Without `tls_cert_file` and `tls_key_file`, pgw serves a self-signed certificate, which apps reject. You install a certificate after the first start.

**Step 7. Start pgw**

Create the systemd unit and start pgw, as described in [Run pgw under systemd](https://docs.pgw.sipmicro.services/deploy/systemd#create-the-unit).

**Step 8. Check the log**

Run `journalctl -u pgw`. The log shows `serving a self-signed certificate, which apps reject`, and then `pgw ready` with the addresses that pgw listens on. Without `pgw ready`, the log's last line says why pgw didn't start.

**Step 9. Check that pgw is ready**

```bash
curl http://127.0.0.1:8080/readyz
```

```text
ready
```

When a check fails, the status is `503` and the body names the failed check.

### Create the tenant

A tenant is your workspace in pgw, and every later command except `pgw cert reload` and the `pgw ban` commands authenticates with its API key. `pgw bootstrap` creates the tenant and prints the key once. pgw stores only a hash of it, so you can't read it again. These commands put the key in `PGW_API_KEY` for this shell:

```bash
export PGW_BOOTSTRAP_TOKEN="$(sudo sed -n 's/^PGW_BOOTSTRAP_TOKEN=//p' /etc/pgw/bootstrap.env)"
export PGW_API_KEY="$(pgw bootstrap --name example)"
```

Save the value of `PGW_API_KEY` somewhere safe before you close the shell.

`pgw bootstrap` works once. After a tenant exists, it fails:

```text
pgw: POST /api/v1/bootstrap: 409 Conflict: already bootstrapped
```

## Run pgw under systemd

*Create a systemd unit for pgw, read its log with journalctl, and restart or reload it.*

When you finish this page, pgw starts at boot, restarts after a failure, and writes its log to the journal. The unit uses the user and the files from [Install pgw on a server](https://docs.pgw.sipmicro.services/deploy/install), so follow that page up to its configuration file first.

### Create the unit

**Step 1. Write the unit file**

Create `/etc/systemd/system/pgw.service`:

```ini
[Unit]
Description=pgw SIP push gateway
After=network-online.target
Wants=network-online.target

[Service]
User=pgw
Environment=PGW_MASTER_KEY_FILE=/etc/pgw/master.key
EnvironmentFile=/etc/pgw/bootstrap.env
ExecStart=/usr/local/bin/pgw serve --config /etc/pgw/config.yaml
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
LimitNOFILE=1048576

[Install]
WantedBy=multi-user.target
```

| Line | Why |
|---|---|
| `Environment=PGW_MASTER_KEY_FILE` | pgw reads the master key from this file. pgw doesn't start when `PGW_MASTER_KEY` is set too. |
| `EnvironmentFile` | Sets `PGW_BOOTSTRAP_TOKEN`, which pgw reads only from the environment. The unit doesn't start when the file is missing. |
| `ExecReload` | `SIGHUP` makes pgw read its certificate files again. |
| `LimitNOFILE` | Each app connection takes one open file. See [Tune the host](https://docs.pgw.sipmicro.services/tune-the-host#raise-the-open-file-limit). |

**Step 2. Enable and start pgw**

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now pgw
```

**Step 3. Check that it started**

```bash
journalctl -u pgw -n 20
```

The log ends with `pgw ready` and the addresses that pgw listens on. If it doesn't, the last line says why pgw didn't start.

### Read the log

systemd sends pgw's log to the journal:

```bash
journalctl -u pgw
```

Each line carries a syslog priority, so `journalctl -p` filters by level. To show only warnings and errors:

```bash
journalctl -u pgw -p warning
```

To change the log's level, format, or color, set `log_level`, `log_format`, or `log_color`. See [Settings](https://docs.pgw.sipmicro.services/reference/settings#logging).

### Restart or reload pgw

| Command | What pgw does |
|---|---|
| `sudo systemctl reload pgw` | Reads its certificate files again. Open app connections stay. pgw reads no other setting on a reload. |
| `sudo systemctl restart pgw` | Stops, starts again, and reads its configuration. App connections close, and apps connect again when they next register or wake. |

You can restart pgw at any time, but calls that it is holding at that moment fail. When pgw stops, it answers those calls with `503`, saves the registrations in flight, and finishes the pushes that it already started. This takes up to about 15 seconds, and the last log line is `pgw stopped`. To stop pgw at once, send a second `SIGINT` or `SIGTERM`.

## Install a TLS certificate

*Give pgw's app listener a certificate from a public certificate authority, reload it without dropping apps, and watch its expiry.*

A new pgw serves a certificate that it signed itself, so that it can start without any setup. Apps reject that certificate, because nothing on the phone trusts it. When you finish this page, pgw serves a certificate from Let's Encrypt for `pgw.example.com`, and loads each renewed certificate without dropping a connection.

pgw doesn't get certificates itself. It reads a certificate and a key from two files that you name in `tls_cert_file` and `tls_key_file`, so any certificate authority and any renewal tool work. This page uses certbot.

### Before you begin

- certbot on the host.
- Port 80/tcp open to the internet while certbot runs, for its standalone mode.

### Get and install the certificate

**Step 1. Get the certificate**

```bash
sudo certbot certonly --standalone -d pgw.example.com
```

**Step 2. Create the renewal hook**

certbot keeps its files readable by root only, and pgw runs as the `pgw` user. So a hook copies each new certificate to a folder that pgw can read, and tells pgw to load it. Create `/etc/letsencrypt/renewal-hooks/deploy/pgw.sh`:

```bash
#!/bin/sh
install -d -o root -g pgw -m 750 /etc/pgw/tls
install -o root -g pgw -m 640 /etc/letsencrypt/live/pgw.example.com/fullchain.pem /etc/pgw/tls/fullchain.pem
install -o root -g pgw -m 640 /etc/letsencrypt/live/pgw.example.com/privkey.pem /etc/pgw/tls/privkey.pem
systemctl reload-or-restart pgw
```

**Step 3. Run the hook once**

certbot runs the hook only after a renewal, so run it once now to copy the first certificate:

```bash
sudo chmod 755 /etc/letsencrypt/renewal-hooks/deploy/pgw.sh
sudo /etc/letsencrypt/renewal-hooks/deploy/pgw.sh
```

**Step 4. Point pgw at the files**

Add these lines to `/etc/pgw/config.yaml`:

```yaml
tls_cert_file: /etc/pgw/tls/fullchain.pem
tls_key_file: /etc/pgw/tls/privkey.pem
```

**Step 5. Restart pgw**

pgw reads the two settings only at startup, so this one time it needs a restart:

```bash
sudo systemctl restart pgw
```

pgw doesn't start when a named file is missing or isn't a valid certificate and key. Run `journalctl -u pgw` to see why.

From now on, certbot runs the hook after each renewal.

### Check that it works

```bash
openssl s_client -connect pgw.example.com:5061 -servername pgw.example.com </dev/null 2>/dev/null | openssl x509 -noout -issuer -enddate
```

The issuer is Let's Encrypt. The self-signed certificate shows `pgw` as its issuer. The log no longer shows `serving a self-signed certificate`.

### Reload the certificate

The hook reloads pgw for you. To reload by hand, after you replace the files yourself, use one of the methods in the table. A reload reads the certificate and key files again. New connections get the new certificate, and open connections stay. When the files aren't a valid pair, pgw keeps the old certificate and logs `certificate not reloaded; the old one stays`.

| Method | Notes |
|---|---|
| `sudo systemctl reload pgw` | Sends `SIGHUP` through the unit's `ExecReload`. |
| `pgw cert reload` | Needs `PGW_BOOTSTRAP_TOKEN`, or `--token`. Prints the new expiry. |
| `POST /api/v1/tls/reload` | Send `Authorization: Bootstrap <token>` with the bootstrap token. Returns `200` with `not_after`, `422` when the files aren't a valid pair, `401` for a missing or wrong token, and `403` when pgw runs without a bootstrap token. |

```bash
pgw cert reload
```

```text
certificate reloaded; it expires at 2027-11-15T23:53:19Z
```

With the API:

```bash
curl -X POST -H "Authorization: Bootstrap $PGW_BOOTSTRAP_TOKEN" http://127.0.0.1:8080/api/v1/tls/reload
```

```text
{"not_after":"2027-11-15T23:53:19Z"}
```

### Watch the expiry

The metric `pgw_tls_cert_not_after_timestamp_seconds` is when the served certificate expires, in Unix seconds. pgw sets it at startup and after each reload. Alert when it's less than 14 days away:

```text
pgw_tls_cert_not_after_timestamp_seconds - time() < 14 * 86400
```
