# Tiny Station: Idle Trains: Google Play listing (v1)

Marketing, 2026-11-16. This is the store listing for the first Play release (spec, MVP). Package: `com.tinystation.app`. Language: English (en-US).

It's modelled on [Tiny Terminal's listing](../../idle-airport/store/play-listing.md) and based on the [Tiny Station spec](../docs/game-tiny-station-spec.md) (Pitch, Core loop, Fleet, Monetization, MVP). It describes only what the first release contains: two stations and three trains.

> **Name risk: high.** Two existing Google Play games are called **Tiny Station** and **Tiny Station 2**, with about 1.9M and 1.1M installs ([name check, section 2](../../name-check-tiny-series.md#2-tiny-station-tiny-station-idle-trains-refresh)). The title is Thomas's choice (2026-11-08).
> - **Before launch**, Thomas commissions a trademark search for TINY STATION (classes 9 and 41; US, EU and UK), and Marketing re-runs the store search, as the spec asks.
> - Until then, the listing always uses the full title, **"Tiny Station: Idle Trains"**, and never "Tiny Station" on its own.

Lines marked **to confirm** depend on this game's own ads and billing PRs. They follow Tiny Terminal's confirmed setup and are re-checked when those PRs land.

## 1. Listing text

### App name (25 of 30 characters)

```
Tiny Station: Idle Trains
```

- The subtitle is what sets us apart from the older Tiny Station games, so it's never dropped.
- The name has no "free", "best", "#1", emoji or prices in it.

### Short description (71 of 80 characters)

```
Get every passenger onto the right train before it leaves the platform.
```

### Full description (see the count under the box)

```
Run a small railway halt into a busy station, one passenger at a time.

Tiny Station: Idle Trains is a calm, top-down idle game. Passengers walk in from the street, buy a ticket, pass the barrier gates, check the departure board and head for their platform. Every train runs to a fixed timetable: a clock above each platform counts down, and when it hits zero the train leaves, full or not. Every passenger on board earns coins, with a bonus when the whole train is full.

BEAT THE CLOCK
• Each platform has its own departure clock, and trains never wait
• Send people to the right platform: a better departure board means fewer wrong turns and fewer missed trains
• Get everyone on board in time, then watch the next train roll in

RUN THE STATION
• Upgrade the ticket hall, barrier gates, departure board, platforms and the café
• Add lanes and staff where the crowd builds up
• Watch every part of the station get richer as it levels up
• At most three upgrade cards at a time, so the next step is always clear

COLLECT YOUR TRAINS
• Collect and level up three trains: the quick two-car Shuttle, the four-car Regional and the six-car Express
• Each train has its own seats and perk
• Trains are earned with coins, never sold for money

GROW YOUR NETWORK
• Fill departures to open new wings with their own platforms
• Open a route to a second station, Ironbridge Central, with an iron-and-glass roof and a clock tower
• Build its signal box to run trains closer together
• Your first station keeps paying a share of its income through the route

PLAY AT YOUR OWN PACE
• Your station keeps earning while you are away, up to a time limit
• Short sessions are fine: check in a few times a day
• No timers to wait on and no energy system

ADS AND PURCHASES
• Free with ads: full-screen ads at natural breaks in play, never in your first minutes
• Watch an optional rewarded video for a short coin boost, up to 12 a day
• One optional purchase, Remove Ads ($2.99 in the US, a one-time payment): turns off the full-screen ads, and gives you the same 12 boosts a day without watching any videos
• No loot boxes, no paid skips and nothing else to buy

ABOUT THIS VERSION
This first release has two stations, Millbrook Halt and Ironbridge Central, with three wings each, and three trains. Four more trains appear in the fleet list, locked. They are not playable in this version.

Your progress is saved on your phone. There are no accounts, no sign-in and no analytics.

Privacy policy: https://tinystation.app/privacy
```

Length: **2,511 of 4,000 characters**, counted by script on the text inside the box.

**Check before submitting:**
- **Placeholder names:** Millbrook Halt, Ironbridge Central, Shuttle, Regional and Express are the spec's placeholders (open question 1). If Thomas changes any of them, change this text too.
- **Boost wording:** the listing says only "a short coin boost", so Engineering can tune the boost without the listing changing. **To confirm** with the ads PR.
- **Price:** Play shows local prices, so "$2.99 in the US" stays true elsewhere. **To confirm** that the Play Billing product is priced at $2.99 US.
- **"Three wings each":** the MVP is both stations with 6 wings in total (spec, MVP).
- **"Four more trains … locked":** the spec says the sleeper, heritage steam train, tram and double-deck commuter are shown locked in the first release (spec, Fleet). If they're cut from the build, drop that sentence.
- **"A bonus when the whole train is full":** this is the spec's full-train bonus, +25% when every seat is taken. Tiny Station has no on-time bonus, because a train always leaves on time.
- **Time limit:** "up to a time limit" doesn't promise the limit can be raised. Add "you can raise" only if this game keeps Terminal's upgrade from 2 h to 8 h.

## 2. Category and tags

- **App or game:** Game.
- **Category:** **Simulation** (recommended), as for Tiny Terminal. Idle train and station games sit there.
- **Tags** (choose up to 5 in Play Console from Google's list): **Idle**, **Management**, **Tycoon**, **Casual**, **Offline**. Use the closest names Play Console offers.
- **Contact details:** email `support@ubersoft.pro`, website `https://tinystation.app`. A phone number is optional; leave it blank.

## 3. Ads declaration and target audience (Play Console, App content)

- **Contains ads:** Yes (rewarded ads and interstitial ads, AdMob).
- **Advertising ID:** Yes, used for advertising (AdMob). The `AD_ID` permission must be in the manifest. **To confirm** in this game's ads PR.
- **Target age groups:** **13–15, 16–17 and 18+** (recommended, as for Tiny Terminal). Thomas decides.
  - Picking an under-13 group puts the app under Google's Families policy, which needs Families-certified ad settings and child-directed ad requests.
  - If Play asks whether the listing could appeal to children, our answer is no: it's a management game aimed at teens and adults, with no child-focused characters or themes.
- **Government app, news app, financial features, health:** No.

Every Play Console task, with its answer, is in [play-console-checklist.md](play-console-checklist.md). Data safety and content rating are in [data-safety.md](data-safety.md) and [content-rating.md](content-rating.md). The privacy policy is in [privacy-policy.md](privacy-policy.md).

## 4. Screenshot plan (phone, portrait, 1080 × 1920)

- **Who makes them:** Engineering captures real v1 screens once the game runs. Design adds the caption band in the Tiny series brand style (Inter 800 caption, Inter 500 sub-line, cream ground).
- **What exists:** [`brand/`](../brand/) holds only `icon-512.png` and `feature.png` so far, with no draft screenshots.

**Rules:**
- Show only what v1 can do: both stations, the Shuttle, Regional and Express, and the signal box.
- No "CONCEPT" labels.
- No real railway company, station or train-maker names, and no real liveries.
- No prices on screenshots.

Use 6 shots:

| # | Screen to capture | Caption | Sub-line |
|---|---|---|---|
| 1 | Millbrook Halt mid-game: a Regional boarding, a departure clock near zero, crowds at the barriers | Run a tiny station | Get every passenger on board in time |
| 2 | Close-up of a platform with its departure clock and a train about to leave | Trains leave on the clock | Full or not, so route people fast |
| 3 | The upgrades sheet with 3 cards, one of them the departure board | Upgrade what slows you down | A better board means fewer wrong turns |
| 4 | Fleet screen with the Shuttle, Regional and Express, each with its seat map | Collect and level up trains | Each one has its own seats and perk |
| 5 | Ironbridge Central under its glass roof, with the signal box built | Open a route to a new station | Ironbridge Central has its own look |
| 6 | The "While you were away" card over the station | Earns while you're away | Keep earning between sessions |

- **Optional 7th:** the same station part at Lv 1, Lv 5 and Lv 10, captioned "Watch every station grow".
- Don't show the four locked trains in a way that suggests they're playable.

**Also needed** (in `brand/`):
- **Icon:** `icon-512.png`.
- **Feature graphic:** `feature.png` (1024 × 500). Check it has no CONCEPT label or claims before upload.
- Both use the full title or the series tile, never "Tiny Station" on its own.

## 5. What needs Thomas or another department

1. **Thomas:**
   - the TINY STATION trademark search before launch;
   - the target age groups (13+ recommended);
   - the placeholder station and train names (spec, question 1).
2. **Marketing:** a fresh store search for "Tiny Station" before launch, as the spec asks.
3. **Engineering (this game's ads and billing PRs):** AdMob's data types, the consent message and Privacy options, the `AD_ID` permission, the boost wording and the $2.99 product.
4. **The tinystation.app site session:** the privacy page and `app-ads.txt` (see [play-console-checklist.md](play-console-checklist.md)).
5. **QA & Security:** owns the v1 changelog and Play release notes. This listing doesn't include them.
