# Separate App Store In-App Event downloads from public review themes

An event card may draw downloads and app opens while written reviews mention the same promotion. These are different evidence streams. A review mentioning an event is not proof that the reviewer discovered or downloaded the app from its event card.

## 1. Start with the authorized event report

In App Store Connect Analytics, open Acquisition > In-App Events. Choose the specific event, reporting period, territory and device settings. Keep the app and event identifiers, report generation date, time zone, and filters with every export.

Apple reports event impressions (including the card and detail page), detail-page views, opens through the card, net reminders and notification taps. It also supports filtering download, usage and sales metrics for events. Event-level data appears after the event reaches five first-time downloads; individual event data in bulk exports requires detailed analytics reports with stricter privacy protections. A blank row is unknown, not zero, unless reporting coverage and the actual zero are verified.

Sources: [Apple In-App Events analytics](https://developer.apple.com/help/app-store-connect-analytics/acquisition/in-app-events/), [metric definitions](https://developer.apple.com/help/app-store-connect-analytics/reference/metrics-definitions/), [dimensions and source types](https://developer.apple.com/help/app-store-connect-analytics/reference/filters-and-dimensions/).

## 2. Collect public feedback separately

[TubeText App Reviews API](https://apify.com/tubetext/google-play-reviews-ai/input-schema) accepts App Store app IDs or URLs and a country; the country embedded in a supplied App Store URL takes precedence. For a matched event-period review sample, use the same app and storefront, request new reviews from the start of the window, retain written text, rating, date and reported version, and filter the ending date downstream. Preserve collection time, source and any coverage gaps. The public iOS feed has a limited depth (the input documentation states up to 500 per sort order and country), so do not label an export a census.

The optional AI report is not required; use a transparent manual label set for the example below. App Store reviews do not expose the private event-attribution identifier. Do not infer a download source or identify a reviewer's device from a date, name, or keyword.

## 3. Worked example (fictional, not an Actor run)

Same iOS app, same storefront, seven-day event period:

| Authorized event metric | Count |
|---|---:|
| Event impressions | 1,200 |
| Unique device impressions | 800 |
| Detail-page views | 360 |
| Unique detail-page devices | 240 |
| First-time downloads | 40 |
| Redownloads | 20 |
| Opens from event card | 90 |
| Reminders (60 added, 10 canceled) | 50 |
| Notification taps | 30 |

Total downloads = 40 + 20 = 60. First-time share of downloads = 40/60 = 66.7%. Unique detail-page devices / unique impression devices = 240/800 = 30%. Total event downloads / unique impression devices = 60/800 = 7.5%, a descriptive ratio for this example, not a person-level funnel or a claim of incremental installs. First-time downloads / unique impressions = 5%. Do not add opens, reminders or notification taps to downloads: those measures can overlap and are not unique purchasers.

Separate public review table: 25 sampled written reviews, 8 explicitly discussing event-related rewards or access problems. The sample theme share is 8/25 = 32%. The event attribution of all 25 reviews is unknown. The 8 comments do not imply 8 of the 60 attributed downloads, and 8/60 is not a complaint rate. The other 17 reviews are not evidence of successful participation.

If a second event has only four first-time downloads and does not appear in its analytics report, leave that event's metrics unavailable. A threshold of five is not a promise every detailed cross-section will be present.

## 4. Decide what to investigate

- Use the authorized event report to compare like-for-like discovery and download metrics. Do not sum unique-device counts across event, day or territory slices without checking deduplication.
- Use review themes as QA hypotheses: e.g., event entry opens the wrong screen, reward entitlement does not appear, or a prior version cannot join. Record the reported version and unresolved details; ask the app's own QA team to reproduce on supported builds.
- Verify actual participation, entitlement, payments and retention with the app owner's own authorized telemetry. Never treat public review volume as event conversions or ROI.

A practical output is a two-table weekly brief with consistent app/window/storefront filters and an evidence column. No private Apple analytics access, event cohort linkage, paid run, or live QA is demonstrated here. This is an educational static example only.
