# Audit an App Store rating reset without losing older review evidence

If the App Store overview rating disappears after a release but the written reviews are still visible, first check for Apple's recent-reset message on the public product page. If you manage the app, check the reset date in **App Store Connect → Distribution → Ratings and Reviews**. A sudden change in rating or count alone does not establish that a competitor reset it.

Apple allows a developer to reset the overview rating when releasing a new version. The reset takes effect across storefront countries for the selected platform, not across every platform version of a universal app. The written reviews are not reset, and the overview rating reappears when there are enough new ratings. [Apple's reset documentation](https://developer.apple.com/help/app-store-connect/monitor-ratings-and-reviews/reset-an-app-overview-rating/) · [Apple's territory-specific rating explanation](https://developer.apple.com/app-store/ratings-and-reviews/)

## Worked example (fictional)

| Observation | How to record it |
| --- | --- |
| U.S. iOS page shows a recent-reset message on the release day | Record platform, storefront, version/date where known, capture time, message and displayed rating/count if present. If the rating isn't shown, leave it blank, not zero. |
| Older written reviews still mention an upload error | Keep them for historical evidence. Label them pre-release by date; do not assign a software version unless the source supplies it. |
| New written reviews mention the same symptom | Compare matched written-review cohorts and inspect the text. A same-word complaint doesn't prove the same bug or its prevalence among all users. |

A rating reset is a break in the overview-rating series, not a reason to drop old complaints. Document any change in sort, sample size or storefront before comparing written-review counts. For reviews your team owns, use App Store Connect for the exact reset date; for a public competitor audit, don't infer that date from an apparent step change.

[TubeText's public review export](https://apify.com/tubetext/google-play-reviews-ai) can provide a written-review sample, not a competitor's App Store Connect reset record. See the [displayed rating versus review sample guide](app-store-rating-vs-written-review-sample.md) for denominators. This example does not use a real store, access a private account or run an Actor.
