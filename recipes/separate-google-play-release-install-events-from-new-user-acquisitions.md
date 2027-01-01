# Separate Google Play release install events from new-user acquisitions

A new app release may generate more installation activity because existing users update. That does not necessarily mean the app acquired more users. Keep release adoption, acquisition and written review evidence in distinct columns when investigating changes in feedback.

## Match the reporting scope

The [Play Console release dashboard documentation](https://support.google.com/googleplay/android-developer/answer/7383463?hl=en) distinguishes installations of a selected release on devices that did not already have a previous version and updates from an earlier version. The former can include a reinstallation after removal; it is not a count of people discovering the app for the first time. The dashboard also distinguishes devices that have the release installed and have been online recently from cumulative installation activity.

According to the [app statistics definitions](https://support.google.com/googleplay/android-developer/answer/139628?hl=en), user acquisition is measured at user level, while device acquisition is measured at device level. A single person may have several devices. Acquisition can also include returning users and reactivation, depending on the metric. General app install events exclude preinstalls and reactivations; do not assume the similarly named release dashboard metric is identical.

When comparing releases, the release dashboard aligns graphs by elapsed time since each release started, uses a fixed timeline and has end rules tied to rollout milestones or a halt or newer rollout. Installation reporting uses Pacific Time. Compare the same elapsed observation window where available; do not interpret unavailable later days as zero.

## Fictional first-week comparison

Assume two successive releases with equally scoped, complete first-week owner reports. All counts below are invented. The first columns are release-level installation events, not deduplicated people.

| Metric | Release A | Release B |
| --- | ---: | ---: |
| New-install events for selected release | 1,000 | 500 |
| Update events from previous release | 4,000 | 9,500 |
| Total release install events | 5,000 | 10,000 |
| Separately reported first-time acquired users, app-level | 800 | 400 |
| Collected written reviews with explicit matching release | 50 | 50 |
| Reviews coded as reporting sign-in trouble | 10 | 15 |

Release B has twice the installation event count but 95% of its release events are updates, versus 80% for A. First-time app-level acquisitions in the same weeks fell from 800 to 400. The app-level acquisition numbers are an independent fictional report, not derived from the release table and not guaranteed to be attributable to the specific release.

In the collected written review samples, the share coded as sign-in trouble increased from 10/50 = 20% to 15/50 = 30%. Dividing those complaint counts by release install events (10/5,000 and 15/10,000) would misleadingly suggest a decline from 0.20% to 0.15%. Neither quotient is an incident rate: reviewers are not joined to individual install events or to all affected devices. Even the rise in sample complaint share does not establish that the new build caused more problems. Use separate authorized diagnostics and affected-user cohorts for that question.

If a release is halted before the full comparison window, compare only the overlapping valid elapsed period or label the result incomplete.

## Audit checklist

1. Record package ID, exact version code and release start for each cohort.
2. Distinguish the dashboard's release-specific timeline from app-wide statistics.
3. Match the elapsed comparison window, country and device filters as applicable.
4. Preserve the extraction time and Pacific Time date basis for installation data.
5. Keep existing-device updates separate from new-install events.
6. Treat reinstallations as distinct from evidence of first-time acquisition.
7. Keep device events, active installed devices and acquired people separate.
8. Separate first-time and returning acquisitions where the source supports it.
9. Do not infer release-level acquisition merely from app-wide data.
10. Use the reported version on each collected review; keep missing versions unknown.
11. Count distinct eligible review rows and the matching coded subset.
12. Preserve sample limits, language, sort and coverage for both cohort exports.
13. Do not treat a review-to-install-event ratio as affected-user incidence.
14. Use the actual owner-authorized diagnostics to investigate symptoms; missing data is not zero.

The [TubeText Google Play Reviews + AI Insights listing](https://apify.com/tubetext/google-play-reviews-ai) documents public review text, star rating, date and available app-version information. Its optional analysis can summarize a bounded recent review sample. It is not the app owner's Release Dashboard or a source of private install, update, first-time user or crash-rate telemetry. Use a separately authorized Play Console export for those numbers and verify mappings where version names or codes differ.

This is a static educational example. No Play Console was accessed, app release changed, review collection run or paid Actor execution performed.
