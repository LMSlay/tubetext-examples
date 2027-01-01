# Separate Apple retention revisions from new day-seven sessions

A reported day-seven retention rate can change after day seven. A developer should not automatically attribute that revision to a patch, a delayed review, or new sessions on day seven.

## Check the denominator as well as the event date

Apple's [App retention documentation](https://developer.apple.com/help/app-store-connect-analytics/engagement/app-retention/) explains retention in terms of devices that installed on a given date and opened the app at the selected day offset. Devices that have never opened the app do not enter the calculation. A later first open can expand the denominator for earlier day offsets of that installation cohort. Analytics is based on opted-in usage telemetry; some cohorts are suppressed or delayed.

Keep the installation date and age, data retrieval date, scope, and available active-install cohort separate from a public review's posting date.

## Fictional same-cohort revision

Assume a fixed installation cohort contains 1,000 distinct eligible telemetry-reporting devices, of which 600 have opened the app by the first snapshot after day seven. Exactly 180 of them opened on day seven. For this mathematical example, those day-seven data are already complete; subsequently another 100 devices open for the first time after day seven, and their first opens are on a later day. No new day-seven sessions are added.

| Observation | Snapshot 1 | Snapshot 2 |
|---|---:|---:|
| Devices installed (hypothetical fixed group) | 1,000 | 1,000 |
| Cohort devices that have opened by retrieval | 600 | 700 |
| Devices that opened on day seven | 180 | 180 |
| Retention, day seven | 30.00% | 25.71% |

The reported rate changes by about -4.29 percentage points even though the day-seven numerator did not change. If another 50 cohort devices first open after that, the denominator is 750 and the same numerator yields 24.00%.

The custom ratio 180 / 1,000 = 18% describes day-seven opens relative to this fictional fixed installed-device cohort, not Apple's retention metric. In actual reports, installation events and unique devices can differ, and the exact eligible cohort and opt-in coverage may not be available from a public data export.

## Compare releases without misreading revisions

1. Match the installation date or cohort age, app version, platform, territory and retrieval maturity across comparisons.
2. Inspect the authorized usage report's denominator and numerator evidence separately. If only a rate is available, note that the cause of a revision is unknown.
3. Preserve the original observation and revised data rather than retroactively replacing the historical value without provenance. A privacy-suppressed cell does not indicate zero.
4. Use public reviews to identify possible problems, for example a difficult onboarding step. Count deduplicated review themes within a consistent sample, not as counts of individual retained or unretained devices. Do not try to link reviewers to private usage telemetry.
5. Confirm any change in the onboarding or release workflow with an authorized regression check and matched-age, matched-scope engagement evidence.

Apple's [app usage definitions](https://developer.apple.com/help/app-store-connect-analytics/engagement/app-usage/) distinguish installation events from active devices and sessions. [Analytics report privacy guidance](https://developer.apple.com/help/app-store-connect-analytics/overview/analytics-reports-api/) explains data availability limits. A public-review analysis is complementary and cannot infer the private cohort denominator, event counts or causal impact.

This is an educational fixture for an authorized review export and the developer's own aggregate analytics, not a claim that TubeText accesses App Store Connect or guarantees complete public review coverage. No Actor, app or analytics account was run.
