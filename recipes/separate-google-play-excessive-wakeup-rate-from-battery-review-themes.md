# Separate Google Play excessive wakeup rate from battery-drain reviews

A burst of reviews about battery drain is a useful symptom, not a measurement of how often an app wakes a device. Keep public complaint counts and authorized app-health telemetry in separate columns.

## Verify the metric, not just the keyword

The [Play Console help](https://support.google.com/googleplay/android-developer/answer/9844486?hl=en) describes excessive wake-ups in terms of AlarmManager wakeup alarms, including `ELAPSED_REALTIME_WAKEUP` and `RTC_WAKEUP`, recorded off the charger. The impacted-session measure counts battery sessions exceeding ten wakeups per hour, normalized to time on battery.

The [Play Developer Reporting API metric set](https://developers.google.com/play/developer/reporting/reference/rest/v1beta1/vitals.excessivewakeuprate) exposes `excessiveWakeupRate` with a distinct-user denominator for each aggregation period, as well as `distinctUsers` and 7- and 28-day user-weighted rolling rates. Daily aggregation uses Pacific time. The API includes users whose app did work, even when that work was not in the foreground.

Do not replace one denominator with the other or infer the number of affected users from an approximate Console session count. Keep the source, aggregation, period, dimensions and denominator with the value. Avoid treating missing or suppressed data as zero. Wakeup frequency is different from partial wake-lock duration or the percentage of battery charge consumed.

## Synthetic two-day example

Suppose the following is an authorized, hypothetical API export whose published percentages are expressed as fractions in calculations. Public review samples are separately collected with matching country/language and sampling scope.

| Pacific calendar day | API distinct users | API excessive wakeup rate | Implied affected user-days | Battery complaint rows / sampled review rows |
| --- | ---: | ---: | ---: | ---: |
| Day 1 | 1,000 | 6% | 60 | 10 / 100 |
| Day 2 | 3,000 | 2% | 60 | 15 / 100 |

The two-day user-day-weighted rate is `(60 + 60) / (1000 + 3000) = 3%`, not the simple mean of 6% and 2% (= 4%). These are 120 implied affected user-days, **not** necessarily 120 different people. In real reports, rounded rates and approximate denominators can also produce non-integer estimates. Do not claim this two-day calculation is Google's seven-day metric.

Meanwhile the review sample's battery theme goes from 10% to 15%. The complaint count and observed sample share increased, while the hypothetical API rate fell. Neither series invalidates the other: the review may reflect different issues, users, device conditions, software versions or delayed feedback. The review count cannot be divided by the number of users in the API to obtain an excessive-wakeup rate.

For a boundary check on a hypothetical session with two hours on battery, 20 qualifying wakeups yield exactly 10 per hour, whereas 21 yield 10.5. Only the latter exceeds ten. A zero-hour observation cannot be classified by this calculation. This arithmetic illustrates the threshold; it does not reproduce Google's telemetry pipeline.

## Release triage checklist

- Save the public review retrieval window, package ID, chosen language/country, sort, star filters, result cap, and review dates. Label a one- or two-star-only sample explicitly.
- Match the owner's authorized [API query dimensions](https://developers.google.com/play/developer/reporting/reference/rest/v1beta1/vitals.excessivewakeuprate/query), such as version code and device model, where available. A public review version string is not the internal version code; use an independently verified release mapping, and leave unknowns unknown.
- Compare day-level data only after aligning Pacific calendar days. Restrict weighted calculations to matched aggregation scope; do not add overlapping device/version cohorts as if their users were disjoint.
- Use the [Android developer troubleshooting guide](https://developer.android.com/topic/performance/issues/wakeup) to investigate alarm scheduling if the owner's telemetry supports it. Check the user-facing purpose of alarms before changing background behavior; removing needed reminders can create a new problem.
- A competitor's public reviews can surface plausible battery themes, but do not provide their private vitals or establish an alarm-related root cause.

[TubeText Google Play Reviews](https://apify.com/tubetext/google-play-reviews-ai) documents public Google Play review rows, text, rating, date, version and developer reply, plus optional AI theme summaries. Use matched sampling and keep the app summary and insight rows out of the review-row denominator. It does not provide private Android vitals, battery telemetry, alarm-level traces, or verified per-user links to those data. For a text-only review comparison, disable optional AI insights unless needed and check the Actor's current pricing before a live request.

All example data and arithmetic are synthetic. No Actor, private vitals API, device or paid run was performed.
