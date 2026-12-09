---
layout: default
title: NFC Wallet — Privacy Policy
---

# NFC Wallet — Privacy Policy

_Effective date: 9 December 2026 · Applies to: NFC Wallet for Android (package `com.nfcwallet.app`), version 1.0.0 and later_

NFC Wallet is a local-first NFC toolkit. This policy explains what the app does with information. The short version: **the app does not collect, transmit or share any data. Everything it stores stays on your phone.**

## 1. Who we are

NFC Wallet is published by **Anand Vaidya**. Questions about this policy: **anand.svaidya24@gmail.com**.

## 2. Data we collect

**None.** The developer receives no data from the app:

- The app does not request the Android `INTERNET` permission, so it cannot connect to any server.
- There are no accounts, no sign-in, no analytics, no advertising, no crash reporting and no third-party SDKs that collect data.

## 3. Information stored on your device

To work, the app stores the following **only on your phone**, inside its private app storage:

| What | Why | Protection |
|---|---|---|
| Saved scans and cards (tag type, technologies, masked identifier, NDEF content, your notes) | Card library, emulation of compatible cards | Payloads encrypted with an Android Keystore key (AES-256-GCM) that cannot leave the device |
| Automations, saved APDU commands, workflows | Reusing what you create | Encrypted the same way |
| Scan, operation, activation and workflow-run history | History screens | Stored locally; holds times, technologies and outcomes only, never tag identifiers or content |
| Preferences (theme, motion, haptics, app lock, activation time) | Remembering your settings | Stored locally |

Sensitive values are masked on screen by default. With app lock enabled, the app requires your fingerprint, face or device credential and blocks screenshots.

You can delete everything at any time with **Settings → Erase all data**, which overwrites card data and destroys the encryption key. Uninstalling the app also removes all of it.

## 4. Backups

Android cloud backup and device-to-device transfer are **disabled** for this app.

You can create an encrypted backup file yourself (**Settings → Export encrypted backup**). The file is encrypted with a passphrase you choose and saved only where you pick with the system file picker. The developer never receives it. If you save it to a cloud folder, that provider's own privacy policy applies to the file.

## 5. Permissions

| Permission | Use |
|---|---|
| NFC | Reading, writing and emulating NFC tags you hold to the phone |
| Biometric / fingerprint | Optional app lock |
| Vibrate | Haptic feedback, and the optional "vibrate" workflow action |
| Run at startup (`RECEIVE_BOOT_COMPLETED`) | Refreshing home-screen widgets after a restart |

The app declares which other apps it may open (for "open app" automations). It does not read your list of installed apps.

## 6. NFC and card data

The app only reads tags that you deliberately hold to your phone. It does not bypass card security, and it does not copy payment, transit or protected access credentials. Data read from a tag is never sent anywhere.

## 7. Children

The app is not directed at children and collects no personal information from anyone.

## 8. Changes

If this policy changes, the new version will be published at this address with a new effective date. Any change that would collect data would also need a new app version and an updated Play Store data-safety declaration.

## 9. Contact

**anand.svaidya24@gmail.com**
