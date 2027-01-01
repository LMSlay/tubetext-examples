# Apple App Store pre-orders: separate fulfillment downloads from new launch conversions

Suppose an app launches after a successful pre-order campaign. A wave of automatic downloads can reflect decisions made before launch, not newly acquired customers on launch day. When triaging opening-week reviews, preserve the distinction.

Apple's [pre-order analytics guide](https://developer.apple.com/help/app-store-connect-analytics/acquisition/pre-orders/) explains how pre-orders and cancellations contribute to the net count and how fulfilled pre-orders enter download reporting. Its [metric definitions](https://developer.apple.com/help/app-store-connect-analytics/reference/metrics-definitions) also specify that a pre-order contributes to conversion rate when ordered, and the subsequent download is not counted as another conversion. These are App Store Connect measurement rules, not an estimate of your install base from public reviews.

## Synthetic one-territory launch

The following complete invented aggregate export assumes no additional pre-orders after release, no further cancellations through the cutoff, and exactly these cohorts. Use the same app, device/reporting scope and dates in practice.

| Outcome | Count |
|---|---:|
| Orders placed before launch | 200 |
| Cancellations before launch | 20 |
| Net pre-orders at release | 180 |
| Fulfilled pre-order downloads in launch window | 150 |
| Other first-time downloads in launch window | 200 |
| Redownloads in launch window | 30 |
| Total downloads in launch window | 380 |

There are 30 net pre-orders not observed as fulfilled by the example cutoff. That is not evidence of 30 additional cancellations, unsuccessful installs or users churning; fulfillment at a later time and reporting differences require separate verification.

If an illustrative conversion-rate export also has 2,000 unique device impressions in this same launch window, and all 230 other first-time and redownload events qualify for the conversion numerator, the pre-order fulfillment events must not be counted again:

- Incorrect unadjusted launch download ratio: 380 / 2,000 = 19%.
- Illustrative launch conversion ratio excluding previously counted pre-orders: 230 / 2,000 = 11.5%.
- Distinct from both: other first-time downloads / unique device impressions = 200 / 2,000 = 10%.

This arithmetic is a conditional worksheet, not a substitute for the actual App Store Connect conversion-rate metric. Separate export periods, filters, suppressed detail or incompatible denominators can prevent reconciliation. Do not sum unique device counts across days or categories without evidence that they do not overlap.

## Connect to feedback without inventing attribution

- Use the authorized App Store Connect report's pre-order dimension and [pre-order report](https://developer.apple.com/documentation/analytics-reports/app-store-pre-order) to reconcile release periods.
- Track public review counts and complaint themes separately. Finding 12 launch-period reviews does not identify which reviewers pre-ordered, downloaded, paid or continued using the app.
- A paid pre-order, actual proceeds and cash settlement are separate measures; do not assign a price to all pre-orders in this fixture.
- For a cross-platform release, [TubeText Google Play Reviews](https://apify.com/tubetext/google-play-reviews-ai) can separately provide public Android review text, ratings and available release fields. That is an Android feedback sample, not Apple acquisition analytics, cross-device identities or proof of iOS review coverage.

This is original synthetic educational material by TubeText Labs. It is not a live app report, Actor run, private data acquisition or a verified causal launch analysis. Consult current Store pricing before any new collection.
