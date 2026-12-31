# Check Apple's retention denominator after delayed first open

A historical Day 1 retention cell may decline even when the number of devices opening on Day 1 has not changed. Before attributing that decline to onboarding complaints or a release, verify the cohort's denominator and the report snapshot.

## Follow installation date, not review date

[Apple's App retention guidance](https://developer.apple.com/help/app-store-connect-analytics/engagement/app-retention/) describes cohorts by installation day and day offsets from installation. Only installers who have opened the app qualify for the reported retention cohort. A device first opening days later can enlarge the original day's denominator; it does not move its install date to the first-use date.

The measurements use opted-in usage data. Do not treat this subset as all downloads or every person using the app. A blank cell can reflect insufficient data or privacy protection, not necessarily zero activity.

## Synthetic example: same historical day, later retrieval

Imagine the January 1 install cohort contains 120 observed installed devices in an illustrative dataset. At the first retrieval, 80 have opened the app at least once, of whom 32 opened on January 2. Ten more first open on January 10. Assume all other counts and scope remain unchanged.

| January 1 install cohort | Retrieved January 3 | Retrieved January 11 |
|---|---:|---:|
| Illustrative installed devices | 120 | 120 |
| Devices qualifying for retention denominator | 80 | 90 |
| Devices opening on Day 1 (January 2) | 32 | 32 |
| Day 1 retention | 40.00% | 35.56% |
| Devices not yet opened | 40 | 30 |

The reported ratio falls by about 4.44 percentage points with no decrease in the fixed Day 1 numerator. Dividing 32 by all 120 devices gives 26.67%, a different denominator for a different question. In actual Apple reporting these illustrative counts may not all be available or correspond to your separate installations metric; do not reconstruct them from rounded percentages.

Suppose another January 1 cohort, properly disjoint by device, has 30 Day 1 openers out of 100 qualified devices at the same January 11 snapshot. For these two hypothetical groups together, 62/190 = 32.63%; the arithmetic mean of the two percentages is 32.78%, not the pooled count-based rate. Do not assume a dashboard's average row uses this calculation.

## Separate public review triage

Consider 10 of 100 distinct sampled reviews mentioning confusing onboarding in one observation period and 12 of 80 in the next. Theme share changes from 10% to 15%. That is neither a measure of first activation nor a way to identify the devices appearing in private telemetry.

A reviewer may have installed the app much earlier. The version, territory, actual experience and review publication date may differ. Keep potentially relevant complaints as qualitative leads and reproduce the onboarding steps independently; don't infer cause from the two series alone.

## What to retain in an analysis

- Install cohort date, day offset, retrieval timestamp, numerator and denominator if available, otherwise the reported rate and its definition.
- Matching application, version, territory, device and campaign filters, where supported.
- Available opt-in information; unknown or privacy-suppressed values stay unknown.
- A fixed observation-age cutoff for comparing cohorts and the history of revised cells; don't overwrite early snapshots.
- A separate public-review export with sample scope, review ID, captured text, explicit version when available and capture date. Keep counts and review-theme shares independent of usage telemetry.
- A QA action for each reproducible symptom, without trying to identify a reviewer in the aggregate usage reports.

Static synthetic example for teams with their own authorized App Store Connect aggregate data and a supplied review export. It is not a live Apple report or a TubeText Actor run. TubeText does not retrieve private retention telemetry or guarantee review completeness.

Primary sources: [App retention](https://developer.apple.com/help/app-store-connect-analytics/engagement/app-retention/), [App usage and opt-in](https://developer.apple.com/help/app-store-connect-analytics/engagement/app-usage/), [Analytics reports API privacy safeguards](https://developer.apple.com/help/app-store-connect-analytics/overview/analytics-reports-api/).
