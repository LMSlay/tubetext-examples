# Separate Google Play wake-lock duration from battery-review complaints

A review complaining that a phone loses battery overnight is actionable user feedback. It is not a measured excessive partial wake-lock session, and a rate of such complaints is not the Android vitals quality threshold.

## Three separate measurements

Google's [excessive partial wake locks documentation](https://developer.android.com/google/play/vitals/excessive-wakelock), updated December 1, 2026, describes cumulative duration of eligible partial wake locks in a 24-hour period. Two hours or more is the excessive condition; only background or foreground-service usage is counted, with exemptions for specified audio, location and user-initiated JobScheduler APIs. More than 5% of sessions in a 28-day window can adversely affect Play visibility. The owner can inspect measured sessions, durations and wake-lock names in Play Console. A public review cannot establish a wake-lock name or exemption.

The distinct [excessive wakeup rate metric](https://developers.google.com/play/developer/reporting/reference/rest/v1beta1/vitals.excessivewakeuprate/query) measures the fraction of distinct users with over ten wakeups per hour, not cumulative wake-lock duration. Its daily aggregation uses Los Angeles dates and its 28-day rolling rate is user-weighted. The API's distinct-user counts are rounded; adding daily rows can count the same user repeatedly. Access requires authorization for the app's developer reporting data. Do not use this metric as a substitute for the excessive partial wake-lock dashboard.

A public review sample counts the returned written observations, not app sessions or unique active users. Use it to discover situations worth reproducing, such as idle drain after sync, charging heat, or a foreground media session. Do not diagnose the root cause from the wording alone.

## Synthetic example, not real app metrics

Consider a fully resolved illustrative 28-day telemetry cohort with 1,000 sessions, all comparable:

| Session class | Number |
|---|---:|
| Qualifying non-exempt duration at least two hours | 60 |
| All other sessions | 940 |
| Total | 1,000 |

That is 6%, above the documented 5% visibility threshold. Suppose a separate public review snapshot contains 80 written reviews, of which 12 mention battery drain. The complaint share in that snapshot is 15%. A second snapshot with 4 complaints among 40 returned reviews is 10%, but neither figure measures the session rate. A separate day of wakeup data could have 40 out of 500 measured distinct users above ten wakeups per hour, or 8%; this is a different event and denominator.

Do not average these percentages. Do not interpret a lower review share as proof that the wake-lock threshold was cleared. The sample size, sort, language, version coverage and calendar window may have changed. Where telemetry is missing, write unknown, not zero.

## Practical review worksheet

The [TubeText Google Play Reviews Scraper](https://apify.com/tubetext/google-play-reviews-ai) documents Android app identifiers and review collection controls such as `maxReviewsPerApp`, `sort`, `startDate`, `starRatings`, `country` and `language` in its [input schema](https://apify.com/tubetext/google-play-reviews-ai/input-schema). Its [output schema](https://apify.com/tubetext/google-play-reviews-ai/output-schema) identifies review rows and fields such as `appId`, `text`, `rating`, `date` and `appVersion`. Keep returned rows, unknown versions and review selection settings. Optional AI insights are approximate, so check the underlying text before quoting theme counts. Public reviews do not include private vital-session logs.

For each reported issue, preserve the review's app/version when present, observed battery description, date, language/sort cohort and reproducible condition if the reviewer actually specifies it. Then use the app owner's authorized Android vitals dashboard to inspect the separate measurement, its time window and wake-lock tags. Test a representative app state on the affected device family before assigning a cause or treating a fix as complete.

Static example only. No Actor run, developer account access, device trace, telemetry query or live review collection occurred.
