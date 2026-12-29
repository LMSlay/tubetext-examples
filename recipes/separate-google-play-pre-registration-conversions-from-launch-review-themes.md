# Separate Google Play pre-registration conversions from launch review themes

A game launch report may show many pre-registrations, fewer installs and negative reviews about opening the game. These describe different populations and cannot be used interchangeably to estimate retention or lost sales.

## Align the launch clock and cohort

Google's [pre-registration documentation](https://support.google.com/googleplay/android-developer/answer/9859047?hl=en) defines the conversion measure around pre-registered people installing within the app's first 14 days of availability to them; eligible early-access/test installs may also be included. Auto-install depends on user/device eligibility and app configuration. A country may become available on a different date from another market. Google's [app statistics definitions](https://support.google.com/googleplay/android-developer/answer/139628?hl=en-en) identify Pacific Time as the reporting clock for pre-registration data. Read the actual filters and report windows.

Keep these separate:

- Pre-registration campaign country, launch availability date, report timezone and counted signup cohort.
- Native conversion count and completed 14-day observation window for that cohort.
- Public written review sample with app ID, date, requested country/language, version when available, and the collection's filters or cap.
- Actual installs, active users, purchasers, revenue or refunds only from authorized measurement. An installation is not necessarily an app open or purchase.

## Synthetic launch report

Assume comparable and final same-cohort native figures for market A, but only six days of data for market B. The public review observations use identical collection rules and are not linked to the signup cohort.

| Market | Pre-registered | Native conversions observed | Window | Written sample | Reviews mentioning startup |
|---|---:|---:|---|---:|---:|
| A | 1,000 | 400 | Complete 14 days | 80 | 20 |
| B | 500 | 100 | 6 days, incomplete | 50 | 15 |

A's completed native ratio is 40%; B's observed-to-date ratio is 20%, not a final comparison. A's observed startup complaint share is 25% of written reviews and B's is 30%; neither is the proportion of installers affected. The number of startup-free installers or reasons for non-conversion cannot be inferred from these values. Do not subtract review counts from conversions or infer that negative reviews belong to people who pre-registered. Keep a missing review response distinct from an empty written review sample.

## Turn reviews into an actionable QA queue

The [TubeText Google Play Reviews Scraper](https://apify.com/tubetext/google-play-reviews-ai) documents public review text, rating, date, version when available and developer reply, with country/language filters. Its [schema](https://apify.com/tubetext/google-play-reviews-ai/api/openapi) describes optional app details, review export and AI insights. Use public observed symptoms (startup crash, incompatible device, login error, reward not visible) to prioritize reproducible QA checks against the correct release and device. Do not claim the review proves a pre-registration event, conversion, auto-install failure, payment or incident rate. If you own the app, compare grouped public symptoms with authorized Play Console and in-app telemetry without attempting to identify individual reviewers.

There is no live collection or app test in this example. Keep the official conversion metric and the sample's denominator in separate columns. See [current Actor pricing](https://apify.com/tubetext/google-play-reviews-ai/pricing) for collection/report charges; the price of a review export is not acquisition cost.
