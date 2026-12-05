# PBX configuration for pgw

Converted from the pgw docs at https://docs.pgw.sipmicro.services. The docs site has the latest version.

## Contents

- [Configure Asterisk for pgw](#configure-asterisk-for-pgw) (https://docs.pgw.sipmicro.services/pbx/asterisk)
  - [Before you begin](#before-you-begin)
  - [Configure a user](#configure-a-user)
  - [Check that it works](#check-that-it-works)
  - [If it doesn't work](#if-it-doesnt-work)
  - [Leave room for one more contact](#leave-room-for-one-more-contact)
  - [Special cases](#special-cases)
- [Configure FreeSWITCH for pgw](#configure-freeswitch-for-pgw) (https://docs.pgw.sipmicro.services/pbx/freeswitch)
  - [How FreeSWITCH routes calls to pgw](#how-freeswitch-routes-calls-to-pgw)
  - [Before you begin](#before-you-begin)
  - [Configure the SIP profile](#configure-the-sip-profile)
  - [Check that it works](#check-that-it-works)
  - [If it doesn't work](#if-it-doesnt-work)
- [Use a Kamailio user source](#use-a-kamailio-user-source) (https://docs.pgw.sipmicro.services/pbx/kamailio-user-source)
  - [Before you begin](#before-you-begin)
  - [Create the database user](#create-the-database-user)
  - [Create the upstream](#create-the-upstream)
  - [Check that it works](#check-that-it-works)
  - [Database connection options](#database-connection-options)
  - [Choose use_domain](#choose-usedomain)
  - [Match the Kamailio realm](#match-the-kamailio-realm)
  - [Block a user](#block-a-user)
  - [Let apps sign in with a token](#let-apps-sign-in-with-a-token)
  - [Exempt pgw from flood protection](#exempt-pgw-from-flood-protection)
  - [Monitor the user source](#monitor-the-user-source)

## Configure Asterisk for pgw

*Change the PJSIP settings of each user, so that Asterisk sends that user's calls through pgw.*

When you finish this page, Asterisk accepts registrations that arrive through pgw and sends the calls for those devices back to pgw. Asterisk needs no module and no patch. Only the users whose apps register through pgw need the changes.

The key setting is `support_path`. pgw adds a Path header to every REGISTER that it forwards, which asks the registrar to send that device's calls through pgw. Asterisk honors the header only when `support_path` is on.

### Before you begin

- Asterisk with the PJSIP channel driver. The examples use user `1001`.
- An upstream in pgw whose host is this Asterisk server. The [quickstart](https://docs.pgw.sipmicro.services/quickstart) creates one.
- The addresses that Asterisk sends calls from, listed in the upstream's `invite_source_cidrs`. See [Allow the PBX to send calls to pgw](https://docs.pgw.sipmicro.services/security#allow-the-pbx-to-send-calls-to-pgw).

### Configure a user

**Step 1. Set up the AOR**

In `/etc/asterisk/pjsip.conf`, add these settings to the user's AOR section:

```ini
[1001]
type=aor
support_path=yes
max_contacts=11
remove_existing=no
maximum_expiration=3600
```

| Setting | Why |
|---|---|
| `support_path=yes` | Asterisk stores pgw's Path with the contact and sends the user's calls to pgw. |
| `max_contacts=11` | Each device is one contact, and pgw allows 10 devices for one account by default. pgw also needs one contact free. See [Leave room for one more contact](#leave-room-for-one-more-contact). |
| `remove_existing=no` | A new device doesn't push another device's contact out. |
| `maximum_expiration=3600` | pgw asks for one-hour registrations. A lower limit makes pgw wake each app more often to register again. |

**Step 2. Set up the endpoint**

In the user's endpoint section, turn off contact rewriting:

```ini
rewrite_contact=no
```

With `rewrite_contact=yes`, Asterisk replaces the app's contact with the address that the REGISTER came from, which is pgw. Calls to the app then fail.

If the phones are behind NAT, which mobile phones usually are, also set these, so that audio reaches them. pgw doesn't relay media.

```ini
rtp_symmetric=yes
force_rport=yes
direct_media=no
```

**Step 3. Reload PJSIP**

```bash
asterisk -rx "module reload res_pjsip.so"
```

### Check that it works

Register the app through pgw, then list pgw's bindings:

```bash
pgw binding list
```

A binding for `1001` means that Asterisk accepted the registration and kept pgw's Path. By default (`strict_path`), pgw refuses a registration when the PBX's answer drops the Path. Without that check, a device would look registered while its calls bypassed pgw.

Then close the app and call `1001` from another phone. The app rings.

### If it doesn't work

| Symptom | Fix |
|---|---|
| REGISTER gets `502 Bad Gateway` with `Warning: 399 pgw "upstream did not keep the Path"` | Set `support_path=yes` on the AOR, and reload PJSIP. |
| The app registers, but calls never reach pgw | Set `support_path=yes` on the AOR and `rewrite_contact=no` on the endpoint. |
| A call gets `404 Not Found` from pgw, and pgw logs `invite refused` with the reason `no flow token in the request` | Set `support_path=yes` on the AOR. |
| REGISTER gets `403` from Asterisk | The AOR reached `max_contacts`. Raise it. |
| REGISTER gets `200` with `Expires: 0`, and pgw logs `upstream granted no registration` | Check `minimum_expiration` and `max_contacts` on the AOR. |
| The call connects with no audio | Set `rtp_symmetric=yes`, `force_rport=yes`, and `direct_media=no` on the endpoint. |

For other symptoms, see [Troubleshooting](https://docs.pgw.sipmicro.services/troubleshooting).

### Leave room for one more contact

Asterisk refuses a registration that would take an AOR over `max_contacts`, and it answers with `403`. pgw can't tell that `403` from a refused password, so a full AOR looks like a credentials problem. Avoid it by counting what registers on the AOR:

- One contact for each device that the user can have. pgw allows `max_bindings_per_aor`, 10 by default.
- One more, which pgw needs free.
- One for each phone that registers without pgw, such as a desk phone.

In managed mode, pgw by default registers one contact for the user instead of one for each device, so the AOR needs far fewer contacts. Keep `max_contacts` at the count above anyway, because during an upgrade or a rollback that changes how pgw registers, the AOR briefly holds both kinds of contact.

Don't solve this with `remove_existing=yes`. Asterisk then makes room by removing an existing contact, and if that contact belongs to a desk phone, the phone gets no calls until it registers again.

### Special cases

#### Asterisk without Path support

If your Asterisk can't use Path, create the upstream with the `masquerade` contact strategy and leave out `support_path`. pgw then registers its own address as each device's contact. The other settings on this page still apply.

#### One Asterisk for several SIP domains

On a managed upstream with [several domains](https://docs.pgw.sipmicro.services/upstreams/several-domains), pgw registers each user at the user's domain, such as `sip:1001@acme.example.com`. Asterisk looks for an AOR named `1001@acme.example.com` first, and then for `1001`. To keep `1001` at one domain apart from `1001` at another, name each AOR and endpoint with its domain.

#### The realm in managed mode

Asterisk challenges with the realm `asterisk` by default, but in managed mode pgw challenges the apps itself. If your apps were set up with the realm `asterisk`, create the managed upstream with `--realm asterisk`, so that their saved credentials still match. You can't change the realm later.

## Configure FreeSWITCH for pgw

*Create a masquerade upstream and allow several contacts for each user, so that FreeSWITCH sends calls for your apps through pgw.*

When you finish this page, FreeSWITCH accepts registrations that arrive through pgw and sends the calls for those devices back to pgw. FreeSWITCH needs no module and no patch.

### How FreeSWITCH routes calls to pgw

pgw normally asks a PBX to route calls through it with a Path header. FreeSWITCH ignores Path, so it would send each call straight to the phone, which is asleep.

With the `masquerade` contact strategy, pgw registers its own address as the device's contact. FreeSWITCH then sends every call for the device to pgw, and pgw knows from the contact which device the call is for.

### Before you begin

- FreeSWITCH with a SIP profile that your users register to. The examples use the `internal` profile.
- The addresses that FreeSWITCH sends calls from. See [Allow the PBX to send calls to pgw](https://docs.pgw.sipmicro.services/security#allow-the-pbx-to-send-calls-to-pgw).

### Configure the SIP profile

**Step 1. Create the upstream with masquerade**

You choose the contact strategy when you create the upstream, and you can't change it later:

```bash
pgw upstream create --name freeswitch --host pbx.example.com --contact-strategy masquerade --invite-source-cidrs 192.0.2.10/32
```

If you already created the upstream without `masquerade`, delete it with `pgw upstream delete --id <id> --force` and create it again. `--force` also removes the upstream's devices from pgw, and they return when their apps next register.

**Step 2. Allow several contacts for each user**

In managed mode, pgw by default registers one contact for each user and rings the devices itself, so you can skip this step unless the upstream uses `per_device`.

By default, a new registration for a user replaces the previous one, so a second device would log the first one out. In the profile, such as `/etc/freeswitch/sip_profiles/internal.xml`, make FreeSWITCH keep a separate registration for each contact:

```xml
<param name="multiple-registrations" value="contact"/>
```

**Step 3. Restart the profile**

The restart ends the calls in progress on the profile, so choose a quiet moment.

```bash
fs_cli -x "sofia profile internal restart"
```

### Check that it works

Register the app through pgw, then list pgw's bindings:

```bash
pgw binding list
```

The list shows a binding for the account. Close the app and call the account from another phone. The app rings.

### If it doesn't work

| Symptom | Cause and fix |
|---|---|
| REGISTER gets `502 Bad Gateway` with `Warning: 399 pgw "upstream did not keep the Path"` | The upstream uses the default `path` strategy. Create it again with `--contact-strategy masquerade`. |
| A second device logs the first one out | `multiple-registrations` isn't set to `contact` in the profile that the apps register to. |
| A wrong password gets `403 Forbidden`, not `401` | This is how FreeSWITCH answers. pgw counts it toward the [REGISTER ban](https://docs.pgw.sipmicro.services/security#register-ban), as it counts a `401`. |
| Calls get `403 Forbidden` from pgw | FreeSWITCH sends from an address that isn't in the upstream's `invite_source_cidrs`. |

For other symptoms, see [Troubleshooting](https://docs.pgw.sipmicro.services/troubleshooting).

## Use a Kamailio user source

*Have pgw check app passwords against Kamailio's subscriber table in managed mode, so you keep one list of SIP accounts.*

If your SIP accounts already live in Kamailio's database, you don't want to enter them a second time in pgw. With a Kamailio user source, pgw reads each account from the `subscriber` table of Kamailio's `auth_db` module when an app registers. A password that you change in Kamailio works in pgw within a minute, with no step in pgw.

A Kamailio user source is a variant of [managed mode](https://docs.pgw.sipmicro.services/upstreams/managed-mode). pgw checks the app's password against the subscriber row, and then registers at Kamailio with the subscriber's credentials. pgw only reads the database and never writes to it.

### Before you begin

- Kamailio with `auth_db` on MySQL, MariaDB, or PostgreSQL.
- A TCP path from the pgw host to the database. pgw doesn't connect over a Unix socket.

### Create the database user

pgw needs to read two tables and nothing else, so give it a database user that can do only that. Replace `192.0.2.20` with the pgw host's address, and the table names if your schema renames them.

**MySQL or MariaDB**

```sql
CREATE USER 'pgw'@'192.0.2.20' IDENTIFIED BY '<password>';
GRANT SELECT ON kamailio.subscriber TO 'pgw'@'192.0.2.20';
GRANT SELECT ON kamailio.domain TO 'pgw'@'192.0.2.20';
```

**PostgreSQL**

```sql
CREATE ROLE pgw LOGIN PASSWORD '<password>';
GRANT CONNECT ON DATABASE kamailio TO pgw;
GRANT SELECT ON subscriber, domain TO pgw;
```

> **Warning:** An `ha1` value works as a password at Kamailio, so treat read access to the subscriber table as access to every account.

### Create the upstream

**Step 1. Put the database password in the environment**

Read the database user's password into `PGW_KAMAILIO_PASSWORD`, which keeps it out of your shell history and the process list.

```bash
read -rs PGW_KAMAILIO_PASSWORD && export PGW_KAMAILIO_PASSWORD
```

**Step 2. Create the upstream**

Create the upstream in managed mode with `--user-source kamailio`. Set `--host` to Kamailio's SIP address, and the `--kamailio-` flags to its database.

```bash
pgw upstream create --name kamailio --host sip.example.com --mode managed --invite-source-cidrs 192.0.2.10/32 --user-source kamailio --kamailio-driver mysql --kamailio-host db.example.com --kamailio-user pgw --kamailio-database kamailio
unset PGW_KAMAILIO_PASSWORD
```

pgw connects to the database and reads the subscriber table before it creates the upstream, and the domain table too when `use_domain` is on. If one of these checks fails, pgw creates nothing and answers `kamailio check failed:` followed by the check that failed, which is `connect`, `domain table`, or `subscriber table`. The message names only the check, never the driver's own error, because a database driver's message can contain the password.

**Step 3. Set up the app**

In the app, use the subscriber's username, password, and domain.

### Check that it works

Register the app, then run `pgw binding list`. The list shows a binding for the subscriber.

If the list is empty, see [Troubleshooting](https://docs.pgw.sipmicro.services/troubleshooting).

### Database connection options

pgw connects with TLS and checks the database's certificate by default (`--kamailio-tls verify`). For a database with a self-signed certificate, add `--kamailio-tls require`. On a private network, `--kamailio-tls off` connects over plain TCP. The port defaults to 3306 for `mysql` and 5432 for `postgres`. If your schema renames a table or column, set the matching flag.

| Flag | Default |
|---|---|
| `--kamailio-subscriber-table` | `subscriber` |
| `--kamailio-username-column` | `username` |
| `--kamailio-domain-column` | `domain` |
| `--kamailio-password-column` | `password` |
| `--kamailio-ha1-column` | `ha1` |
| `--kamailio-domain-table` | `domain` |
| `--kamailio-domain-table-column` | `domain` |

#### Change the upstream later

You can't change the user source, `use_domain`, or `--realm` later. To change them, delete the upstream and create it again. To change the database settings or the table and column names, run `pgw upstream update`. When `PGW_KAMAILIO_PASSWORD` is set during the update, pgw replaces the stored database password with it. pgw checks the database again before it saves the change.

### Choose use_domain

Set `use_domain` the way your Kamailio sets it. It is on by default. To turn it off, add `--kamailio-use-domain=false` when you create the upstream.

| | `use_domain` on (default) | `use_domain` off |
|---|---|---|
| Which subscriber pgw reads | The row with the username and the domain of the app's REGISTER | The row with the username |
| Domains that apps register to | The upstream's host, and each domain in the domain table | The upstream's host |
| Digest realm | `--realm` when you set one, else the domain as the domain table stores it | `--realm` when you set one, else the upstream's host |

A Kamailio upstream takes no `--domains`, because the table above already decides which domains it serves.

With `use_domain` on, pgw reads the domain table when it starts and again every 60 seconds, so a new domain works within a minute. Until the first read succeeds, pgw tries again every 5 seconds. If a later read fails, pgw keeps the domains that it read last.

### Match the Kamailio realm

A subscriber with only an `ha1` works only when pgw challenges the app in the realm that the `ha1` was computed with. Kamailio's own scripts use the domain as the realm, which is what pgw uses with `use_domain` on. If your Kamailio challenges with a fixed realm instead, set `--realm` to that realm when you create the upstream.

On a Kamailio upstream, pgw challenges apps with MD5 only, because the `ha1` column holds MD5 hashes.

### Block a user

Change the subscriber's password in Kamailio. Then remove the user's devices from pgw.

```bash
pgw user revoke --upstream <upstream-id> 1001@acme.example.com
```

pgw removes the user's devices for that domain at once, together with their registrations at Kamailio. With `use_domain` off, name the user alone: `pgw user revoke --upstream <upstream-id> 1001`. You can then delete the subscriber's row.

Always revoke, and revoke before you delete the row:

- A changed password alone doesn't remove a device, because pgw renews the registration with the new password.
- After you delete a row, pgw removes the user's devices only at their next renewal. Kamailio keeps their registrations until they expire, because pgw has no password left to remove them with.

### Let apps sign in with a token

Apps can register with an access token from your own sign-in service instead of the subscriber's password. pgw still registers them at Kamailio with the subscriber's credentials. See [Sign in with a Bearer token](https://docs.pgw.sipmicro.services/upstreams/bearer-tokens).

### Exempt pgw from flood protection

Add pgw's address to the allow list of Kamailio's `pike` and `ratelimit` modules. Otherwise Kamailio can block pgw after a restart, and with pgw every device behind it. Every renewal sends Kamailio two REGISTERs from pgw's address: one that Kamailio challenges, and one that answers the challenge. After pgw restarts, it renews up to `managed_renewals_per_second` registrations a second at each upstream, 20 by default.

### Monitor the user source

Watch the `unavailable` result of `pgw_user_source_lookups_total`. A growing count means that pgw can't read the database. Apps then get `500` with `Retry-After: 5`, and pgw keeps their registrations.

pgw also reports the query time in `pgw_user_source_lookup_seconds`, the number of loaded domains in `pgw_kamailio_domains`, and failed reads of the domain table in `pgw_kamailio_domain_load_failures_total`. See [Metrics](https://docs.pgw.sipmicro.services/metrics).
