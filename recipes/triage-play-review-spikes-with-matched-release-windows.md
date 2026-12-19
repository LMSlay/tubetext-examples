# Triage Play review spikes with matched release windows

A jump in error reports is useful only if the comparison makes sense. Count the symptom and the full retrieved review sample in two comparable windows. Keep the same app, store, country/language selection and extraction rules, and make the version-known subset visible. This is a rate among sampled reviews, not a failure rate among users.

| Synthetic before/after snapshot | Decision |
| --- | --- |
| Blank-screen mentions rose from 6/100 to 12/250. | The count doubled, but the sample share fell from 6% to 4.8%. Do not announce a relative spike. |
| Of 50 reviews identified as version 7.2, 8 mention the symptom. Of 60 identified as version 7.1, 2 mention it in the same window. | Investigate the version-associated signal, then check rollout and crash/device evidence. |
| 40 of 100 reviews have no app version. | Keep them in a separate bucket. Do not assign them to the latest release by date. |
| The current snapshot stops at 500 before the time boundary. | Mark it incomplete; don't present the window totals as exhaustive. |
| The same review was edited after release without a known new occurrence. | Keep the latest text and source identity if the native ID is available; don't count an edit as a second incident. |

For a report, include the symptom wording, date windows, numerator/denominator, version coverage, and what remains to verify. If a native review ID is unavailable, keep provenance and flag the uncertainty; don't manufacture one from review text. Fix confirmation needs independent runtime or support evidence, not simply fewer reviews.

See [Google Play Console review analysis](https://support.google.com/googleplay/android-developer/answer/138230) for publisher-side evidence. Optus describes a recurring use of review tags and squad routing in a [vendor-hosted case](https://appfollow.io/blog/optus-boosts-reply-rate-from-60-to-90-and-saves-hours-of-work-with-auto-tags-in-appfollow); the case is not a controlled comparison or Play-only evidence.

[TubeText's reviews input schema](https://apify.com/tubetext/google-play-reviews-ai/input-schema) documents public review collection and scope controls. This is a separate analyst checklist, not a claim that the Actor proves incident prevalence, identifies the rollout cohort, or provides native continuation. No live data or paid run was used for these examples.
