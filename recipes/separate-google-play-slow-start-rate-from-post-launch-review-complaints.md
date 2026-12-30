# Separate Google Play slow-start rate from post-launch loading complaints

Users might say that an app "takes forever to open" even when the first screen appears quickly. A launch metric can improve while the feed, account or main action still takes too long. Use reviews to identify the experience and authorized app telemetry to measure it, not one in place of the other.

## Which stopwatch is being measured?

The [Android vitals startup reference](https://developer.android.com/google/play/vitals/launch-time), updated November 13, 2026, defines excessive startup time using time to initial display (TTID): cold ≥5 s, warm ≥2 s and hot ≥1.5 s. TTID measures first rendered UI. The [Android performance guide](https://developer.android.com/topic/performance/issues/launch-time) separately explains time to full display (TTFD), which includes loading necessary for the app to be usable. The app must signal readiness using `reportFullyDrawn` at the correct time; a missing readiness signal isn't a value of zero, and a signal before the initial frame can produce an apparently equal TTID and TTFD.

Do not apply the TTID thresholds to the time until a feed finishes populating. A slow post-frame load may be real even if the TTID threshold is not exceeded. Conversely, a time-to-first-frame problem needs a different trace than a login loop or a post-launch network timeout.

## Keep the denominator and start type

For an account with appropriate Google Play permission, the [SlowStartRateMetricSet](https://developers.google.com/play/developer/reporting/reference/rest/v1beta1/vitals.slowstartrate?hl=en) identifies `startType` (COLD, WARM, HOT) as a required dimension. The [query reference](https://developers.google.com/play/developer/reporting/reference/rest/v1beta1/vitals.slowstartrate/query?hl=en) describes the rate on a 0–1 scale, daily aggregation on Pacific calendar dates and rounded distinct-user counts. Compare the same start type, app version code, date window, device cohort and any country filters. Verify data freshness. One user can occur in more than one group; adding rounded user counts from different start types or days cannot establish the number of unique affected people. Rolling averages have their own weighting.

The authorized Play data also has coverage limits. [Play Console's Android vitals help](https://support.google.com/googleplay/android-developer/answer/9844486) notes that not all device/app installations are represented, including uncertified devices and versions installed outside Play. Public review samples have different selection and date semantics.

## Invented worksheet (not a live app test)

Assume the owner has the following same-day, same-version, same-country reporting rows. These are illustrative reported counts, not exact individual records.

| Start type | Normalization count (rounded) | slowStartRate | Display |
|---|---:|---:|---:|
| COLD | 1,000 | 0.12 | 12% |
| WARM | 500 | 0.02 | 2% |
| HOT | 250 | 0.02 | 2% |

The cold-row product 1,000 × 0.12 = approximately 120 affected users within that group (not an exact count). Do not add up the three rows to calculate a unique-user slow-start rate.

In a separate 60-review public text sample, six mention delay opening or loading: three describe a blank first screen, two say the screen appears but content never loads, and one has no stage details. That is 6/60 = 10% of sampled written reviews, not a 10% affected-user rate. Review descriptions are hypotheses, not directly matched device traces.

A few synthetic traces from the owner's controlled QA could illustrate the distinction:

| Trace | State | TTID | TTFD | Interpretation |
|---|---|---:|---:|---|
| A | cold | 2.5 s | 9.0 s | below first-frame threshold; 6.5 s after first frame to readiness |
| B | cold | 5.2 s | 6.0 s | first-frame threshold exceeded |
| C | warm | 2.1 s | 2.8 s | warm threshold exceeded |
| D | hot | 1.0 s | not reported | first-frame measure below threshold; readiness unknown |

Only B and C exceed those first-frame thresholds in this toy sample; do not convert 2/4 into the Play metric, which has different coverage and counting rules. Record launch route, actual build ID, device configuration and network conditions for each controlled trace. Separately reproduce the complaint's post-frame journey and distinguish readiness failure from a user action taken after the app was already usable.

## Where TubeText fits

The [TubeText Google Play Reviews API](https://apify.com/tubetext/google-play-reviews-ai) documents public Android review text, date, rating, app version when available, helpful votes and developer responses, with country/language filters and an optional AI summary. A capped review sample can help route a first-screen complaint, a post-frame loading complaint or an ambiguous symptom to different QA queues. Preserve the raw text and the known version; keep unknown versions unknown instead of deriving build codes from a review's date.

It does not supply the owner's private Android vitals, measured TTID/TTFD, startup-state trace or installation/user denominator. Read the authorized data separately; for competitor apps, leave those fields unavailable. Do not present AI theme shares as measured failure rates or claim a fix from fewer reviews alone. [Check Actor pricing](https://apify.com/tubetext/google-play-reviews-ai/pricing) before a run. This is a static explanatory fixture, not a live Actor run, device test or validated app repair.

Sources checked December 30, 2026.
