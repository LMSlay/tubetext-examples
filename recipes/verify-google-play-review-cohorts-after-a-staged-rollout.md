# Compare Google Play reviews after a staged rollout without mistaking them for crash rates

A new version may look worse in reviews while it has reached only a fraction of users. [Google Play's rollout documentation](https://support.google.com/googleplay/android-developer/answer/6346149) describes gradual distribution and country targeting. A review posted after release is not proof that the reviewer was on the new version.

## Build comparable review groups

1. Record the app, rollout dates and known country scope. Use the same collection filters for both versions: language, countries when known, rating filter, collection window, sorting and row limit. Keep the time zone and export timestamp.
2. Group rows by a **recorded app version**. Keep unknown versions separate. Use the review's date, not a developer reply date, and exclude metadata, summary and error rows. If comparing repeat exports, deduplicate only when you have a reliable review identifier; if you don't, avoid pooling overlapping exports and note the limitation.
3. Apply one issue definition to both groups, such as “app closes immediately after opening the new settings screen.” Include the numerator, denominator and version-unknown count. Report no usable reviews as unavailable, not zero incidence.
4. Check what could explain the difference: small samples, different locale selection, late arrivals, edits, or a cap that returned only the newest reviews. Review representative comments before calling two reports the same bug.

| Fictional sample | Matching issue | Selected reviews | Share in that sample |
| --- | ---: | ---: | ---: |
| Version 4.2 | 8 | 200 | 4% |
| Version 4.3 | 3 | 30 | 10% |
| Version not recorded | 2 | 12 | Report separately |

The 10% is not the share of 4.3 users who crashed. For an app you manage, check version-specific crash or ANR data in [Android vitals](https://support.google.com/googleplay/android-developer/answer/9844486) and confirm a reproducible symptom. Treat the review comparison as a lead for investigation, not a standalone reason to halt or expand rollout.

[TubeText's App Store and Google Play reviews Actor schema](https://apify.com/tubetext/google-play-reviews-ai/output-schema) lists review rows with nullable app version, review date and developer reply date. For a controlled export, check [the input options](https://apify.com/tubetext/google-play-reviews-ai/input-schema), including whether a run returns only unseen reviews; a prior collection can mean a new-only export isn't comparable. This example uses fictional data and does not claim access to private install counts, device telemetry, or a live Actor run.
