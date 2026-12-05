---
name: pgw
description: Installs, configures, and troubleshoots pgw, the SIP push notification gateway between mobile or browser SIP apps and a PBX (Asterisk, FreeSWITCH, Kamailio). Use to set up or run pgw, write or fix its config.yaml, .env, or tenant.yaml, add an app or a PBX upstream, configure the PBX to work through pgw, or find why a call doesn't ring a phone whose app is closed.
argument-hint: "[what to set up or fix]"
disable-model-invocation: true
---

# pgw: set up and configure the SIP push gateway

The operator calls this skill by name, with the request as its arguments. When there's no request, ask what they want to set up or fix.

This skill covers **pgw 0.4.0**. Run `pgw version` first. A note marked "After 0.4.0" in the references describes a change that ships in the next release. When the operator runs a newer release, check the docs at https://docs.pgw.sipmicro.services for settings this skill doesn't list.

## How pgw fits

```
 phone app ──TLS 5061 / WSS──▶ pgw ──UDP/TCP 5060──▶ PBX
     ▲                          │
     └── APNs / FCM / Web Push ◀┘  (when the app is asleep)
```

Apps register to their PBX through pgw. The REGISTER carries the device's push token in `pn-*` Contact parameters. When the PBX sends an INVITE and the app has no live connection, pgw holds the call (`hold_seconds`, default 30), pushes the device, and forwards the INVITE when the app reconnects.

pgw keeps three kinds of configuration apart:

| Layer | Holds | Where | Applied by |
|---|---|---|---|
| Gateway settings | Listeners, hostname, data folder, certificate, limits, logging | `config.yaml` and `PGW_*` variables | `pgw serve` at startup |
| Secrets | Master key, bootstrap token, API key, push credentials, SIP passwords | `.env` (mode 600), or files and variables that systemd passes in | Read by each command; never written to `config.yaml` |
| Tenant records | Apps (push credentials), upstreams (PBXs), managed mode users | `tenant.yaml`, or `pgw app/upstream/user` commands, or the REST API | `pgw config sync` against the running server |

Tenant records live in the database, not in `config.yaml`. An app or a PBX added to `config.yaml` stops pgw at startup with an unknown-key error.

## Workflow

### 1. Settle the facts before writing any file

Ask for whatever the conversation hasn't settled. A wrong guess here leads to a config that starts but never rings.

- **Test or production?** A test runs on the operator's computer with `pgw init` and a self-signed certificate. Only a debug build of an app accepts that certificate. Production is a Linux server with systemd and a certificate that phones trust.
- **The hostname.** The DNS name or IP address at which phones reach pgw. Phones on the internet need a public name, and a store build of an app needs a certificate valid for it. If the PBX reaches pgw at a different address, such as through NAT, that one goes in `upstream_hostname` (and `upstream_port`).
- **The PBX.** Which one, its host, its transport (UDP or TCP), and whether it runs on the same machine. A PBX on the same machine already holds port 5060, so pgw needs another `upstream_listen` port, such as `0.0.0.0:5070`.
- **Passthrough or managed mode.** Passthrough is the default and the right start: the PBX keeps checking passwords. Choose managed mode only when the PBX grants short registrations, or for Kamailio subscribers. The mode can't change after the first sync, so settle it now. See "Concepts" in `references/tenant.md` and "When to use managed mode" in `references/managed-mode.md`. Bearer tokens and several SIP domains on one PBX have their own files.
- **The apps.** Platform (iOS, Android, web), bundle ID or Firebase project, and where the credential file is: the `.p8` APNs key with its team ID and key ID, or the FCM service account JSON. A web app needs `app_wss_listen` and a certificate browsers trust.

### 2. Install and start pgw

Downloads are at https://pgw.sipmicro.services/#download. The source repository isn't public, so don't point the operator to GitHub or to building from source.

