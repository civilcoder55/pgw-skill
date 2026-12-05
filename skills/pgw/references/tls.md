# Install a TLS certificate

From the pgw docs at https://docs.pgw.sipmicro.services.

## Contents

- [Install a TLS certificate](#install-a-tls-certificate) (https://docs.pgw.sipmicro.services/deploy/tls)
  - [Before you begin](#before-you-begin)
  - [Get and install the certificate](#get-and-install-the-certificate)
  - [Check that it works](#check-that-it-works)
  - [Reload the certificate](#reload-the-certificate)
  - [Watch the expiry](#watch-the-expiry)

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
