# Triage Google Play crash reviews against the right Android vitals cohort

If several public reviews say “crashes on launch,” that tells you what to try reproducing. It doesn’t tell you how often all users crash. For an app you manage, look up the affected build in Android vitals before deciding whether a release is improving.

## A fictional release check

Suppose a public review sample contains four launch-crash mentions that actually name release 2.1. Another three say only “after updating.” Keep those three as **version unknown** rather than assigning them to 2.1 by review date. Confirm which internal version code corresponds to 2.1 in your release records; this example uses 210.

| Android vitals cohort | Earlier day | Later day |
| --- | ---: | ---: |
| All versions | 0.90% | 0.70% |
| Version code 210 | 1.10% | 1.60% |

These invented rates can move in opposite directions because they cover different populations. The green overall trend is not evidence that build 210 improved. Compare like-for-like time windows, inspect the volume and device/Android subdivisions where available, then use your owner-side crash reports to check whether a specific issue matches the launch symptom. The example does not establish a root cause, an actual release regression or a threshold breach.

- Keep the **public evidence** (sample size, selected dates/language, mentions, review links, known app version) separate from the **owner telemetry** (user-perceived crash rate and its user denominator, version code and period). Never divide public mentions by Android vitals users or match individual reviewers to telemetry.
- Check which measure you're viewing: Google documents user-perceived crash rate as the share of distinct users in the reporting period who experienced at least one crash while actively using the app. It is not a count of error reports or a share of sessions.
- For an app you do not manage, label telemetry **not available**. A [public Google Play review sample](https://apify.com/tubetext/google-play-reviews-ai) can surface symptom wording for qualitative comparison, not competitor crash rates, private stack traces, or a complete incident count. Check the Actor’s Pricing tab if collecting a new sample; no Actor or owner report was run here.

Sources: [Google Play Console: Android vitals](https://support.google.com/googleplay/android-developer/answer/9844486?hl=en), [Google Play Developer Reporting: crash-rate metric](https://developers.google.com/play/developer/reporting/reference/rest/v1beta1/vitals.crashrate), [Google Play Developer Reporting: error issues](https://developers.google.com/play/developer/reporting/reference/rest/v1alpha1/vitals.errors.issues).