- **Test on a laptop:** follow `references/quickstart.md`. `pgw init --hostname <host>` writes `.env`, `config.yaml`, and `tenant.yaml` in the current folder. Run every later command from that same folder, because pgw reads `.env` and `config.yaml` from the working directory.
- **Server:** follow `references/server-install.md`, then `references/systemd.md`, then `references/tls.md`. The master key goes in a file with mode 600 referenced by `PGW_MASTER_KEY_FILE`, not in the unit file.

Then create the tenant once: `pgw bootstrap` prints the API key, and saves it to `.env` as `PGW_API_KEY` when `.env` exists. Every tenant command reads `PGW_API_KEY`.

### 3. Write the gateway settings

Look up every key in `references/settings.md` before you write it. That file lists every key, its variable, default, and range. A key that isn't there doesn't exist, and pgw refuses to start on an unknown key or an out-of-range value, naming the key.

- Set only what differs from the defaults. The `config.yaml` that `pgw init` writes already lists every key, commented out with its default. Uncomment and edit rather than writing a new file.
- Precedence is: non-empty shell variable, then `.env`, then `config.yaml`, then the default. A value that "doesn't take" is usually overridden by a variable. pgw warns `your shell overrides <NAME> from .env`.
- Durations need a unit (`30s`, `10m`, `168h`), and zero is `0s`.

### 4. Add apps and upstreams

Prefer `tenant.yaml` with `pgw config sync`. It's repeatable, reviewable, and keeps secrets out of the file. `references/tenant.example.yaml` is the starter file that `pgw init` writes. It shows every app, upstream, and user field with its default, so copy blocks from it instead of recalling field names. "Keep a tenant in a file" in `references/tenant.md` explains how a sync works, and `references/app-ios.md`, `app-android.md`, and `app-web.md` cover each platform's credential.

- Credentials are references: `*_file` (a path next to `tenant.yaml`) or `*_env` (a `PGW_` variable set in `.env`). Never paste a key or password into `tenant.yaml`.
- Run `pgw config sync tenant.yaml --dry-run` first and show the operator the plan. Only add `--prune` when they mean to delete records the file leaves out, because a deleted upstream takes its users and devices with it.
- Fields that can't change after the first sync: an upstream's `mode`, `contact_strategy`, `realm`, `user_source`, and Kamailio `use_domain`, and a user's `domain`. Changing an upstream's `host` creates a new upstream.
- iOS: `apns_environment: sandbox` for a debug build, `production` for TestFlight and App Store builds. A mismatch makes every push fail.
- Android: set both `fcm_project_id` and `fcm_project_number`. Some apps, Linphone among them, name their Firebase project by number, and a record with only the ID answers them `555`.
- A PBX known by DNS name needs `invite_source_cidrs` listing the addresses it sends INVITEs from. pgw answers INVITEs from anywhere else with `403`. The list replaces the host's own address, so include that address too. A PBX in Docker sends from the Docker network, so list that network's CIDR, such as `172.17.0.0/16`. Find it with `docker network inspect`.

### 5. Configure the PBX

The PBX must accept registrations through pgw and send calls for those devices back through it. Follow its file: `references/pbx-asterisk.md`, `pbx-freeswitch.md`, or `pbx-kamailio.md`. Asterisk, for example, needs `support_path`, `rewrite_contact` off, and room in `max_contacts` and `maximum_expiration`. Edit the PBX's own config files only with the operator's agreement, and reload the PBX afterward.

### 6. Verify

1. `curl http://127.0.0.1:8080/readyz` returns `200 ready`.
2. The startup log names the configuration file it read and shows no warnings you haven't explained.
3. Register the app, then `pgw binding list` shows the device. `flow_alive` is true while the app is connected.
4. `pgw binding test-push --binding <key>` returns the push service's answer. This tests the credentials without a call.
5. Close the app and call the extension. The phone should ring.

When a step fails, troubleshoot it as the next section describes.

## Troubleshoot or repair an existing setup

**The phone doesn't ring.** Start with "Where to look first" in `references/troubleshooting.md`. Its three questions find the failing step: did the app register through pgw (`pgw binding list`), did the PBX send the call to pgw (a `call ended` line in the log), and did the push service accept the push (the push log). Then search that file for the status code or log line you see. `references/logs.md`, `sip-message-log.md`, and `push-log.md` explain each log, and `references/sip-responses.md` lists every response pgw sends and why.

