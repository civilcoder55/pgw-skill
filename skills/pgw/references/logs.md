# pgw logs

Converted from the pgw docs at https://docs.pgw.sipmicro.services. The docs site has the latest version.

## Contents

- [Read pgw logs](#read-pgw-logs) (https://docs.pgw.sipmicro.services/logs)
  - [Filter by level](#filter-by-level)
  - [Fields that name a device](#fields-that-name-a-device)
  - [Registration lines](#registration-lines)
  - [Call lines](#call-lines)
  - [Push lines](#push-lines)
  - [Messages to watch for](#messages-to-watch-for)
  - [Send logs to a log collector](#send-logs-to-a-log-collector)
- [Log SIP messages](#log-sip-messages) (https://docs.pgw.sipmicro.services/sip-message-log)
  - [Turn on the SIP message log](#turn-on-the-sip-message-log)
  - [How a message looks](#how-a-message-looks)
  - [What pgw masks](#what-pgw-masks)
  - [Send the SIP message log to a log collector](#send-the-sip-message-log-to-a-log-collector)
- [Read the push log](#read-the-push-log) (https://docs.pgw.sipmicro.services/push-log)
  - [List the newest push events](#list-the-newest-push-events)
  - [Set how long pgw keeps push events](#set-how-long-pgw-keeps-push-events)

## Read pgw logs

*Read and filter pgw's logs, follow one device or call, and send the logs to a log collector.*

pgw writes one line for each event. Every line about a device or a call carries the same identifying fields, so one search returns every line about that device or call.

pgw writes to standard output, which `journalctl` shows under systemd:

```bash
journalctl -u pgw
```

Set `log_level` to `debug`, `info`, `warn`, or `error`. The default is `info`.

By default, each line is a list of `key=value` fields. pgw quotes a value that holds a space, a quote, or a line break, so an event never takes two lines.

```text
time=2026-11-16T02:58:10.772+03:00 level=INFO msg=registered call_id=d0fe8e65-f5e8-4969-b7b7-b5225c1e38cd source=127.0.0.1:59992 aor=sip:1003@localhost upstream=managed-pbx binding=7sim12gDyqfOttYB12GutA platform="" device="Linphone/5.2.5 (iPhone)" changes=new granted=3600 mode=managed
```

pgw never logs push tokens, `pn-*` parameters, or credentials.

### Filter by level

`journalctl` shows errors in red and warnings in yellow. To list only warnings and errors, filter by priority.

```bash
journalctl -u pgw -p warning
```

Under systemd, pgw starts each line with a syslog priority, which `journalctl` uses to color and filter. This needs the systemd default, `SyslogLevelPrefix=yes`, in the pgw service. With `SyslogLevelPrefix=no`, each line in the journal starts with `<3>`, `<4>`, `<6>`, or `<7>` instead.

In a terminal on Linux or macOS, pgw colors errors red, warnings yellow, and debug lines dim. To change how lines show their level, set `log_color`, which [Settings](https://docs.pgw.sipmicro.services/reference/settings) describes.

### Fields that name a device

Lines about a device or a call carry the following fields. A line leaves out a field that pgw doesn't know, such as `device` when the app sends no User-Agent.

| Field | Meaning |
|---|---|
| `call_id` | The Call-ID of the SIP request. The PBX's call record shows the same Call-ID. |
| `source` | The address and port that the SIP request came from. |
| `binding` | pgw's key for one registered device. `pgw binding list` shows it as `key`. |
| `aor` | The SIP account that the device registers, such as `sip:1001@pbx.example.com`. |
| `platform` | `ios`, `android`, or `web`. Empty for a device that registers without push parameters. |
| `device` | The User-Agent of the device's last REGISTER, which names the app and often the phone model. |
| `upstream` | The name of the upstream that the device registers through. |
| `upstream_id` | The upstream's ID, for the `pgw upstream` commands. |
| `app` | The app's name, or its bundle ID when the app has no name. To set the name, run `pgw app set-name`. |

To follow one device, search for its AOR.

```bash
journalctl -u pgw | grep 'aor=sip:1001@pbx.example.com'
```

### Registration lines

| Message | Level | When |
|---|---|---|
| `registered` | `INFO` | A device registers for the first time, or its REGISTER changes the registration. `changes` says what changed, and `granted` is the registration time in seconds that pgw gave the app. In managed mode, the line also has `mode=managed`. |
| `registered` | `DEBUG` | A device refreshes its registration and nothing changes. A device that keeps its connection does this every few minutes, so these lines appear only with `log_level: debug`. They have `changes=""`. |
| `unregistered` | `INFO` | The app removes its registration with `Expires: 0`, or removes all of the account's registrations with `Contact: *`, which writes one line for each device. |
| `binding expired` | `INFO` | In passthrough mode, the app didn't register again before its registration expired, for example because a refresh push didn't reach it. |

`changes` holds one or more of the following values, separated by commas, such as `changes=contact,remote_addr`.

| Value | What changed |
|---|---|
| `new` | pgw had no registration for this device. |
| `contact` | The Contact URI of the REGISTER. |
| `remote_addr` | The device's IP address or port. The device registered over a new connection, for example after a push woke it or after it moved from Wi-Fi to mobile data. |
| `transport` | The connection type, TLS or WSS. |
| `user_agent` | The User-Agent, for example because the app was updated. |
| `push` | The push token or another push parameter. pgw logs only that it changed, never the value. |

### Call lines

pgw writes one `call ended` line for each device that a call rings, when that device's part of the call ends. A call to a user with three devices writes three lines with the same `call_id`.

```text
time=2026-11-16T02:58:16.301+03:00 level=INFO msg="call ended" call_id=5ac8dc803eb34ba4a5f5bf0563bc5cf9@127.0.0.1 source=127.0.0.1:23998 binding=7sim12gDyqfOttYB12GutA aor=sip:1003@localhost platform="" device="Linphone/5.2.5 (iPhone)" upstream=managed-pbx outcome=delivered status=486 ring_ms=3016 pushed=false
```

The line also has the following fields.

| Field | Meaning |
|---|---|
| `outcome` | How the call ended for this device, with the `result` values of `pgw_invite_outcomes_total`. `delivered` means the app sent a final response, which can be a decline. |
| `status` | The final response for this device. It is the app's, such as `200` for an answer or `486` or `603` for a decline, or pgw's own, such as `480` when the app didn't wake in time or `487` when the call was cancelled. |
| `ring_ms` | Milliseconds from the INVITE's arrival to the end of the device's part of the call. |
| `pushed` | `true` when pgw sent the device a call push for this call. |
| `wake_ms` | Milliseconds from the call push to the app's first response. Present only when pgw pushed and the app responded. |

An INVITE that pgw refuses with `403` or `404` before it rings a device writes no `call ended` line. pgw logs `invite refused` with the reason instead, at most once a minute for each source address.

```text
time=2026-11-16T02:55:35.876+03:00 level=WARN msg="invite refused" call_id=b1070e36362b49e899b0b79818ee27f5@127.0.0.1 source=127.0.0.1:23998 reason="no binding for the request"
```

### Push lines

pgw writes one `push` line for each push that it sends or skips. The line has the fields that name the device, plus `call_id`, `type`, `status`, `push_type`, and `err`. `type` is `call`, `missed`, `refresh`, or `test`, and `status` is the push service's HTTP status. A failed push writes a `WARN` line. A skipped push, a push that pgw held back, and a call push whose call ended while the push waited in the queue each write an `INFO` line.

### Messages to watch for

| Message | Level | Meaning |
|---|---|---|
| `upstream unreachable` | `WARN` | The PBX missed 3 OPTIONS in a row. pgw logs `upstream reachable` when it answers again. |
| `upstream refused the stored credentials` | `WARN` | The PBX refused a managed registration with the stored password. Logged at most once every 10 minutes for each account. |
| `upstream did not keep pgw's Path` | `WARN` | The PBX's answer to a registration dropped pgw's Path. Logged at most once every 10 minutes for each upstream. |
| `kamailio domains not loaded; pgw keeps the last ones` | `WARN` | A read of Kamailio's domain table failed. Logged at most once every 10 minutes for each upstream. |
| `missed-call push skipped` | `INFO` | pgw sent no missed-call push. The `reason` is `answered elsewhere` when another device took the call. Otherwise it names the call push limit. |
| `call ended before the app responded` | `INFO` | An app that pgw sent the INVITE to never responded, and the caller hung up or 32 seconds passed. |
| `cancel failed` | `WARN` | pgw couldn't cancel a call toward the app or the PBX. `by` is `caller` when the caller hung up, or `pgw` when pgw ended the call. |
| `refresh lead cut to half the granted lifetime` | `WARN` | The PBX granted a registration too short for the usual refresh push timing, so pgw pushes halfway through it. |
| `register source banned` | `WARN` | pgw banned a source address for too many refused credentials. |
| `register ban table full` | `WARN` | pgw tracks 65,536 source addresses and can't count more toward a ban. |
| `register credentials refused` | `DEBUG` | pgw counted refused credentials toward a ban. The line has the `reason` of `pgw_register_auth_failures_total`. |
| `register challenged` | `DEBUG` | pgw answered a REGISTER with `401` that counted nothing, such as a REGISTER without credentials. |
| `bearer token refused` | `DEBUG` | A Bearer token failed its checks. The line names the check, never the token. |
| `handler panic`, `router goroutine panic`, `push worker panic`, `refresh push panic`, `refresh scan panic`, `lease panic`, `stray response panic` | `ERROR` | pgw recovered from an internal error. Each one adds 1 to `pgw_panics_total`. |

The following line reports an unreachable PBX.

```text
time=2026-11-16T02:53:25.923+03:00 level=WARN msg="upstream unreachable" upstream=office-pbx upstream_id=15w6y1ZKQtnFlUhCefAqJA host=127.0.0.1 port=23999 missed=3 err="upstream: options: context deadline exceeded"
```

### Send logs to a log collector

**Step 1. Turn on JSON logs**

Set `log_format: json` in the configuration file, or set `PGW_LOG_FORMAT=json`.

**Step 2. Restart pgw**

```bash
sudo systemctl restart pgw
```

Each line is now one JSON object with the same fields.

```json
{"time":"2026-11-16T02:58:37.429074+03:00","level":"INFO","msg":"registered","call_id":"09aab7dc-a404-4949-9078-392f26fbaa4e","source":"127.0.0.1:60060","aor":"sip:1004@localhost","upstream":"managed-pbx","binding":"WUkZKZ8jRQBrlKJJgcgSKA","platform":"","device":"Linphone/5.2.5 (iPhone)","changes":"new","granted":3600,"mode":"managed"}
```

If you also turn on the SIP message log, set `sip_log_format: json`, so the collector gets SIP messages as JSON lines.

## Log SIP messages

*Turn on the SIP message log to see every SIP message that pgw sends and receives, with its secrets masked.*

pgw's normal log says what happened to a call. The SIP message log shows the messages themselves, which you need when the question is what exactly the app or the PBX sent. Use it to debug one call or one registration.

> **Warning:** While the SIP message log is on, pgw's log holds phone numbers and media addresses, and grows with each message. Turn it off when you finish.

### Turn on the SIP message log

**Step 1. Turn on the log and debug logging**

Set `sip_log: true` and `log_level: debug` in the configuration file, or set `PGW_SIP_LOG=true` and `PGW_LOG_LEVEL=debug`. At any other log level, pgw logs no SIP messages and warns at startup.

**Step 2. Restart pgw**

```bash
sudo systemctl restart pgw
```

**Step 3. Read the messages of one call**

Replace `CALL_ID` with the call's Call-ID.

```bash
journalctl -u pgw -o cat | awk -v id=CALL_ID '/^--- sip /{p = ($NF == "call-id=" id)} /^([{]|time=)/{p = 0} p'
```

The command prints the messages with that Call-ID and skips the other log lines.

To turn the log off, set `sip_log: false` and restart pgw.

### How a message looks

pgw writes each message as a header line, then the message as it went over the network, with its secrets masked. The following REGISTER carries an app's credentials.

```text
--- sip in tls 127.0.0.1:60083 2026-11-15T23:58:59.278176Z call-id=062490ab-b3ba-464b-b6c7-d9292a785f01
REGISTER sip:localhost SIP/2.0
Via: SIP/2.0/TLS 127.0.0.1:60083;branch=z9hG4bK9837d2c107;rport
Max-Forwards: 70
From: <sip:1005@localhost>;tag=abc2
To: <sip:1005@localhost>
Call-ID: 062490ab-b3ba-464b-b6c7-d9292a785f01
CSeq: 2 REGISTER
Contact: <sip:1005@127.0.0.1:60083;transport=tls>
Expires: 600
User-Agent: Linphone/5.2.5 (iPhone)
Authorization: [redacted]
Content-Length: 0
```

The header line has the following fields, in order.

| Field | Description |
|---|---|
| `in` or `out` | `in` for a message that pgw received, `out` for one that it sent. A retransmission appears each time pgw sends it. |
| Transport | `udp`, `tcp`, `tls`, or `wss`. |
| Remote address | The address of the peer. |
| Time | The time in UTC, in RFC 3339 format. |
| `call-id=` | The message's Call-ID. |

Messages that pgw can't parse don't appear in the SIP message log.

If writing the log falls behind, pgw leaves messages out instead of slowing SIP, and counts them in `pgw_sip_log_dropped_total`.

### What pgw masks

pgw replaces the following values with `[redacted]`:

- `pn-*` parameters
- The values of the `Authorization`, `Proxy-Authorization`, `Authentication-Info`, `Proxy-Authentication-Info`, `Cookie`, and `Set-Cookie` headers, and of any other header whose name marks it as a secret
- Passwords in SIP URIs
- The values of the SDP lines `a=crypto`, `a=ice-pwd`, and `k=`

pgw replaces every message body other than SDP with `[body redacted]`.

### Send the SIP message log to a log collector

A log collector that reads one JSON object per line can't read the text blocks. Set `log_format: json` and `sip_log_format: json`, or `PGW_LOG_FORMAT=json` and `PGW_SIP_LOG_FORMAT=json`, and restart pgw.

pgw then writes each message as one log line with the message `sip message`. The message text is in the `sip` field, and the header line's fields are in `dir`, `transport`, `remote`, and `call_id`. The masking is the same.

To read the messages of one call, replace `CALL_ID` with its Call-ID.

```bash
journalctl -u pgw -o cat | jq -rR 'fromjson? | select(.msg == "sip message" and .call_id == "CALL_ID") | .sip'
```

## Read the push log

*List the push events that pgw recorded, and set how long pgw keeps them.*

Use the push log to check whether a device got its call push and what the push service answered. pgw stores each push that it sends, skips, or holds back as a push event in its database.

### List the newest push events

Call the API with your tenant's API key.

```bash
curl -s -H "Authorization: Bearer $PGW_API_KEY" "http://127.0.0.1:8080/api/v1/push-events?limit=20"
```

pgw returns the tenant's newest events first, as `{"items": [...]}`. `limit` is from 1 to 1000, and 100 by default. The endpoint has no cursor, so it returns at most the newest `limit` events.

Each event has the following fields.

| Field | Description |
|---|---|
| `id` | The event's ID. |
| `binding_key` | The key of the binding that pgw pushed to. |
| `type` | `call`, `missed`, `refresh`, or `test`. |
| `provider` | `apns`, `fcm`, or `webpush`. |
| `push_type` | The kind of push that pgw sent, such as `voip` or `alert` for APNs, `data` for FCM, or `webpush` for a browser. |
| `status_code` | The push service's HTTP status, or `0` when pgw got no answer. |
| `latency_ms` | Milliseconds from the start of the attempt to its end. |
| `error` | Why the push failed or wasn't sent. Absent when the attempt had no error. |
| `call_id` | The Call-ID of the call that the push is for. Absent for a push without a call. |
| `created_at` | When the attempt ended. |

pgw stores an event within about a second of the push. A push that pgw didn't send because the device reached `call_push_rate_per_binding` has no event. A missed-call or test push counts in `pgw_pushes_total` with the result `limited`, and a call counts in `pgw_invites_refused_total` with the reason `call_push_limit`.

When a call ends while its call push still waits in pgw's queue, pgw drops the push and sends no missed-call push. The log line for the push shows `err="push: call ended"`.

After 0.4.0, pgw also drops a queued push when the request that sent it stopped waiting, for example a test push whose admin API client disconnected, or a refresh push that waited longer than its timeout. The push keeps an event and counts in `pgw_pushes_total` with the result `skipped`. Its log line shows `err="push: caller gave up: ..."`, followed by the reason, such as `context canceled`.

### Set how long pgw keeps push events

pgw keeps push events for `push_event_retention_days` days, 7 by default, and deletes older events every 5 minutes. Set `0` to keep events forever. The largest value is `36500`.

**Step 1. Set the retention**

Set the number of days in the configuration file, or set `PGW_PUSH_EVENT_RETENTION_DAYS`.

```yaml
push_event_retention_days: 30
```

**Step 2. Restart pgw**

```bash
sudo systemctl restart pgw
```
