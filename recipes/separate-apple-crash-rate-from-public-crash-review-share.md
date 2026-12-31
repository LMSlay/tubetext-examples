# Separate Apple's session-based crash rate from public crash-review share

A release can have more reviews mentioning crashes even when its reported crash rate falls. These signals describe different populations. Use them together to collect evidence, rather than turn review text into an estimate of affected users.

## Keep the two denominators separate

Apple defines crash rate using crashes divided by sessions over the chosen period. App usage reports cover people who opted in to share usage information. A session is a use lasting at least two seconds; returning from the background can count again. The number of crashes does not establish the number of unique users or sessions that crashed.

A public-review theme count uses the number of distinct written reviews captured in the chosen sample. It does not include all installations, all ratings, all crash reports, or necessarily every written review. A reviewer might describe several crashes, a different version, or an older experience. A review saying an app crashed is a symptom to investigate, not a confirmed crash event.

## Worked example (synthetic, not a live export)

| Same app, territory, device scope and interval length | Version A | Version B |
|---|---:|---:|
| Reported sessions | 1,000 | 500 |
| Reported crashes | 20 | 5 |
| Crashes / sessions | 2% | 1% |
| Reported opt-in rate (illustrative) | 50% | 25% |
| Distinct sampled written reviews | 80 | 40 |
| Written reviews mentioning a crash | 8 | 8 |
| Crash-review theme share | 10% | 20% |

Both versions have eight crash-related reviews, but the review share doubles. The telemetry ratio falls. Neither establishes that fewer or more people actually experienced a crash across the entire install base. The changed opt-in rate is a coverage warning, not a multiplier for reconstructing private events.

If the A and B session and crash counts really describe disjoint cohorts with the same reporting definition, their combined rate is (20 + 5) / (1,000 + 500) = 1.67%, not the simple average of 2% and 1%. For the disjoint review samples the combined theme share is 16 / 120 = 13.33%. Do not aggregate the two signals with one another.

A missing crash report or suppressed cell must remain unknown; it is not automatically zero. Apple's downloadable usage reports apply privacy safeguards, and some reports are absent below data thresholds. Late or corrected reports also warrant retaining a retrieval timestamp. If sessions are zero or unavailable, withhold the rate. Use the same crash-count definition: the App Crashes and App Crashes Expanded report families need not count the same class of event.

## A review-to-QA checklist

1. Record app identifier, explicit app version when available, platform/OS/device dimensions, selected territory, capture date and comparable observation windows. Avoid assuming review date equals version.
2. Keep original review IDs and text in the authorized export; deduplicate overlapping pages and edits. Tag the symptom (after launch, after update, during a particular action) rather than infer the stack trace.
3. Record report family, date, reporting scope, session count, crash count, opt-in information, suppressed/missing status and retrieval time. Do not try to identify individual devices or connect review authors to private telemetry.
4. Calculate the two ratios independently with matching in-signal denominators; never divide crashes by review counts or reviews by sessions.
5. Look for a shared version/device/action pattern, then verify against authorized crash diagnostics and regression tests. A decrease in one signal does not automatically resolve the other.
6. Keep results pending when the sample is censored, missing, capped, or from mismatched report families.

This is a static review-analysis workflow for an authorized review export and your own aggregate App Store Connect data; TubeText does not retrieve private App Store Connect telemetry, guarantee complete public review coverage, identify affected devices, or reproduce the crash. For other platforms do not reuse Apple's metric definitions. No Actor or API run was performed for this example.

## Primary references (checked 2026-12-31)

- [Apple: Measuring app performance, Crash rate and data privacy](https://developer.apple.com/app-store-connect/analytics/)
- [Apple: App usage metrics and opt-in rate history](https://developer.apple.com/help/app-store-connect-analytics/engagement/app-usage/)
- [Apple: Analytics reports and privacy safeguards](https://developer.apple.com/help/app-store-connect-analytics/overview/analytics-reports-api/)
- [Apple: App Crashes Expanded report](https://developer.apple.com/documentation/analytics-reports/app-crashes-expanded)
