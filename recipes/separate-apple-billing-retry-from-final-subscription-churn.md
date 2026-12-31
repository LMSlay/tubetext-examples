# Separate Apple's billing retry from final subscription churn

An app may receive billing complaints while payment recovery is still underway. Do not count every initial renewal failure as a permanently lost subscription, or use public review frequency to classify the reasons for churn.

## Keep the subscription states apart

For ordinary auto-renewable App Store subscriptions, [Apple's subscription analytics guidance](https://developer.apple.com/help/app-store-connect-analytics/monetization/subscriptions/) distinguishes a billing issue being recovered, voluntary churn and involuntary churn. Apple may attempt payment recovery for up to 60 days. A grace period, if applicable and configured, provides continued service for its defined duration; it is not itself successful collection. Read the [billing grace period guidance](https://developer.apple.com/help/app-store-connect/manage-subscriptions/enable-billing-grace-period-for-auto-renewable-subscriptions) for the applicable plan rules.

This workflow excludes monthly subscriptions with a 12-month commitment. Apple documents a separate suspended state and 90-day recovery period for those plans. Do not apply the ordinary 60-day assumption to those installments.

Select the correct report family: current subscription-state counts and dated subscription event counts answer different questions. A subscription's later state can change when recovery succeeds, and an initial billing problem may lead to multiple events. [Apple's Sales and Trends documentation](https://developer.apple.com/help/app-store-connect/measure-app-performance/view-subscription-data) describes cancellation events at expiration for a turned-off renewal and at the last billing attempt for the retry case.

## Worked example (synthetic ordinary monthly cohort)

Imagine 100 independent, already-paid subscriptions reaching their renewal boundary. Ignore free trials, refunds, reactivations after churn, plan changes and all unrelated cohorts. These are reconstructed mutually exclusive cohort outcomes, not copied dashboard totals.

| Cumulative result | Day 0 | Day 10 | After recovery window |
|---|---:|---:|---:|
| Successful immediate renewal | 70 | 70 | 70 |
| Recovered from initial billing failure | 0 | 8 | 15 |
| Initial failures still unresolved | 20 | 12 | 0 |
| Voluntarily expired at renewal boundary | 10 | 10 | 10 |
| Final unrecovered billing churn | 0 | 0 | 5 |
| Total cohort | 100 | 100 | 100 |

On day 0, the initial billing-failure share is 20/100 = 20%. The day 10 renewal recovery share among the initially failed group is 8/20 = 40%. Twelve remain unresolved. After the window, 15/20 = 75% have recovered, and final involuntary churn is 5/100 = 5% of the original cohort. Including the 10 voluntary expirations gives 15% final churn for this particular model. Counting 20 failed and 10 voluntary on day 0 as final churn would overstate this by 15 percentage points.

Do not treat the 85 ultimately renewed subscriptions as a count of unique people or a revenue figure. Recovery timing, price, tax, commission, service delivery and the next renewal may differ. Compare financial proceeds separately.

## Reviews are a separate diagnostic

Suppose a public review capture has 12 of 80 distinct reviewed entries describing payment or renewal trouble. The 15% review-theme share is not the initial failure rate, not the share of recovered customers and not the voluntary/involuntary breakdown. Reviews can describe older versions, another payment channel or a different date. Do not try to identify review authors in private billing reports.

## What to put in your QA export

- Keep subscription product, renewal boundary, reporting period, retrieval time and previous/current states. Use authorized aggregate data, and specify whether you are comparing events, states or a reconstructed cohort.
- Match plan duration, upgrade/downgrade rules and time window. Keep recovery pending until the correct window closes; missing report rows are unknown rather than zero.
- Record final churn reasons separately from billing issue entries and recoveries. Do not add the same subscription's successive events as distinct losses.
- Maintain a separate review worksheet with review ID, captured text, version if explicit, date, sample scope and symptom. Requests to cancel, pricing confusion, failed renewal and entitlement problems are different diagnostic tags.
- Investigate reported symptoms using authorized records and reproduce the service flow. No change to grace-period settings is implied by this worksheet.

Static synthetic example for teams with their own App Store Connect data and authorized review exports. TubeText does not access private Apple subscription telemetry, link review authors to accounts, change billing settings or verify refunds; no Actor or account action was performed.

Sources: [Apple subscription analytics](https://developer.apple.com/help/app-store-connect-analytics/monetization/subscriptions/), [metric definitions](https://developer.apple.com/help/app-store-connect-analytics/reference/metrics-definitions/), [Sales and Trends subscription events](https://developer.apple.com/help/app-store-connect/measure-app-performance/view-subscription-data), [billing grace period](https://developer.apple.com/help/app-store-connect/manage-subscriptions/enable-billing-grace-period-for-auto-renewable-subscriptions).
