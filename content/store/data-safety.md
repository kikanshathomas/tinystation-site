# Tiny Station: Idle Trains: Play data-safety answers (v1)

Marketing, 2026-11-16. These answers are for Play Console → App content → Data safety, for `com.tinystation.app`. They're modelled on [Tiny Terminal's](../../idle-airport/store/data-safety.md).

What they're based on:
- The spec: the same rules as Tiny Terminal. No analytics SDK, local save only, no account.
- The only data collected is what AdMob collects for its ads (rewarded and interstitial).

Tiny Station uses the same AdMob SDK and the same ad setup as Tiny Terminal (spec, Monetization). So the AdMob rows below copy Tiny Terminal's confirmed answers (from kikanshathomas/tinyterminal `docs/admob.md`). They're **to confirm** against this game's own ads PR, as are the billing and backup notes.

## Overview questions

| Question | Answer | Note |
|---|---|---|
| Does your app collect or share any of the required user data types? | **Yes** | Only through the Google Mobile Ads SDK (AdMob), for its rewarded and interstitial ads. |
| Is all user data collected by your app encrypted in transit? | **Yes** | AdMob sends its data over HTTPS. The game itself sends nothing. |
| Which ways can users request that their data is deleted? | **No account, so no in-app request.** | Players can reset their advertising ID in Android settings, and uninstalling deletes the local save. Check whether Play asks for a deletion URL; if it does, point to tinystation.app/privacy. |
| Does your app let users create an account? | **No** | |
| Has the app been independently security-reviewed (MASA)? | **No** | |

## Data types (AdMob only)

The AdMob SDK collects and shares the advertising ID and app set ID, approximate location from IP, app interactions, and diagnostics and other app performance data. It uses them for advertising, analytics and fraud prevention, and sends them encrypted. These are the same answers as Tiny Terminal's; **to confirm** in this game's ads PR.

| Data type | Collected | Shared | Optional? | Purposes |
|---|---|---|---|---|
| **Device or other IDs** (advertising ID, app set ID) | Yes | Yes | Required for ads to work | Advertising or marketing, Analytics, Fraud prevention, security and compliance |
| **Approximate location** (from IP address) | Yes | Yes | Required | Advertising or marketing, Analytics, Fraud prevention, security and compliance |
| **App interactions** (ad views, taps) | Yes | Yes | Required | Advertising or marketing, Analytics, Fraud prevention, security and compliance |
| **Diagnostics** and **Other app performance data** | Yes | Yes | Required | Advertising or marketing, Analytics, Fraud prevention, security and compliance |

**Not collected by the app or by us:**
- Name, email, phone, address or contacts.
- Precise location.
- Photos, videos, audio or files.
- Messages.
- Health or fitness data.
- Financial info, web history or installed apps.

## Notes

- **The game save** stays on the phone. Android's own backup may copy it to the player's Google account, so a save survives a reinstall, if this game uses the same backup rules as Tiny Terminal. That backup is handled by Android, not by us, and we can't see it. **To confirm** with Engineering.
- **The Remove Ads purchase** is processed by Google Play Billing. We have no server and receive no payment details. **To confirm** in the billing PR: if any purchase data reaches an Ubersoft server, add "Purchase history".
- **Consent:** in the EEA, UK and Switzerland, AdMob needs a consent message (Google's User Messaging Platform) before personalized ads.
  - It's shown before ads where consent is required.
  - Players can change their choice under Settings → Privacy options, as in Tiny Terminal. **To confirm** in this game's ads PR.
  - If they decline, Google shows non-personalized or limited ads.
- **No analytics:** no Firebase, crash reporter or other tracking SDK. If one is ever added, this form and the privacy policy must change first.
- **Target audience:** 13+ (recommended in [play-listing.md](play-listing.md), section 3). If Thomas adds under-13 groups, these answers change, because Families policy and child-directed ad settings apply.
