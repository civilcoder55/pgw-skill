# Tenant: concepts and the tenant file

Converted from the pgw docs at https://docs.pgw.sipmicro.services. The docs site has the latest version.

## Contents

- [Concepts](#concepts) (https://docs.pgw.sipmicro.services/concepts)
  - [Records that you create](#records-that-you-create)
  - [The record that pgw creates](#the-record-that-pgw-creates)
  - [Choices for each upstream](#choices-for-each-upstream)
  - [Call delivery settings](#call-delivery-settings)
- [Keep a tenant in a file](#keep-a-tenant-in-a-file) (https://docs.pgw.sipmicro.services/config-as-code/tenant-file)
  - [How a sync works](#how-a-sync-works)
  - [Before you begin](#before-you-begin)
  - [Export, edit, and sync](#export-edit-and-sync)
  - [How pgw matches records](#how-pgw-matches-records)
  - [Remove records with --prune](#remove-records-with---prune)
  - [Secret references](#secret-references)
  - [What a sync can't change](#what-a-sync-cant-change)
- [Run a sync in CI](#run-a-sync-in-ci) (https://docs.pgw.sipmicro.services/config-as-code/sync-in-ci)
  - [Before you begin](#before-you-begin)
  - [Set up the pipeline](#set-up-the-pipeline)
  - [Example: GitHub Actions](#example-github-actions)
  - [How a sync decides when to ask](#how-a-sync-decides-when-to-ask)
  - [Changes between the preview and the apply](#changes-between-the-preview-and-the-apply)
  - [Handle a timeout](#handle-a-timeout)

## Concepts

*The three records that you create in pgw, the one that pgw creates for you, and the two choices that you make for each PBX.*

This page follows one user through pgw. Example Corp runs a PBX at `pbx.example.com` and gives its staff an iOS app, `com.example.phone`. User `1001` misses calls whenever the phone is locked, so Example Corp installs pgw at `pgw.example.com`.

To make the phone ring, Example Corp creates three records. pgw adds a fourth when the app registers.

```mermaid
flowchart LR
    T[Tenant<br/>Example Corp] --> A[App<br/>com.example.phone]
    T --> U[Upstream<br/>pbx.example.com]
    A -.-> B[Binding<br/>1001 on one iPhone]
    U -.-> B
```

### Records that you create

#### Tenant

A tenant is your workspace in pgw. It owns your apps and upstreams, and it has the API key that your commands and API requests use.

You create the tenant once, with `pgw bootstrap`, right after pgw starts for the first time.

#### App

An app record gives pgw what it needs to push to one of your apps: the app's identifier and your push credentials for it. Example Corp creates one app record for `com.example.phone`, with the APNs key from its Apple developer account. pgw encrypts the key before it stores it.

You create one app record for each platform that you ship:

| Platform | pgw identifies the app by | Credentials |
|---|---|---|
| iOS | The bundle ID | An APNs key from your Apple developer account. See [iOS apps](https://docs.pgw.sipmicro.services/apps/ios). |
| Android | The Firebase project that the app belongs to | A Firebase service account. See [Android apps](https://docs.pgw.sipmicro.services/apps/android). |
| Web | One web app for each tenant | A VAPID key, which pgw generates for you. See [Web apps](https://docs.pgw.sipmicro.services/apps/web). |

#### Upstream

An upstream tells pgw about one of your PBXs. When an app registers, pgw reads the SIP domain in the request and sends the registration to the upstream that owns that domain.

Most setups need one upstream. Example Corp creates one for `pbx.example.com`, so every registration for `1001@pbx.example.com` goes to that PBX.

An upstream also lists the addresses that the PBX sends calls from. pgw accepts calls from those addresses and refuses them from anywhere else.

You choose a [mode](#mode) and a [contact strategy](#contact-strategy) when you create the upstream. The defaults suit most PBXs.

### The record that pgw creates

#### Binding

A binding is one registered device. When user `1001` signs in on an iPhone, the app registers through pgw, and pgw creates a binding that ties together three things:

- The SIP account, `sip:1001@pbx.example.com`.
- The device's push token, which the app sent in its REGISTER.
- The device's registration at the PBX.

When a call for `1001` arrives, the binding tells pgw which device to wake and where to deliver the call. If `1001` also signs in on a tablet, that is a second binding, and both devices ring.

You never create a binding. pgw removes a binding when the app unregisters, when its registration expires, when you delete it, or when the push service reports that the push token is no longer valid. pgw also removes a binding to keep an account within `max_bindings_per_aor`, and in managed mode a binding whose device hasn't registered for `credential_silence_purge`.

### Choices for each upstream

You make both choices when you create the upstream, and you can't change them afterward. To change one, delete the upstream and create it again.

#### Mode

The mode decides who checks the SIP password, and who keeps the device registered at the PBX.

| | Passthrough (default) | Managed |
|---|---|---|
| Who checks the password | The PBX. pgw passes the challenge and the answer along and never sees the password. | pgw. You give pgw each user's password, which it stores encrypted. |
| Who keeps the registration alive | The app. Before the registration expires, pgw sends a refresh push, and the app wakes and registers again. | pgw. It renews at the PBX itself, so the app wakes far less often. |

Start with passthrough. It needs no user records, and your PBX stays the only system that holds passwords.

Choose managed mode when your PBX grants only short registrations, because waking every app every few minutes drains batteries. Managed mode needs each SIP account's password, either as a user record in pgw or from a Kamailio database. See [Managed mode](https://docs.pgw.sipmicro.services/upstreams/managed-mode).

#### Contact strategy

The contact strategy decides how the PBX learns to send a device's calls to pgw.

| Strategy | What the PBX stores | Use it when |
|---|---|---|
| `path` (default) | The app's own contact, plus a Path header that names pgw. Path is the standard way (RFC 3327) for a proxy to say "send this device's calls through me". | Your PBX supports Path. |
| `masquerade` | pgw's address as the contact. | Your PBX ignores Path. Managed mode always uses it. |

The page for your PBX says which one to use.

### Call delivery settings

These settings control what happens between the PBX's INVITE and the phone ringing. Set them in `config.yaml`. The defaults work for most setups.

| Setting | Default | What it does |
|---|---|---|
| `hold_seconds` | `30` | How long pgw holds a call while the app wakes. After that, pgw answers the PBX with `480 Temporarily Unavailable` and sends the app a missed-call push. |
| `delivery_mode` | `provisional` | What pgw does when the app still has an open connection. With `provisional`, pgw tries that connection first and pushes only if the app stays silent. With `always_push`, pgw pushes for every call. You can override it for one app. |
| `provisional_timeout` | `3s` | How long pgw waits on the open connection before it pushes. |
| `max_bindings_per_aor` | `10` | How many devices one SIP account keeps. When one more registers, pgw removes the device that registered least recently. |

For every setting, see the [settings reference](https://docs.pgw.sipmicro.services/reference/settings).

## Keep a tenant in a file

*Describe your apps, upstreams, and users in one YAML file, preview each change, and apply it in one step.*

Changes that you make one command at a time are hard to review and hard to repeat. A tenant file puts your tenant's apps, upstreams, and managed mode users in one file. You edit the file, pgw shows you what would change, and you apply it. Because the file holds no secrets, you can keep it in git and set up a second install from it.

### How a sync works

`pgw config sync` compares the file with what the tenant has now and builds a plan:

- pgw **creates** a record that the file has and the tenant lacks.
- pgw **updates** a record whose fields differ.
- pgw **leaves alone** a record that the tenant has and the file lacks, unless you pass `--prune`.

pgw applies the plan as one transaction. If any part fails, nothing changes.

pgw reads the file only when you run a sync, and its database stays the source of truth. So a change that someone makes with the CLI stays in place until the next sync puts the file's values back.

### Before you begin

- The tenant's API key, in `PGW_API_KEY`. `pgw bootstrap` saves it in `.env`.
- The secret of each record that the file creates: the APNs key, the Firebase service account, or the SIP password.

### Export, edit, and sync

**Step 1. Export the tenant**

```bash
pgw config export --out pgw.yaml
```

Start from an export, not an empty file. An export lists every field that has a value, so a later sync changes only what you edit:

```yaml
apps:
  - platform: ios
    bundle_id: com.example.phone
    apns_team_id: ABCDE12345
    apns_key_id: ABC123DEFG
    apns_environment: production
upstreams:
  - name: office
    host: pbx.example.com
    port: 5060
    transport: udp
    max_expires: 3600
    invite_source_cidrs:
      - 192.0.2.10/32
    strict_path: true
    contact_strategy: masquerade
    keepalive_seconds: 30
    mode: managed
    user_source: pgw
    app_auth: digest
    users:
      - username: "1001"
        enabled: true
      - username: "1002"
        auth_username: bob-auth
        enabled: true
```

A sync of the unchanged export prints `nothing to change`.

**Step 2. Move each secret into a file or an environment variable**

Keep the secret files out of version control.

```bash
mkdir -p secrets
cp AuthKey_ABC123DEFG.p8 secrets/
chmod 600 secrets/*
```

**Step 3. Add a reference to each secret**

Name each secret with `<field>_file` and a path, or `<field>_env` and the name of an environment variable. A relative path starts at the folder of the YAML file. [Secret references](#secret-references) lists every field.

```yaml
apps:
  - platform: ios
    bundle_id: com.example.phone
    apns_team_id: ABCDE12345
    apns_key_id: ABC123DEFG
    apns_key_pem_file: secrets/AuthKey_ABC123DEFG.p8
    apns_environment: production
upstreams:
  - name: office
    host: pbx.example.com
    # ...the other fields of the export...
    users:
      - username: "1001"
        password_env: PGW_PASSWORD_1001
        enabled: true
      - username: "1002"
        auth_username: bob-auth
        password_file: secrets/1002.password
        enabled: true
```

A record that the sync creates needs its secret, so add every reference before you use the file on a new install. When the file names a secret, pgw compares it with the stored one and shows the field as changed when it differs.

**Step 4. Preview the change**

```bash
read -rs PGW_PASSWORD_1001 && export PGW_PASSWORD_1001
pgw config sync pgw.yaml --dry-run
```

pgw prints one line for each change, then the count of creates, updates, and deletes. An update names the fields that change. A changed secret appears by its field name, never its value.

```text
  ~ upstream pbx.example.com  keepalive_seconds
  ~ user pbx.example.com/1002  password
  + user pbx.example.com/1003
+1 ~2 -0
```

`+` marks a create, `~` an update, and `-` a delete. A dry run changes nothing.

**Step 5. Apply the change**

```bash
pgw config sync pgw.yaml
```

pgw prints the plan again, applies it, and prints `applied`.

### How pgw matches records

The file contains no IDs. pgw recognizes a record by the fields that identify it:

| Record | Identified by |
|---|---|
| App | `platform` and `bundle_id` |
| Upstream | `host` |
| User | The upstream's `host`, the user's `domain`, and its `username` |

If you change an identifying field, pgw treats the record as a new one. Changing an upstream's `host` creates a second upstream, and with `--prune` deletes the first, together with its users and devices.

A field that you leave out of the file returns to its default. The exceptions are every secret, a user's `enabled`, and an upstream's `app_auth` and `bearer` settings, which keep their current value when you leave them out. Setting `app_auth: digest` removes the `bearer` settings.

An unknown key is an error, so pgw rejects a misspelled field instead of ignoring it. The file must hold one YAML document.

### Remove records with --prune

With `--prune`, pgw deletes each app, upstream, and user that the tenant has and the file leaves out, within the sections that the file names:

- A file without the `apps:` key leaves every app alone. A file without `upstreams:` leaves every upstream and its users alone.
- An upstream without the `users:` key keeps its users.
- An empty list deletes every record of that kind. `upstreams: []` deletes every upstream, and `users: []` deletes all of that upstream's users.

An export always writes `apps:` and `upstreams:`, and it writes `users:` for each upstream whose users pgw stores. It writes a key that has no records as `[]`. So `--prune` deletes each record that you remove from an exported file. `--prune` never deletes the users of a Kamailio upstream.

| Deleted record | What happens to its devices |
|---|---|
| App | pgw removes its devices and unregisters its managed devices at the PBX. |
| Upstream | pgw removes its users and devices, and unregisters the devices of its managed mode users at the PBX. The PBX keeps the other devices' registrations until they expire, and pgw refuses the calls that the PBX sends to them meanwhile. |
| User | pgw removes its devices and unregisters them at the PBX. |

The plan marks each delete with `-`, and shows the number of devices that a deleted app or upstream has. When the plan deletes a record, pgw asks before it applies:

```bash
pgw config sync pgw.yaml --prune
```

```text
  - user pbx.example.com/1003
+0 ~0 -1
Apply these changes? [y/N]
```

Type `y` or `yes` to apply. If the tenant changes before you answer, pgw applies nothing, and you run the sync again. To delete from a script, see [Run a sync in CI](https://docs.pgw.sipmicro.services/config-as-code/sync-in-ci).

### Secret references

| Record | Secret | File form | Variable form |
|---|---|---|---|
| iOS app | APNs `.p8` key | `apns_key_pem_file` | `apns_key_pem_env` |
| Android app | Firebase service account key | `fcm_service_account_json_file` | `fcm_service_account_json_env` |
| Web app | VAPID private key, optional | `vapid_private_key_pem_file` | `vapid_private_key_pem_env` |
| Upstream with a Kamailio user source | Database password, under `kamailio` | `password_file` | `password_env` |
| User | SIP password | `password_file` | `password_env` |

- Give each secret in one form. Setting both is an error.
- A secret written as a value, such as `password:` or `apns_key_pem:`, is an error that names the record and the field.
- An unset or empty variable is an error.
- An `_env` reference can name a `PGW_` variable from the `.env` file in the folder where you run `pgw`. A name without the `PGW_` prefix resolves only from the shell.
- pgw reads a key file whole. From a password file, pgw drops one trailing line break.
- A web app without a VAPID key gets a new one when the sync creates it, and keeps it on later syncs. To move a web app to a new tenant with its browser subscriptions, write the key with `pgw app export-vapid-key` and name it in `vapid_private_key_pem_file`. A key that differs from the app's is an error, because a new key ends every subscription.

pgw never prints a secret. An error names the record, the field, and the variable or path.

### What a sync can't change

- **Tenants, API keys, devices, push history, and bans** aren't in the file.
- **Users of a Kamailio user source** live in Kamailio. A file that lists them is an error.
- **An upstream's `mode`, `contact_strategy`, `realm`, `user_source`, and `kamailio.use_domain`** are fixed when the upstream is created. A sync that changes one fails and names the field. To change one, remove the upstream from the file, sync with `--prune`, add it back with the new value, and sync again. This deletes the upstream's users and devices.

Any error stops the whole sync, and a dry run fails in the same way, so you find a problem before anything changes.

## Run a sync in CI

*Preview a tenant file change in one pipeline step, and apply it with pgw config sync --yes after a person reviews the preview.*

`pgw config sync` applies a plan without asking when the plan only creates and updates. Without a terminal, it refuses a plan that deletes unless you pass `--yes`.

### Before you begin

- A tenant file. See [Keep a tenant in a file](https://docs.pgw.sipmicro.services/config-as-code/tenant-file).
- The `pgw` binary on the CI runner.
- A network path from the runner to pgw's admin API. Pass its URL with `--admin <url>`. The admin API serves plain HTTP, so put it behind HTTPS or a tunnel. The `pgw` command warns when `--admin` is an `http` URL to a non-loopback address, because the API key then crosses the network unencrypted.
- `PGW_API_KEY` and each secret variable that the file names, set from your CI system's secret store.

### Set up the pipeline

**Step 1. Preview the plan**

Run a dry run on every change to the file.

```bash
pgw config sync pgw.yaml --prune --dry-run --admin https://pgw-admin.example.com
```

**Step 2. Hold the apply step for review**

Use your CI system's manual approval, such as a protected environment, so that a person reads the plan before the apply step runs.

**Step 3. Apply the change**

```bash
pgw config sync pgw.yaml --prune --yes --admin https://pgw-admin.example.com
```

pgw prints the plan, then `applied`:

```text
  - user pbx.example.com/1003
+0 ~0 -1
applied
```

A pipeline that never deletes needs neither `--prune` nor `--yes`.

### Example: GitHub Actions

The following workflow previews the plan on each pull request that changes the file, and applies it on the main branch after an approval on the `pgw-production` environment.

```yaml
name: pgw tenant
on:
  pull_request:
    paths: [pgw.yaml]
  push:
    branches: [main]
    paths: [pgw.yaml]

jobs:
  preview:
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pgw config sync pgw.yaml --prune --dry-run --admin "$PGW_ADMIN"
        env:
          PGW_ADMIN: ${{ vars.PGW_ADMIN }}
          PGW_API_KEY: ${{ secrets.PGW_API_KEY }}
          PGW_PASSWORD_1001: ${{ secrets.PGW_PASSWORD_1001 }}

  apply:
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    environment: pgw-production
    steps:
      - uses: actions/checkout@v4
      - run: pgw config sync pgw.yaml --prune --yes --admin "$PGW_ADMIN"
        env:
          PGW_ADMIN: ${{ vars.PGW_ADMIN }}
          PGW_API_KEY: ${{ secrets.PGW_API_KEY }}
          PGW_PASSWORD_1001: ${{ secrets.PGW_PASSWORD_1001 }}
```

### How a sync decides when to ask

| Plan | In a terminal | Without a terminal, such as in CI |
|---|---|---|
| Creates and updates only | Applies without asking | Applies without asking |
| Deletes, without `--yes` | Asks `Apply these changes? [y/N]` | Refuses, and changes nothing |
| Deletes, with `--yes` | Applies without asking | Applies without asking |
| Any plan, with `--dry-run` | Prints the plan and changes nothing | Prints the plan and changes nothing |

Without a terminal and without `--yes`, pgw prints a plan that deletes and then stops:

```text
  - user pbx.example.com/1003
+0 ~0 -1
pgw: deleting needs confirmation; run in a terminal or pass --yes
```

pgw exits with status 0 when it applies the plan, prints `nothing to change`, or finishes a dry run. A wrong flag, a missing argument, a missing API key, or an `--admin` value that isn't an `http` or `https` URL exits with status 2. Any other error, a refused confirmation included, exits with status 1.

### Changes between the preview and the apply

Between the preview and the apply, someone else could change the tenant. Within one run, pgw catches this for a plan that deletes. It plans again inside the transaction, and if the result differs from the plan that it printed, it applies nothing and says `the configuration changed since the preview; run sync again`.

This check covers a single run. A dry run in one job and an apply in a later job are two runs, so the applied plan can differ from the preview that the reviewer saw. Keep the apply job's output, so that you can compare the plan that it printed with the one that the reviewer approved.

### Handle a timeout

`pgw config sync` waits up to 3 minutes for pgw. When the command gets no answer, it reports that the sync may have been applied, because pgw finishes a plan that it started to apply. Run the sync again. It changes only what still differs.
