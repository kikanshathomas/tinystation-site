# Tiny Station: Idle Trains: Play Console checklist (v1)

Marketing, 2026-11-16. This file gives a plain answer for every Play Console task for `com.tinystation.app`, so whoever fills in the Console can copy from it. It's modelled on [Tiny Terminal's checklist](../../idle-airport/store/play-console-checklist.md), and the longer answers are in the other files in this folder.

Lines marked **to confirm** wait for this game's own ads and billing PRs. They follow Tiny Terminal's confirmed setup until then.

## App content (Policy → App content)

| Task | Answer |
|---|---|
| **Privacy policy** | `https://tinystation.app/privacy`. The text is in [privacy-policy.md](privacy-policy.md). The page must be live before you submit (see "Site tasks" below). |
| **App access** (sign-in details) | **All functionality is available without special access.** There are no accounts, no sign-in and no login screen, so reviewers need no credentials. |
| **Ads** | **Yes, my app contains ads.** Rewarded ads and interstitial ads from Google AdMob: rewarded videos the player chooses to watch for a boost, and full-screen ads at natural breaks in play, within the spec's limits. |
| **Content rating** | Fill in the IARC questionnaire as in [content-rating.md](content-rating.md). Category: Game. All content questions are "No" except digital purchases, which is "Yes". Expected result: Everyone / PEGI 3, with in-app purchases. Rating email: `support@ubersoft.pro`. |
| **Target audience and content** | **Target age groups: 13–15, 16–17 and 18+.** Leave every under-13 group unticked. When asked whether the store listing could unintentionally appeal to children, answer **No**: it's a railway-station management game, with no child-focused characters or themes. **Why 13+:** choosing any under-13 group puts the app under Google's Families policy. That requires Families-certified ad settings, child-directed ad requests and an extra review. The privacy policy says the game is meant for players 13 and over. Thomas can change this; if he does, the ads, data-safety and privacy answers change with it. |
| **Data safety** | Answer as in [data-safety.md](data-safety.md). Data is collected: Yes, only by AdMob. Encrypted in transit: Yes. Accounts: No. The AdMob data types are the same as Tiny Terminal's; **to confirm** in this game's ads PR. |
| **Advertising ID** | **Yes**, the app uses the advertising ID, for **Advertising or marketing** (AdMob). The `AD_ID` permission must be in the manifest. **To confirm** in the ads PR. |
| **Government apps** | **No**. |
| **Financial features** | **None**. The app offers no financial features; Remove Ads is an ordinary in-app purchase. |
| **Health** | **No** health features. |
| **News app** (if shown) | **No**. |

## Store presence

| Task | Answer |
|---|---|
| **App category** | Game → **Simulation**. Tags: Idle, Management, Tycoon, Casual and Offline, or the closest names Play offers ([play-listing.md](play-listing.md), section 2). |
| **Contact details** | Email: **`support@ubersoft.pro`**. Website: **`https://tinystation.app`**. Phone: leave blank. Use no personal email. |
| **Main store listing** | App name ("Tiny Station: Idle Trains", always the full title), short description and full description: [play-listing.md](play-listing.md), section 1. Icon: `brand/icon-512.png`. Feature graphic: `brand/feature.png`. Phone screenshots: section 4 of play-listing.md, which needs real v1 screens. |

## Monetize: the in-app product (Remove Ads)

This is a one-time product (non-consumable), $2.99 US. Play shows the title and description on the purchase sheet.

| Field | Text | Length |
|---|---|---|
| **Product ID** | `remove_ads`. This is a suggestion, and the billing PR decides. The ID can't be changed or reused once created. | |
| **Title** | `Remove Ads` | 10 of 55 |
| **Description** | `Turns off the full-screen ads and gives you your 12 daily coin boosts with no videos to watch. A one-time purchase that stays with your Google account.` | 151 of 200 |
| **Price** | $2.99 US. Let Play set local prices from it. | |

- "Stays with your Google account" is only true if the game restores the purchase after a reinstall or on a new phone. **To confirm** in the billing PR. If restore isn't built, cut the last sentence to "A one-time purchase."
- Remove Ads turns off the interstitials and gives the same 12 boosts a day with no video (spec, Monetization).
- "12 daily coin boosts" matches the spec. If Engineering changes the boost count, change this text too.

## Site tasks (tinystation.app)

The **developer website** in the listing is **`https://tinystation.app`**:
- It's the game's own domain and hosts the privacy page.
- AdMob looks for `app-ads.txt` at the root of the website named in the listing.

The tinystation.app site session builds the site from this package. It needs:

1. **Privacy page** at `/privacy`, with the text from [privacy-policy.md](privacy-policy.md), and the effective date set to the go-live date.
2. **`app-ads.txt`** at the site root, so it's served at `https://tinystation.app/app-ads.txt` as plain text. The file is [app-ads.txt](app-ads.txt) in this folder. It's the same AdMob publisher as Tiny Terminal, so it's the same line:

   ```
   google.com, pub-5470085056941013, DIRECT, f08c47fec0942fa0
   ```

   - Serve it over HTTPS at the root domain, with no redirect to another domain.
   - After it's live, AdMob can take about a day to find it. Check AdMob → Apps → app-ads.txt status.

Both changes go live through the site's normal QA check and Thomas's go.