**pgw doesn't start, or a config file is suspect.** Read the error first, because pgw names the key at fault. To repair a file someone wrote from memory:

1. Check every key against `references/settings.md`. Replace an invented key with the real one, or remove it when the default already does what it asked for.
2. Move apps, PBXs, and users out of `config.yaml` into `tenant.yaml`.
3. Move every secret out of `config.yaml` into `.env` or a mode 600 file, and tell the operator to rotate any secret that was committed or pasted into a chat.
4. Start pgw and confirm `/readyz` before you call the repair done.

## Rules that matter

- **Secrets stay out of chat, logs, and version control.** Don't print the contents of `.env`, key files, or the API key back to the operator. Refer to them by name. `.env` and every key file get mode 600. Back up the master key: without it, pgw can't decrypt any stored credential.
- **Push tokens are secret too.** Don't copy device tokens or `pn-*` parameter values into answers, files, or tickets. pgw masks them in its logs, so keep them masked when you quote a log.
- **Keep `admin_listen` on `127.0.0.1`.** The admin API is plain HTTP. For remote access, use an SSH tunnel or a TLS reverse proxy.
- **Don't set `PGW_APNS_HOST`, `PGW_FCM_ENDPOINT`, or `PGW_PUSH_CA_FILE` in production.** They send every push, with its token, to a mock service.
- **Don't change `managed_registration` across a restart** while a managed upstream uses the default. Use `pgw upstream update` instead.
- **The self-signed certificate works only for debug builds.** A store build needs `tls_cert_file` and `tls_key_file` with a certificate that phones trust, and `pgw cert reload` after each renewal.
- **When the docs and this skill disagree, run the command and believe pgw.** Its error messages name the key or flag at fault.

## References

Each file covers one topic and starts with a table of contents. Read only the files a step needs, such as `server-install.md`, `app-ios.md`, and `pbx-asterisk.md` for an iOS app on Asterisk. All paths are under `references/`.

| Files | Read them for |
|---|---|
| `quickstart.md` | The test setup on one computer, from download to a ringing phone |
| `server-install.md`, `systemd.md`, `tls.md` | Server install, the systemd unit, and a certificate that phones trust |
| `settings.md` | Every `config.yaml` key and `PGW_*` variable with default and range, and the `.env` rules and precedence |
| `cli.md` | Every `pgw` command and flag |
| `tenant.example.yaml` | Every tenant file field with its default, as commented blocks to copy |
| `tenant.md` | Concepts (tenant, app, upstream, binding, mode, contact strategy), how a sync works, `--prune`, and secret references |
| `sync-in-ci.md` | Running `pgw config sync` from a pipeline |
| `app-ios.md`, `app-android.md`, `app-web.md` | The APNs key, the Firebase service account, or VAPID and the WebSocket listener |
| `managed-mode.md`, `bearer-tokens.md`, `several-domains.md` | Managed mode and its users, Bearer token sign-in, and several SIP domains on one PBX |
| `pbx-asterisk.md`, `pbx-freeswitch.md`, `pbx-kamailio.md` | The PBX's own settings for pgw |
| `security.md`, `host-tuning.md`, `health-checks.md` | What pgw stores, the master key, `invite_source_cidrs`, bans and fail2ban; file and buffer limits; `/healthz` and `/readyz` |
| `upgrade.md`, `backup-move.md` | Upgrade and rollback; backup, restore, and moving to another host |
| `troubleshooting.md` | Symptom-to-fix entries for registration, calls, pushes, TLS, and startup. Search it for the status code or log line |
| `logs.md`, `sip-message-log.md`, `push-log.md`, `sip-responses.md` | The log lines, the two debug logs, and every SIP response pgw sends with its cause |

To find a fact fast, search all of them: `grep -rn "max_contacts" references/`. For anything they don't settle, check the docs site.
