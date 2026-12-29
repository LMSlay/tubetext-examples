# Interpret Apple phased release separately from review version share

If only a small fraction of eligible automatic-update users are scheduled to receive a new version, you can still see many reviews for that version. Conversely, a new version can have very few public reviews even after the rollout finishes.

## Three different cohorts

Apple's [phased release documentation](https://developer.apple.com/help/app-store-connect/update-your-app/release-a-version-update-in-phases/) describes a seven-day progression for randomly selected, eligible devices with automatic updates enabled: 1%, 2%, 5%, 10%, 20%, 50%, then 100%. People can also obtain the update manually during the phased release. The setting can be paused, so elapsed calendar days do not always equal the current phase.

Keep these three records separate:

1. Actual release state and scheduled percentage of the applicable automatic-update cohort.
2. Verified running builds, installations or unique active users from an authorized internal source, with a clear unit and observation window.
3. A deduplicated sample of visible written reviews, with version, locale/storefront, date, export limits and unknown versions recorded.

## Synthetic example

Assume a day-three phase with 10,000 eligible automatic-update users. The schedule corresponds to 500 (5% × 10,000) users in that hypothetical cohort. It is not proof of 500 completed installations.

Now suppose the public review sample of 100 rows contains:

| Review version | Rows | Reports of a login issue |
|---|---:|---:|
| Old version 4.0 | 70 | 7 |
| New version 4.1 | 20 | 5 |
| Version unknown | 10 | 2 |

The new version has 20% of the sample, or 20/90 ≈ 22.22% of the version-identified rows. Neither figure is the adoption rate. In this example 5/20 = 25% of observed new-version reviews mention a login issue versus 7/70 = 10% of old-version reviews. The two unknown-version reports must remain separate. This comparison is a signal for QA, not the affected share of users or the causal effect of a release. Review visibility, self-selection, timing and sample depth can change the result.

Assume a separately authorized internal report later shows 400 unique active new-version users and 9,600 active old-version users, with nonoverlapping cohorts and matching date and platform scope. The measured active-version proportion would then be 400/10,000 = 4%. This is yet another measure, not a review proportion or the automatic-update schedule.

## Use the evidence for a release decision

Check the actual phase and whether a pause is active, then compare equal-version and equal-scope review cohorts. For a login complaint, ask the team to reproduce it on the affected build, record device/OS and authentication path where known, and compare to appropriately scoped internal telemetry. Do not infer a completed install or a fixed regression from the scheduled percentage or from absent reviews.

[TubeText App Reviews API](https://apify.com/tubetext/google-play-reviews-ai/input-schema) documents App Store and Google Play inputs, capped public review collection, and [output fields](https://apify.com/tubetext/google-play-reviews-ai/output-schema) including version and review text where returned. Verify support and visibility for the specific storefront; do not infer a complete lifetime census. The public review export does not establish access to App Store Connect phased-state controls, device adoption or internal telemetry. This example is synthetic only, with no live Actor test or production change.

Sources checked 2026-12-29:
- [Apple Developer: release a version update in phases](https://developer.apple.com/help/app-store-connect/update-your-app/release-a-version-update-in-phases/)
- [Apple App Store Connect API: PhasedReleaseState](https://developer.apple.com/documentation/appstoreconnectapi/phasedreleasestate)
