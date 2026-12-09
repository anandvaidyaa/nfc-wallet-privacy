---
layout: default
title: NFC Wallet — Privacy Policy
---

# NFC Wallet — Privacy Policy

_Effective date: 9 December 2026 (updated for version 1.1.0) · Applies to: NFC Wallet for Android (package `com.nfcwallet.app`)_

NFC Wallet is a local-first NFC toolkit. This policy explains what the app does with information. The short version: **your cards, scans, backups and settings never leave your phone.** From version 1.1.0 the app shows one small ad banner, provided by Google AdMob; Google collects some device data to serve it (see section 2).

## 1. Who we are

NFC Wallet is published by **Anand Vaidya**. Questions about this policy: **anand.svaidya24@gmail.com**.

## 2. Data collected

**The developer receives no data from the app.** There are no accounts, no sign-in, no analytics and no crash reporting run by the developer.

**Advertising (version 1.1.0 and later).** The app shows a single banner on the Explore page using the Google Mobile Ads SDK (AdMob). The app requests the `INTERNET` permission only for this. The app's own code makes no network connections and never passes card, scan, backup or settings data to the ads SDK.

To serve and measure ads, Google may collect:

- the device's advertising ID,
- IP address and approximate location derived from it,
- device and app information (model, OS version, app version, language),
- ad interactions (views, taps) and diagnostics.

Google uses this as described in its policy: [How Google uses information from sites or apps that use its services](https://policies.google.com/technologies/partner-sites). Where the law requires it (for example in the EEA, UK and Switzerland), the app asks for your consent through Google's consent message before any ad is requested, and you can change your choice later in **Settings → Ad privacy choices**. You can reset or delete your advertising ID, or opt out of personalised ads, in your phone's Google settings.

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
| Internet, network state, advertising ID (`INTERNET`, `ACCESS_NETWORK_STATE`, `AD_ID`) | Used only by the Google Mobile Ads SDK to show the ad banner |

The app declares which other apps it may open (for "open app" automations). It does not read your list of installed apps.

## 6. NFC and card data

The app only reads tags that you deliberately hold to your phone. It does not bypass card security, and it does not copy payment, transit or protected access credentials. Data read from a tag is never sent anywhere, including to the ads SDK.

## 7. Children

The app is not directed at children. The developer collects no personal information from anyone; ad data collection by Google is described in section 2.

## 8. Changes

If this policy changes, the new version will be published at this address with a new effective date. Any change to what data is collected also comes with a new app version and an updated Play Store data-safety declaration.

## 9. Contact

**anand.svaidya24@gmail.com**
