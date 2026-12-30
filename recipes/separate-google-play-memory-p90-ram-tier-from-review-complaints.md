# Google Play February 2027 memory thresholds: review complaints are not P90 measurements

An app team sees a new cluster of public reviews saying the app freezes when returning from another screen. Before calling that a memory-requirement problem, compare the authorized Android vitals metrics for the affected RAM tier and app state. Review text alone cannot measure memory.

## Which threshold applies?

Google's [December 9, 2026 announcement](https://support.google.com/googleplay/android-developer/answer/19029379) says that the upcoming product requirements can affect Play distribution starting February 15, 2027. The [memory-specific preview](https://support.google.com/googleplay/android-developer/answer/18852573) describes the daily 90th-percentile (P90) measurements evaluated over a moving seven-day window. It separates anonymous RSS plus swap from bitmap memory, and uses different thresholds for apps and games. This is not the same as a count of complaints or a single average of memory usage.

For an ordinary app on an example Android 16 phone with 4,096 MB of total available RAM, the preview puts the device in the 4 GB tier (3,200 to less than 4,800 MB). The anonymous RSS plus swap thresholds for foreground and background are 2 GB and 1 GB respectively. A game in that same tier has different limits. Use binary units in the report, as specified in the [Android vitals threshold overview](https://developer.android.com/google/play/vitals). The advertised RAM on a device's product box is not necessarily the usable total used for this tier.

## A fictional seven-day diagnosis

All numbers below are invented. P90 is supplied by an imaginary authorized owner-side report; it has not been derived from ratings or from a few device samples. The columns share the same app, version, phone form factor, OS, tier and dates. Values are in MiB, using the binary threshold conversion.

| Day | Foreground P90 | Background P90 |
|---|---:|---:|
| 1 | 1810 | 1050 |
| 2 | 1790 | 1100 |
| 3 | 1850 | 1070 |
| 4 | 1800 | 980 |
| 5 | 1820 | 1080 |
| 6 | 1840 | 1120 |
| 7 | 1810 | 1010 |

- Foreground: none of the seven observations exceeds 2,048 MiB.
- Background: five observations exceed 1,024 MiB; mean of the seven daily P90 values is about 1,058.6 MiB. This mean is descriptive only. It is neither the pooled underlying P90 nor a reconstruction of Play's enforcement decision.
- If there are 12 freeze-related mentions among 200 sampled written reviews, their observed sample proportion is 6%. It does not mean 6% of users exceeded a memory threshold, and it must not be substituted for any of the daily measurements.

## A practical triage handoff

1. Save the actual review sample scope and the wording that identifies the return-from-background symptom; mark unsupported device or version claims unknown.
2. Independently obtain the owner-authorized memory report for the same release. Select the correct RAM tier from total usable RAM, app-versus-game classification, state, metric and Android range. A bitmap-specific measurement must be compared to its own limit, not the anonymous RSS plus swap limit.
3. Compare the recorded values against the latest official memory guidance. The preview's FAQ and other official overview pages can differ in their Android-version descriptions; use the current Console scope and current requirements when making an actual decision. Do not interpret unavailable observations as zeros.
4. Investigate engineering evidence and repeat the same-scope measurements after a fix. Check the actual Console status and any official notice before inferring enforcement. A complaint cluster, hypothetical threshold flag or single day's value does not establish a violation or lost acquisition.

[TubeText's Google Play reviews tool](https://apify.com/tubetext/google-play-reviews-ai) documents public Android review fields and an optional AI feedback report; [its input schema](https://apify.com/tubetext/google-play-reviews-ai/input-schema) exposes date, country, language and rating filters. Treat these only as qualitative evidence of reported symptoms from the returned sample. It does not access private memory telemetry, identify the measured device cohort from review wording, determine eligibility for Play distribution, or verify a memory fix. No iOS collection claim is made here.

This is an illustrative static checklist, not an actual Play Console, Actor, or app test.
