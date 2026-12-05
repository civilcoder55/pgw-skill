# Managed mode, Bearer tokens, and several domains

Converted from the pgw docs at https://docs.pgw.sipmicro.services. The docs site has the latest version.

## Contents

- [Managed mode](#managed-mode) (https://docs.pgw.sipmicro.services/upstreams/managed-mode)
  - [When to use managed mode](#when-to-use-managed-mode)
  - [How managed mode works](#how-managed-mode-works)
  - [One contact for each user, or one for each device](#one-contact-for-each-user-or-one-for-each-device)
  - [When pgw removes a device](#when-pgw-removes-a-device)
  - [Settings](#settings)
- [Set up managed mode](#set-up-managed-mode) (https://docs.pgw.sipmicro.services/upstreams/set-up-managed-mode)
  - [Before you begin](#before-you-begin)
  - [Create the upstream and its users](#create-the-upstream-and-its-users)
  - [Check that it works](#check-that-it-works)
  - [If it doesn't work](#if-it-doesnt-work)
  - [Use a different authentication name](#use-a-different-authentication-name)
  - [Manage users](#manage-users)
  - [Choose how pgw registers devices](#choose-how-pgw-registers-devices)
  - [Turn off the refresh push](#turn-off-the-refresh-push)
- [Sign in with a Bearer token](#sign-in-with-a-bearer-token) (https://docs.pgw.sipmicro.services/upstreams/bearer-tokens)
  - [Before you begin](#before-you-begin)
  - [Turn on Bearer tokens](#turn-on-bearer-tokens)
  - [Check that it works](#check-that-it-works)
  - [If it doesn't work](#if-it-doesnt-work)
  - [Sign a user out](#sign-a-user-out)
  - [How pgw handles signing keys](#how-pgw-handles-signing-keys)
- [Serve several SIP domains on one PBX](#serve-several-sip-domains-on-one-pbx) (https://docs.pgw.sipmicro.services/upstreams/several-domains)
  - [How pgw picks the upstream](#how-pgw-picks-the-upstream)
  - [Before you begin](#before-you-begin)
  - [Add the domains](#add-the-domains)
  - [Check that it works](#check-that-it-works)
  - [If it doesn't work](#if-it-doesnt-work)
  - [If apps connect to the customer's domain](#if-apps-connect-to-the-customers-domain)
  - [Add users at each domain](#add-users-at-each-domain)

## Managed mode

*In managed mode, pgw checks each app's SIP password and keeps the registration at the PBX alive itself.*

In the default mode, passthrough, a sleeping app must wake up every time its registration at the PBX is about to expire. That works well with registrations of an hour. With a PBX that grants only a few minutes, pgw has to wake every phone every few minutes. That drains batteries, and the app stays reachable only while every one of those pushes arrives.

In managed mode, pgw registers at the PBX on the user's behalf and renews as often as the PBX wants. The app registers with pgw alone, on a schedule that pgw sets.

### When to use managed mode

| | Passthrough (default) | Managed |
|---|---|---|
| Who checks the app's password | The PBX | pgw |
| Passwords that pgw stores | None | One for each user, encrypted |
| Who keeps the registration at the PBX | The app, woken by refresh pushes | pgw |
| The PBX must support the Path header | Yes, unless the upstream uses `masquerade` | No |

Use managed mode when:

- Your PBX grants short registrations.
- You want to ring all of a user's devices from pgw, with one contact at the PBX.
- Your apps sign in with a token instead of a SIP password.

Stay with passthrough when you don't want SIP passwords stored anywhere except the PBX.

You choose the mode when you create an upstream, and you can't change it afterward.

### How managed mode works

Example Corp moves user `1001` to managed mode. It gives pgw the password for `1001`, which pgw stores encrypted. From then on, the app's registration with pgw and pgw's registration at the PBX are separate:

```mermaid
sequenceDiagram
    participant App
    participant pgw
    participant PBX
    App->>pgw: REGISTER
    pgw-->>App: 401 Unauthorized (pgw's challenge)
    App->>pgw: REGISTER with credentials
    pgw->>PBX: REGISTER with pgw's Contact and the stored password
    PBX-->>pgw: 200 OK
    pgw-->>App: 200 OK
    Note over pgw,PBX: pgw renews before each grant expires
```

1. **The app registers with pgw.** pgw sends the digest challenge itself and checks the answer against the stored password. The app uses the same username and password as before.
2. **pgw registers at the PBX.** It sends its own REGISTER, with its own address as the contact and the stored password. The PBX never sees the app's push token.
3. **pgw keeps renewing.** It renews before each grant from the PBX expires, however short the grant is. The app isn't involved.

Calls work as in passthrough mode: the PBX sends the INVITE to pgw, and pgw wakes the app with a call push.

pgw still sends each iOS and Android app a refresh push before the app's own registration with pgw expires, so that pgw knows the device is alive. Against a PBX with short registrations, these pushes are far less frequent than the refresh pushes of passthrough mode. A late one costs no calls, because the registration at the PBX doesn't depend on it.

### One contact for each user, or one for each device

By default, pgw registers one contact at the PBX for each user, however many devices the user has. When a call arrives, pgw rings all of the user's devices at once, and the first one to answer takes the call.

| | `per_user` (default) | `per_device` |
|---|---|---|
| Contacts at the PBX | One for each user | One for each device |
| Who rings the devices | pgw, all at once | The PBX, by its own rules |
| Room needed at the PBX | One free contact for each user | One contact for each device |

Use `per_user` unless a feature of your PBX must act on a single device. To change it, see [Set up managed mode](https://docs.pgw.sipmicro.services/upstreams/set-up-managed-mode#choose-how-pgw-registers-devices).

### When pgw removes a device

In managed mode, a registration no longer expires on its own, so pgw decides when a device is gone:

| Case | What pgw does |
|---|---|
| The device hasn't registered for 7 days (`credential_silence_purge`) | Removes it. A live app registers on every refresh push, so normally only an uninstalled app stays silent that long. An app with the refresh push turned off, or a browser app, can also stay silent while it still works. |
| The push service reports that the token is no longer valid | Removes it at once. |
| The device registered without push, such as a desktop softphone, and its connection closed | Removes it within about 5 seconds, because pgw has no way to reach it. |
| The PBX refuses the stored password five times in a row | Removes the user's devices, or the one device with `per_device`. See [Troubleshooting](https://docs.pgw.sipmicro.services/troubleshooting#register-gets-502-bad-gateway). |

The user and the stored password stay. A removed device comes back the next time its app registers.

### Settings

| Setting | Default | What it does |
|---|---|---|
| `managed_registration` | `per_user` | One contact at the PBX for each user, or `per_device`. You can override it for one upstream. |
| `managed_refresh_push` | `true` | Whether apps get a refresh push before their registration with pgw expires. You can override it for one app. |
| `managed_renewals_per_second` | `20` | How fast pgw renews at each upstream after a restart, when every registration is due at once. |
| `credential_silence_purge` | `168h` | How long a device can stay silent before pgw removes it. |

## Set up managed mode

*Create a managed upstream, add a user for each SIP account, and manage those users.*

When you finish this page, pgw checks your apps' passwords and keeps their registrations at the PBX alive. To decide whether you want this, read [Managed mode](https://docs.pgw.sipmicro.services/upstreams/managed-mode) first.

### Before you begin

- A PBX that pgw can reach, and the addresses that it sends calls from.
- The password of each SIP account that will register through pgw. pgw needs it to register at the PBX.
- Room at the PBX for one more contact for each user. See the page for your PBX.

You can't change the mode of an upstream, and two upstreams can't share a host. So if you already have a passthrough upstream for the same PBX, delete it first. `pgw upstream delete` needs `--force` while devices are registered through the upstream.

### Create the upstream and its users

**Step 1. Create the upstream in managed mode**

```bash
pgw upstream create --name office --host pbx.example.com --mode managed --invite-source-cidrs 192.0.2.10/32
```

The answer shows the new upstream's `id`. You need it in the next step.

**Step 2. Add a user for each SIP account**

pgw reads the password from the variable `PGW_USER_PASSWORD`, so that the password stays out of your shell history. `read -rs` asks for the password without showing it:

```bash
read -rs PGW_USER_PASSWORD && export PGW_USER_PASSWORD
pgw user create --upstream <upstream-id> --username 1001
unset PGW_USER_PASSWORD
```

To load many users, call `POST /api/v1/upstreams/{id}/users` from your provisioning system, or list them in a [tenant file](https://docs.pgw.sipmicro.services/config-as-code/tenant-file).

**Step 3. Register the app**

Register the app as before. It keeps the username and password that it used at the PBX, so nothing changes on the phone.

### Check that it works

```bash
pgw binding list
```

The list shows a binding for `1001`. At the PBX, the user has one contact, and its address is pgw's.

### If it doesn't work

| Symptom | Cause and fix |
|---|---|
| The app gets `401` again and again | The password in pgw differs from the one in the app. Set it again with `pgw user set --id <user-id> --password`, with the password in `PGW_USER_PASSWORD`. |
| The app gets `502 Bad Gateway` | The PBX refused pgw's own registration: the stored password is wrong at the PBX, or the user has no free contact there. See [Troubleshooting](https://docs.pgw.sipmicro.services/troubleshooting#register-gets-502-bad-gateway). |
| The app gets `403 Forbidden` | The app authenticates with a username that differs from the user part of its SIP address. Set the app's authentication username to the same value, such as `1001`. |

### Use a different authentication name

Some PBXs authenticate an extension under another name, such as extension `1001` with the name `1001-auth`. Give pgw both. Apps register as `1001`, and pgw authenticates to the PBX as `1001-auth`:

```bash
pgw user create --upstream <upstream-id> --username 1001 --auth-username 1001-auth
```

### Manage users

| Task | Command |
|---|---|
| Change a password, after you change it at the PBX | `pgw user set --id <user-id> --password`, with the new password in `PGW_USER_PASSWORD` |
| Disable a user | `pgw user set --id <user-id> --enabled=false` |
| Delete a user | `pgw user delete --id <user-id>` |
| Sign out a user's devices | `pgw user revoke --upstream <upstream-id> 1001` |

When you disable or delete a user, pgw removes the user's devices at once, together with the registration at the PBX.

### Choose how pgw registers devices

By default, pgw registers one contact for each user and rings the user's devices itself. To register one contact for each device instead, so that the PBX rings them by its own rules, set `--managed-registration per_device`:

```bash
pgw upstream update --id <upstream-id> --managed-registration per_device
```

The change starts within about 5 seconds. pgw registers each user in the new way and then removes the old registration, so the PBX briefly holds both. Before you switch, give each user room at the PBX for the user's devices plus one. For the setting, see the page for your PBX: [Asterisk](https://docs.pgw.sipmicro.services/pbx/asterisk#leave-room-for-one-more-contact) or [FreeSWITCH](https://docs.pgw.sipmicro.services/pbx/freeswitch#configure-the-sip-profile).

> **Warning:** To change how an upstream registers, always run `pgw upstream update` on the running gateway. Don't change the `managed_registration` default in `config.yaml` and restart, because after a restart pgw can't remove the previous registrations at the PBX, and they stay until they expire.

### Turn off the refresh push

In managed mode, a refresh push only tells pgw that the device is alive. To stop waking the device for that, turn the refresh push off for one app:

```bash
pgw app set-managed-refresh-push --id <app-id> --value off
```

Without the push, a sleeping device never contacts pgw, so pgw removes it after 7 days of silence (`credential_silence_purge`) even when it is alive. Raise that setting if you turn the push off.

## Sign in with a Bearer token

*Let apps register with a short-lived access token from your sign-in service, so that they never hold a SIP password.*

An app behind your own sign-in, such as a browser softphone, shouldn't need a SIP password as well. With Bearer tokens, your sign-in service issues the app a short-lived token for the user. The app sends the token in its REGISTER, pgw checks it, and pgw registers at the PBX with the user's stored password.

This works only on a [managed mode](https://docs.pgw.sipmicro.services/upstreams/managed-mode) upstream, because pgw must hold the password that the app doesn't have.

### Before you begin

- A managed upstream with its users. See [Set up managed mode](https://docs.pgw.sipmicro.services/upstreams/set-up-managed-mode).
- A sign-in service that can sign JSON Web Tokens with an ES256 key and publish its public keys at an HTTPS URL.

### Turn on Bearer tokens

**Step 1. Turn on Bearer tokens for the managed upstream**

Set `--app-auth` to `both` to accept a token or the user's password, or to `bearer` to accept only a token.

```bash
pgw upstream update --id <upstream-id> --app-auth both --bearer-issuer https://id.example.com --bearer-audience pgw --bearer-jwks-url https://id.example.com/.well-known/jwks.json
```

**Step 2. Issue tokens that pgw accepts**

| Part | Requirement |
|---|---|
| Signature | ES256, with a P-256 key that the JSON Web Key Set at `--bearer-jwks-url` holds |
| Header | `alg` `ES256`, `typ` `at+jwt`, and the key's `kid` |
| `iss` | Exactly `--bearer-issuer` |
| `aud` | `--bearer-audience`, alone or in a list |
| `sub` | The user's SIP URI, such as `sip:1001@pbx.example.com`. Its user and host must match the REGISTER's To URI. |
| `exp`, `iat` | Required. `nbf` is optional. pgw allows 30 seconds of clock difference. |
| Size | At most 8 KiB |

**Step 3. Send the token from the app**

In each REGISTER, send `Authorization: Bearer <token>`. pgw checks the token only when the app registers. pgw then renews at the PBX without the token, so a token lifetime of a few minutes is enough.

### Check that it works

Register the app with a token, then run `pgw binding list`. The list shows a binding for the user in the token's `sub`.

### If it doesn't work

| Answer to the REGISTER | Cause |
|---|---|
| `401` with `error="invalid_token"` | The token is invalid or expired, or its user is unknown or disabled. With `log_level: debug`, pgw logs `bearer token refused` with the check that failed. |
| `403 Forbidden` | The token's `sub` names a different user from the one in the REGISTER's To URI. |
| `500` with `Retry-After: 5` | pgw can't fetch the keys at `--bearer-jwks-url`. |

The first two count toward the [REGISTER ban](https://docs.pgw.sipmicro.services/security#register-ban).

### Sign a user out

An expired token doesn't sign anyone out, because pgw keeps the registration at the PBX alive without it. When a user signs out of your service, tell pgw:

```bash
pgw user revoke --upstream <upstream-id> 1001
```

Your sign-in service can do the same with `POST /api/v1/upstreams/{id}/revocations`.

### How pgw handles signing keys

pgw fetches the key set over HTTPS and refreshes it every hour. When a token is signed with a key that pgw doesn't know, pgw fetches the set again, at most once a minute, so a new signing key works as soon as you publish it. pgw never logs a token.

## Serve several SIP domains on one PBX

*List your customers' SIP domains on one upstream, so that pgw sends registrations for all of them to the same PBX.*

Example Corp starts hosting two customers on its PBX. Their users register as `1001@acme.example.com` and `1001@globex.example.com`, and both must reach the PBX at `pbx.example.com`. When you finish this page, one upstream serves `pbx.example.com`, `acme.example.com`, and `globex.example.com`.

### How pgw picks the upstream

pgw reads the domain that an app registers to and looks for the upstream that serves it. An upstream serves these names:

- Its **host**, which is also the address that pgw sends to.
- Its **domains**, a list of other names. An entry is a DNS name, or a wildcard such as `*.customers.example.com`, which matches every name under it.

An exact name always wins over a wildcard, and a longer wildcard wins over a shorter one. A registration to a name that no upstream serves gets `404 Unknown Domain`.

pgw matches names, not addresses. List a domain even when its DNS record already points at the PBX.

### Before you begin

- An upstream for the PBX, or the values to create one.
- A PBX that already accepts each domain, as it would if the apps registered to it directly.

An upstream with a [Kamailio user source](https://docs.pgw.sipmicro.services/pbx/kamailio-user-source) takes no domain list. With `use_domain`, it reads its domains from Kamailio's domain table.

### Add the domains

**Step 1. List the domains on the upstream**

Quote the list, so that the shell doesn't expand a `*`:

**CLI**

```bash
pgw upstream update --id <upstream-id> --domains 'acme.example.com,globex.example.com'
```

`--domains` replaces the whole list. To create a new upstream with domains, pass the same flag to `pgw upstream create`.

**Tenant file**

```yaml
upstreams:
  - name: office
    host: pbx.example.com
    invite_source_cidrs: [192.0.2.10/32]
    domains:
      - acme.example.com
      - globex.example.com
```

To accept every customer under one name without listing each, use a wildcard, such as `'*.customers.example.com'`.

**Step 2. Set the domain in each app**

In each app, set the account's domain to the customer's domain, such as `acme.example.com`. The outbound proxy stays pgw's address.

### Check that it works

Register an app at `1001@acme.example.com`, then run `pgw binding list`. The binding's address of record shows the customer's domain. At the PBX, the registration arrives for `1001@acme.example.com`, so `1001` at Acme and `1001` at Globex stay two accounts.

### If it doesn't work

| Symptom | Cause and fix |
|---|---|
| REGISTER gets `404 Unknown Domain` | No upstream serves the name that the app registered to. Compare the app's domain with the list. |
| The update fails with `409` and `is already served by another upstream` | Another upstream, yours or another tenant's, already lists the name. A name belongs to one upstream. |
| The update fails with `400` | The wildcard is too broad. pgw refuses a wildcard on a public suffix, such as `*.com` or `*.co.uk`, and on a single label, such as `*.lan`. |
| The update fails with `409` and `every user of an upstream with domains needs a domain` | The upstream is in managed mode and already has users. See [Add domains to an upstream that has users](#add-domains-to-an-upstream-that-has-users). |

### If apps connect to the customer's domain

Apps normally use pgw as their outbound proxy, so they connect to pgw's hostname, and pgw needs a certificate for that name only. If your apps instead connect to the customer's domain, two more things must be true:

1. Each domain's DNS record points at pgw.
2. pgw's certificate covers every domain, because pgw serves one certificate to all apps. A wildcard certificate covers one level: `*.customers.example.com` covers `a.customers.example.com`, but not `eu.a.customers.example.com`.

### Add users at each domain

In managed mode, pgw holds the users, so it must know which domain each one belongs to. Name the domain when you create the user:

```bash
pgw user create --upstream <upstream-id> --username 1001 --domain acme.example.com
pgw user create --upstream <upstream-id> --username 1001 --domain globex.example.com
```

These are two users, each with its own password, devices, and registration at the PBX.

pgw registers each user at the PBX in the user's domain. The REGISTER goes to the upstream's host, with the Request-URI `sip:acme.example.com` and the To and From `sip:1001@acme.example.com`. A PBX that finds an account by its user part alone treats `1001` at both domains as one account. If your PBX can find an account by user and domain, name each account with its domain, such as `1001@acme.example.com`. On a PBX that can't tell the domains apart, give each domain its own usernames.

To sign out a user's devices, name the user with its domain:

```bash
pgw user revoke --upstream <upstream-id> 1001@acme.example.com
```

#### Add domains to an upstream that has users

A user on an upstream without domains has no domain, and a user's domain can't change. So `pgw upstream update --domains` fails on an upstream that already has users:

```text
pgw: PATCH /api/v1/upstreams/<upstream-id>: 409 Conflict: every user of an upstream with domains needs a domain that it serves
```

Add the domains and the users' domains in one sync instead.

> **Warning:** The sync deletes every user of the upstream and creates each one again at the user's domain. pgw removes the users' devices and their registrations at the PBX, and the devices get no calls until each app registers again. Run the sync when few calls come in.

**Step 1. Export the configuration**

```bash
pgw config export --out pgw.yaml
```

**Step 2. Add the domains to the file**

Add `domains` to the upstream and a `domain` to each user. Give a user the upstream's host when you don't change that user's apps, or a customer's domain otherwise. The sync creates the users again, so name each password with `password_env` or `password_file`.

```yaml
upstreams:
  - name: office
    host: pbx.example.com
    invite_source_cidrs: [192.0.2.10/32]
    mode: managed
    domains:
      - "*.customers.example.com"
    users:
      - username: "1001"
        domain: acme.customers.example.com
        password_env: PGW_PASSWORD_1001
        enabled: true
```

**Step 3. Preview and apply the change**

`--prune` deletes the users without a domain.

```bash
pgw config sync pgw.yaml --prune --dry-run
pgw config sync pgw.yaml --prune --yes
```

**Step 4. Update the apps**

For each user that you moved to a customer's domain, set the account's domain in the user's apps.

#### Remove a domain

`pgw upstream update --domains` fails with `409` when the new list no longer serves a user's domain. Delete the domain's users first.

1. List the upstream's users with `pgw user list --upstream <upstream-id>`.
2. Delete each user of the domain with `pgw user delete --id <user-id>`. pgw removes the user's devices and their registrations at the PBX.
3. Remove the domain with `pgw upstream update --domains`.

In a tenant file, remove the domain and its users, and sync with `--prune`.
