# Separate Google Play user-perceived low-memory-kill rate from unexpected-exit reviews

A player saying that a game suddenly closed, lost its place or restarted is useful evidence for investigating memory pressure. It does not establish that Android's low-memory killer (LMK) ended that process. A native crash, app bug, background process termination or ordinary restart may look similar to the player.

The [Play Developer Reporting API LMK metric set](https://developers.google.com/play/developer/reporting/reference/rest/v1beta1/vitals.lmkrate) uses a daily Pacific-time aggregation. `userPerceivedLmkRate` is a fraction of the daily distinct-user denominator: it counts those experiencing at least one LMK during active use (including an activity or foreground service). The API also provides 7- and 28-day user-weighted rolling rates. Its reported user count can be rounded; do not aggregate those counts as if they were exact unique individuals across dates or dimension groups. The resource requires app-specific read access.

[Android's LMK guidance](https://developer.android.com/topic/performance/issues/lmk) describes process termination under memory pressure. Background kills, user-perceived kills and memory usage measurements are different evidence. A public review provides neither the system exit reason nor the underlying memory measurements.

## A seven-day synthetic cohort

The following are fabricated exact daily values for one fixed app/version cohort so the arithmetic is reproducible. They are not API responses, review results, or a platform threshold.

| Days | Daily eligible users | Daily users with at least one active-use LMK | Daily LMK rate |
|---|---:|---:|---:|
| 1 | 100 | 10 | 10% |
| 2 | 900 | 18 | 2% |
| 3–7, each day | 200 | 2 | 1% |

For this hypothetical cohort the user-weighted rolling rate is `(10 + 18 + 5 × 2) / (100 + 900 + 5 × 200) = 1.9%`. The unweighted mean of the seven percentages is about 2.43%, not the same value. The 38 affected user-day observations are not necessarily 38 distinct people across the week, and not the number of process terminations.

If a public review sample separately contains 40 written reviews and six mention unexpected exits, its theme share is 15% of that sample. It cannot be compared numerically as an LMK rate. It carries no user-session denominator or proven exit reason, and one reviewer may describe multiple occurrences.

## Keep the two datasets separate

- For authorized app telemetry, use the API-reported rolling metric rather than manufacturing exact affected-user counts by multiplying rounded denominators. Match app, dates, `versionCode`, device model and RAM bucket where relevant; use the API's applicable aggregation and freshness, not a sum of overlapping slices.
- For public reviews, keep the query locale, collection time, review date, text and observed version if present. Classify unexpected exits, restarts and memory-related wording as hypotheses for testing, not confirmed LMKs. Keep unknown versions unknown, and do not join a review's date to a specific process death without evidence.
- Get authorized exit-reason evidence (for example the app's own Android process-exit diagnostics) before attributing a particular issue to LMK. Do not extrapolate competitor telemetry from review text.

[TubeText Google Play Reviews](https://apify.com/tubetext/google-play-reviews-ai) documents public review text, stars, date and app version where available, plus optional review-sample analysis. It is not an Android vitals or device-diagnostics connector. Use it for bounded public themes, then verify the technical cause through the app owner's authorized tools. No live Actor, account data, app/device test or paid AI was used in this arithmetic illustration.

Related: [memory percentile vs review complaints](separate-google-play-memory-p90-ram-tier-from-review-complaints.md) and [user-perceived ANR vs freeze reviews](separate-google-play-user-perceived-anr-from-freeze-review-counts.md).
