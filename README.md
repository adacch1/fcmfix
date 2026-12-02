# FCMfix for Android 10–15

This English translation is based on [kooritea/fcmfix](https://github.com/kooritea/fcmfix). FCMfix lets Firebase Cloud Messaging (FCM) or Google Cloud Messaging (GCM) wake selected apps so they can post notifications.

## Features

- Keep notifications in the notification shade when an app stops.
- Relax background startup restrictions for FCM messages on MIUI. Upstream also lists HyperOS, OxygenOS 15 and ColorOS 15 as possible matches.
- Lift MIUI and HyperOS restrictions on notifications from background apps.
- Show a reminder if a target app fails to wake as expected.

## LSPosed scope

On MIUI or HyperOS, selecting **Power and performance** is optional if push notifications already work.

## How FCM delivery works

Google Play services maintains a connection to Google's servers. An app's server sends a message through Firebase. Google delivers it to Play services on the phone, which broadcasts it to the target app. The app decides whether to show a notification and what it should say.

When Android blocks that broadcast because the target app is stopped, it may log `Failed to broadcast to stopped app`. FCMfix lets selected apps receive the broadcast in that state.

## Known issues

On systems other than MIUI, HyperOS, OxygenOS 15 or ColorOS 15, the target app may need permission to start automatically and an exemption from battery optimization.
