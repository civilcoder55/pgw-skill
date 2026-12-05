# App setup: iOS, Android, and web

Converted from the pgw docs at https://docs.pgw.sipmicro.services. The docs site has the latest version.

## Contents

- [Configure an iOS app](#configure-an-ios-app) (https://docs.pgw.sipmicro.services/apps/ios)
  - [Before you begin](#before-you-begin)
  - [Create an APNs key](#create-an-apns-key)
  - [Register the iOS app in pgw](#register-the-ios-app-in-pgw)
  - [Check that it works](#check-that-it-works)
  - [Which push pgw sends for each event](#which-push-pgw-sends-for-each-event)
- [Configure an Android app](#configure-an-android-app) (https://docs.pgw.sipmicro.services/apps/android)
  - [Before you begin](#before-you-begin)
  - [Create the Firebase project and its key](#create-the-firebase-project-and-its-key)
  - [Register the Android app in pgw](#register-the-android-app-in-pgw)
  - [Check that it works](#check-that-it-works)
  - [If it doesn't work](#if-it-doesnt-work)
  - [Which push pgw sends for each event](#which-push-pgw-sends-for-each-event)
- [Configure a web app](#configure-a-web-app) (https://docs.pgw.sipmicro.services/apps/web)
  - [How a browser app differs from a mobile app](#how-a-browser-app-differs-from-a-mobile-app)
  - [Before you begin](#before-you-begin)
  - [Open the WebSocket listener](#open-the-websocket-listener)
  - [Create the web app and subscribe](#create-the-web-app-and-subscribe)
  - [How long a browser stays registered](#how-long-a-browser-stays-registered)

## Configure an iOS app

*Create an APNs key for your iOS app and register the app in pgw.*

When you finish this page, pgw can wake your iOS app for a call. iOS wakes a closed app for a call only through a VoIP push. Apple delivers a VoIP push at once, and the app must answer it by showing the system's call screen. pgw sends it through Apple's push service, APNs, signed with a key from your Apple developer account.

### Before you begin

- An Apple developer account with access to **Certificates, Identifiers & Profiles**.
- The app's bundle ID, such as `com.example.phone`.

### Create an APNs key

One key works for all the apps of your team, and it doesn't expire.

**Step 1. Open your developer account**

Sign in to your Apple developer account, and open **Certificates, Identifiers & Profiles**.

**Step 2. Create a key**

Under **Keys**, create a key with **Apple Push Notifications service (APNs)** turned on.

**Step 3. Download the key and note its ID**

Download the `.p8` file, and note the key ID. You can download the file only once.

**Step 4. Note your team ID**

Note your team ID, shown under **Membership details**.

> **Warning:** The `.p8` file is a credential. Don't commit it or share it.

### Register the iOS app in pgw

Apple runs two separate push services, and a build receives pushes from only one of them. Set `--apns-environment` to `sandbox` for a build that you run from Xcode, and to `production` for TestFlight and App Store builds:

```bash
pgw app create --platform ios --bundle-id com.example.phone --apns-team-id ABCDE12345 --apns-key-id ABC123DEFG --apns-key-file AuthKey_ABC123DEFG.p8 --apns-environment sandbox
```

| Flag | Value |
|---|---|
| `--bundle-id` | The app's bundle ID, without a `.voip` suffix. |
| `--apns-team-id` | Your Apple team ID. |
| `--apns-key-id` | The APNs key ID. |
| `--apns-key-file` | The `.p8` file. pgw accepts only a PKCS #8 P-256 private key in PEM. |
| `--apns-environment` | `production`, the default, or `sandbox`. pgw also uses the sandbox for a device that registers with `pn-provider=apns.dev`. |
| `--name` | Optional. A name that log lines show instead of the bundle ID. |

### Check that it works

Register the app through pgw, close it, and call the account. The phone shows the system's incoming-call screen. If it doesn't, the most common cause is the environment: a debug build with `production`, or a store build with `sandbox`. The [push log](https://docs.pgw.sipmicro.services/push-log) shows Apple's answer to each push.

### Which push pgw sends for each event

An iOS app can give pgw two tokens: a VoIP token, for pushes that ring, and a remote token, for ordinary notifications. The table shows which token pgw uses for each event. To send both from your app, see [Name the iOS token kinds](https://docs.pgw.sipmicro.services/apps/integrate#name-the-ios-token-kinds).

| Event | Push type | Token | Topic |
|---|---|---|---|
| Incoming call | `voip`, priority 10 | VoIP token | The bundle ID with `.voip` |
| Incoming call, when the app sent no VoIP token | `alert`, priority 10, titled "Incoming call" | Remote token | The bundle ID |
| Missed call | `alert`, priority 10, titled "Missed call" | Remote token | The bundle ID |
| Registration refresh, and `pgw binding test-push` | `background`, priority 5, with `content-available` | Remote token | The bundle ID |

An app that sent no remote token gets only call pushes. A test push never goes to the VoIP token, because iOS requires the app to report a call to CallKit for every VoIP push.

## Configure an Android app

*Create a Firebase service account for your Android app and register the app in pgw with its Firebase project ID and number.*

When you finish this page, pgw can wake your Android app for a call. Android wakes a closed app through Firebase Cloud Messaging (FCM), Google's push service. FCM is free. It delivers a message to an app only when the message comes from the Firebase project that the app was built for. So you create a Firebase project, build its configuration into the app, and give pgw a key to the same project.

### Before you begin

- A Google account for the [Firebase console](https://console.firebase.google.com).
- The app's package name, such as `com.example.phone`.

### Create the Firebase project and its key

**Step 1. Create the Firebase project and add the app**

In the [Firebase console](https://console.firebase.google.com), create a project, and add an Android app with your package name.

**Step 2. Download the app configuration**

Download `google-services.json` for the app build.

**Step 3. Note the project ID and number**

In **Project settings**, on the **General** tab, note the project ID and the project number.

**Step 4. Create a service account key**

On the **Service accounts** tab, choose **Generate new private key**, and save the JSON file.

> **Warning:** The service account key is a credential. Don't commit it or share it.

### Register the Android app in pgw

Give pgw the project's ID, its number, and the key:

```bash
pgw app create --platform android --bundle-id com.example.phone --fcm-project-id example-phone --fcm-project-number 123456789012 --fcm-service-account-file service-account.json
```

| Flag | Value |
|---|---|
| `--bundle-id` | The app's package name. |
| `--fcm-project-id` | The Firebase project ID, such as `example-phone`. Required. |
| `--fcm-project-number` | The Firebase project number, digits only. Optional. |
| `--fcm-service-account-file` | The service account key file. Required. |
| `--name` | Optional. A name that log lines show instead of the package name. |

Set the project number too, even though pgw doesn't require it. When an Android app registers, it names its Firebase project, and pgw uses that name to find the app record. Some apps send the ID and others send the number, so with both set, either one matches.

Each Android app needs its own Firebase project. pgw refuses a second Android app with the same project.

### Check that it works

Register the app through pgw, swipe it away, and call the account. The phone rings.

### If it doesn't work

| Symptom | Cause |
|---|---|
| The app's REGISTER gets `555 Push Notification Service Not Supported` | The app sent a Firebase project that no app record has. Usually the app sends the project number, and the record has only the ID. |
| The app registers, and no push arrives | The service account key belongs to another Firebase project than the one in the app's `google-services.json`. The [push log](https://docs.pgw.sipmicro.services/push-log) shows Google's answer. |
| Pushes arrive late or not at all after a few days | The app doesn't show a notification for each call push, so Android lowered its priority. |

### Which push pgw sends for each event

pgw sends every push as an FCM data message, which means that the app receives the data and decides what to show. pgw sends call and missed-call pushes with high priority, so that Android wakes the app at once. It sends refresh and test pushes with normal priority.

The app must show a notification for every high-priority message, because Android lowers the priority of an app that doesn't. For the fields of each push, see [Push payload](https://docs.pgw.sipmicro.services/reference/push-payload).

## Configure a web app

*Accept browser apps over secure WebSocket and wake them for calls with Web Push and a VAPID key.*

When you finish this page, a softphone that runs in a browser tab receives calls after the user has closed the tab. This works for apps built on SIP.js, JsSIP, or any other SIP over WebSocket library.

### How a browser app differs from a mobile app

A browser softphone connects to pgw over a secure WebSocket instead of TLS, and pgw wakes it with Web Push, the push service that every major browser includes. Plan for these differences:

- **You need no developer account.** Web Push has no developer console. pgw generates a key pair for your app, called a VAPID key, and signs each push with it.
- **A push can't ring by itself.** A mobile push starts the app, and the phone rings. A Web Push only lets the app's service worker show a notification. The call connects when the user clicks the notification and the page opens. That must happen while pgw still holds the call, which is 30 seconds by default (`hold_seconds`).

### Before you begin

- A certificate from a public certificate authority in `tls_cert_file` and `tls_key_file`. Browsers refuse a self-signed certificate. See [Install a TLS certificate](https://docs.pgw.sipmicro.services/deploy/tls).
- A browser softphone that you can change, because it must subscribe to Web Push and send the subscription to pgw.

### Open the WebSocket listener

The WebSocket listener is off by default. Set `app_wss_listen`, and restart pgw:

```yaml
app_wss_listen: 0.0.0.0:8443
```

The app connects to this URL, with your `hostname` and port. pgw accepts any path:

```text
wss://pgw.example.com:8443/
```

On this connection, the app must do the following:

- Ask for the `sip` subprotocol (`Sec-WebSocket-Protocol: sip`). pgw answers every upgrade with `sip`, and a browser closes a WebSocket when the server picks a subprotocol that the browser didn't ask for.
- Send the whole upgrade request within `app_handshake_timeout`, which is 10 seconds by default, and keep it to 8 KB or less. Otherwise pgw closes the connection.
- Keep one WebSocket open and send every request on it. Calls reach the app only on that connection, and a request on another connection gets `403 Forbidden`.

A browser app that holds no SIP password can register with a token from your own sign-in service. See [Authenticate apps with a Bearer token](https://docs.pgw.sipmicro.services/upstreams/bearer-tokens).

### Create the web app and subscribe

**Step 1. Create the web app**

A tenant can have one web app. Set `--vapid-subject` to a `mailto:` or `https:` URI that push services can use to contact you. `--bundle-id` is a label of your choice.

```bash
pgw app create --platform web --bundle-id web --vapid-subject mailto:ops@example.com
```

pgw generates a VAPID key pair, and the output shows the public key in `vapid_public_key`.

```json
{
  "id": "RXGcUqCvO5iy76gQWYV03A",
  "platform": "web",
  "bundle_id": "web",
  "vapid_public_key": "<public key>",
  "vapid_subject": "mailto:ops@example.com",
  "delivery_mode": "",
  "managed_refresh_push": "",
  "created_at": "2026-11-15T23:54:47Z"
}
```

You don't copy the key into the app, because pgw sends it in each REGISTER's 200 OK.

**Step 2. Back up the private key**

If you ever create the app again with a new key, every subscription ends. Export the key, so that you can create the app again with the same one.

```bash
pgw app export-vapid-key --id <app-id> --out vapid-key.pem
```

pgw writes the file readable only by you, and refuses to overwrite an existing file. To restore the app on another pgw, pass the file to `pgw app create --vapid-key-file`, or name it in `vapid_private_key_pem_file` in a [tenant file](https://docs.pgw.sipmicro.services/config-as-code/tenant-file).

**Step 3. Check the allowed push services**

pgw pushes only to the hosts in `webpush_hosts`. The default lists the push services of Chrome, Firefox, Safari, and Edge: `fcm.googleapis.com`, `updates.push.services.mozilla.com`, `web.push.apple.com`, and `*.notify.windows.com`. Add the host of any other browser that you support. A REGISTER with a subscription on a host that isn't listed gets `400 Bad Push Parameters` with the Warning `399 pgw "push subscription host not allowed"`.

**Step 4. Subscribe and register in the app**

In the app, connect over WebSocket, and then do the following:

1. Send a REGISTER with `pn-provider=webpush` and no `pn-prid` in its Contact. The 200 OK carries the key in its Feature-Caps header, as `+sip.vapid="<key>"`. This request registers nothing at the PBX.
2. Subscribe with that key: `registration.pushManager.subscribe({userVisibleOnly: true, applicationServerKey: key})`.
3. Register with `pn-provider=webpush` and `pn-prid` set to the subscription's `endpoint`, percent-encoded. Leave out `pn-param`. Send the same `+sip.instance` each time, so that pgw recognizes the browser. The browser now gets calls.
4. In the service worker, show a notification for every push. Browsers stop sending pushes to a service worker that doesn't. When the user opens the notification, open the app, which registers again.

To change `--vapid-subject` later, send `PATCH /api/v1/apps/{id}` with a new `vapid_subject`. An app's VAPID key can't change.

### How long a browser stays registered

An open page registers again before its expiry. A closed page can't, and pgw can't wake it silently to renew its registration, as it wakes a mobile app. What happens at the expiry depends on the mode:

- In passthrough mode, the registration ends at its expiry.
- In managed mode, pgw keeps the registration while the push subscription works. It ends when the push service reports the subscription gone, or when the page hasn't registered for the time in `credential_silence_purge`.

For a browser softphone that should ring after the tab is closed, use managed mode.
