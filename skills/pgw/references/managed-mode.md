# Managed mode

From the pgw docs at https://docs.pgw.sipmicro.services.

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
pgw app update --id <app-id> --managed-refresh-push off
```

Without the push, a sleeping device never contacts pgw, so pgw removes it after 7 days of silence (`credential_silence_purge`) even when it is alive. Raise that setting if you turn the push off.
