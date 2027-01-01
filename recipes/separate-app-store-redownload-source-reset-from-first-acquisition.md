# Separate App Store redownload attribution from first-time acquisition

A returning customer can find an app through a new channel, redownload it and later pay. App Store Connect can assign the later activity to the redownload source. A good reactivation channel is valuable, but counting all of these downloads as new acquisitions produces the wrong customer-acquisition estimate.

## Check the measurement boundary

Apple's [acquisition documentation](https://developer.apple.com/help/app-store-connect-analytics/acquisition/acquisition), checked 2027-01-01, explains that subsequent sales, usage and subscriptions follow the source of the last manual App Store download. When a customer redownloads manually, that source can change. The [dimension reference](https://developer.apple.com/help/app-store-connect-analytics/reference/filters-and-dimensions/) also distinguishes the last download date from updates and restores.

[Apple's metric definitions](https://developer.apple.com/help/app-store-connect-analytics/reference/metrics-definitions/) distinguish initial downloads from repeat downloads; their sum is Total Downloads. Automatic updates and restores are not manual redownloads. Apple's conversion rate uses unique device impressions and includes preorders without counting the same preorder again when it subsequently downloads. The [Sales and Trends definitions](https://developer.apple.com/help/app-store-connect/reference/reporting/sales-and-trends-metrics-and-dimensions/) define app units separately. Do not assume download events are unique customers, or that a first download is a paying user. App usage also depends on analytics opt-in.

## A fictional equal-period, equal-market comparison

Assume the same app, acquisition source type, territory, device, complete reporting scope and date interval for both campaigns. No preorders in this fixture. The spend is advertiser-owned data, not a public store metric.

| Campaign | Spend | Unique device impressions | First-time downloads | Redownloads | Total downloads | Total download/impression rate |
|---|---:|---:|---:|---:|---:|---:|
| A | 400 | 500 | 100 | 0 | 100 | 20% |
| B | 400 | 500 | 40 | 60 | 100 | 20% |

Both have a modeled cost of 4 per download event. For a first-time download objective, campaign A costs 400 / 100 = 4; campaign B costs 400 / 40 = 10. B's redownload share is 60%. Reacquisition success is possible, but this table says nothing about unique new paying customers, retention, revenue, or profit. The modeled first-time download rate is 20% for A and 8% for B, not the official conversion-rate value when preorders are present.

A separate hypothetical history makes the attribution distinction concrete:

- A customer first downloads through channel A, later removes the app, then manually redownloads through channel B.
- The customer subsequently pays an illustrative 50 in proceeds. Under Apple's documented source rule, the later proceeds may appear against B. That does not make this person a first-time acquisition for B, or prove that B caused the payment.
- Before the redownload, previously attributed outcomes remain historical outcomes; do not rewrite prior periods merely to force a reconstructed lifetime source. You need a legitimate first-acquisition cohort or aggregate owner measurement to assess lifetime value by initial source. A simple total by latest source cannot recover individual journeys.

## Public review analysis is a different dataset

Public store reviews are feedback observations, not a download cohort or payment ledger. For example, [TubeText Google Play Reviews](https://apify.com/tubetext/google-play-reviews-ai) documents public Android rating, text, date, app version and developer-reply fields, plus an optional AI report. This can supply dated Android product-feedback themes as a separate workstream. It is **not** an iOS App Store Connect analytics integration, and public Android reviews must not be used as the denominator for iOS download, source attribution or conversion metrics.

For any App Store review data that you legitimately obtain, record storefront, date, language, version (when known), review ID and sample coverage separately. A customer saying they reinstalled is a qualitative clue, not evidence of a source reset. The app owner should retain authorized aggregate App Store Connect exports of source/period, first-time downloads, redownloads, preorders, unique impressions, proceeds and paying users on the documented basis. Preserve unknown or suppressed data instead of imputing zeros. Do not link reviewer identities to private payments or devices.

## Static acceptance checklist

1. A's total download count is 100.
2. B's total download count is 100.
3. Both total download/impression rates are 20% when there are no preorders.
4. Both cost per total download events are 4.
5. A first-time download cost is 4; B is 10.
6. B first-time download/impression rate is 8%, not 20%.
7. B redownload share is 60%; this is not a retention rate.
8. If first-time download count is zero, cost per first download is undefined, not zero.
9. If impression data is missing, a conversion rate is unknown.
10. When preorders exist, use Apple's conversion-rate definition and avoid recounting the eventual preorder download.
11. Manual redownload from B does not erase the original acquisition through A in a separate first-source cohort.
12. Future attributed sales, usage and subscriptions can move to the new source without constituting new customers.
13. Do not treat restores, automatic downloads or routine updates as evidence of manual redownload.
14. Keep real paying users, estimated proceeds and fully costed profit distinct from download counts.
15. No source history, App Store Connect export, Actor run, payment, or review-to-account identity join was performed in this static example.

The practical use is to evaluate first-time acquisition and returning-user activity independently, and use public feedback to form product hypotheses rather than to infer private conversion or revenue.
