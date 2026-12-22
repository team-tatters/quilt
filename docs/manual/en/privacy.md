---
title: Privacy policy
description: What the Quilt apps keep, where, and whom they send it to. The developer receives none of your information.
---

# Privacy policy

Quilt is made by Tatters Lab INC. ("the developer"). There are Mac and Linux apps and iPhone, iPad and Android apps. This policy says what information those apps handle.

**In short.** The Quilt app talks only to the Quilt hub you run yourself. Nothing is sent to the developer's servers. The developer asks you for no account and collects no usage statistics, advertising data or crash reports.

## Where the app connects

| Where | What | When |
|---|---|---|
| The Quilt hub you connected | See "What goes to the hub" below | All the while you use the app |
| Apple Push Notification service (iPhone, iPad) | Gets the device's push address | When you allow notifications |
| Google Firebase Cloud Messaging (Android) | Gets the device's push address | When you allow notifications |
| Web pages such as quilt.tatters.io and tailscale.com | Nothing: a link you tap opens in the device's browser | When you tap a link |

You run the hub yourself, on your own Mac or Linux computer. Between the hub and your phone is an encrypted connection (TLS) that checks the hub by its pinned certificate. No server of the developer's is in between.

The Mac app reads release information on GitHub (github.com/team-tatters/quilt) to see whether a new version is out. The phone app does not.

## What stays on your phone

- **The hub connection:** the hub's name, address and certificate fingerprint, kept inside the app.
- **The device token:** the key the hub gave this device when you paired it, encrypted in the Keychain on iPhone and iPad and with the Android Keystore on Android.
- **Display settings:** language, appearance, text size, read marks and the like.
- **Pasted images:** files kept for a moment to send to the hub, deleted after a day.

Deleting the app deletes these too.

## What goes to the hub

The hub is on your computer. This stays on that computer only.

- The device token, the app's version and the platform (iOS or Android)
- When the device last connected, and from which IP address
- The push address and the notification settings: what you chose to be told of (approvals, questions, turns and so on)
- What you do in the app: terminal input, approvals and notes, photos and files you attach

Whoever runs the hub sees this device in the hub's device list, can name it and can disconnect it.

## Push notifications

When you allow notifications, the phone gets a push address from Apple (iPhone, iPad) or Google (Android) and hands it to the hub. The hub then sends notifications straight to Apple's or Google's push service. A notification says only what happened and who did it, never a tool's arguments or output or what is in a terminal. While a phone is off, the push service keeps a notification for a day and then drops it.

The Android app uses only push (Cloud Messaging) from Google Firebase; Firebase's analytics and crash reporting are not included. What Apple and Google handle while they make the push address and deliver notifications is under their own policies.

- Apple: https://www.apple.com/legal/privacy/
- Google: https://policies.google.com/privacy

The app from the store gets pushes only from the hubs the developer runs. Connected to someone else's hub, it gets no pushes and tells you of things only while it is open.

## Permissions

| Permission | Why |
|---|---|
| Notifications | To show the notifications the hub sends. The app works if you refuse |
| Internet | To talk to the hub |

The app asks for no camera, microphone, location or contacts. The QR code you pair with is read by the device's camera app, which opens Quilt by its link.

## What the developer does not do

- Ask you to make an account or sign in.
- Collect usage statistics, advertising identifiers or crash reports.
- Sell information or use it for advertising.
- Take payments.

## Children

Quilt is a developer tool. It is not made for children under 13.

## Changes

When this policy changes, this page and the app's change notes say so.

## Contact

For questions about your privacy, write to contact@tatters.io.

Effective: December 21, 2026
