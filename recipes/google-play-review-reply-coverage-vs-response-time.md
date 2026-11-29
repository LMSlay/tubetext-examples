# Google Play review replies: coverage is not response time

Use a public review export to answer “how many reviews in this sample show a developer reply?” Do not use one snapshot to claim when support first replied.

## Compare the same sample

- Pick one store, country, language, star filter, sort and date window. Keep the review cap and extraction date with the export; [a capped sample is not all reviews](compare-capped-google-play-review-samples.md).
- Keep actual review rows. Count those with nonempty developer reply text, divided by the number of reviews inspected. Do not count app summaries or AI insights as reviews. If apps have different-sized samples, report the numerator and denominator for each.
- Keep Apple App Store rows out of this comparison when using [TubeText's public export](https://apify.com/tubetext/google-play-reviews-ai). Its App Store reply field is empty by design. That is unavailable data, not a zero reply rate.

## Why the two dates are not a first-response timer

[Google's authorized publisher API](https://developers.google.com/android-publisher/reply-to-reviews) describes the user timestamp as the most recent submission and the developer reply timestamp as the current reply's edit time. A shopper can edit a review after the developer answered. The public [TubeText schema](https://apify.com/tubetext/google-play-reviews-ai/output-schema) exposes a review date and a reply date, but does not separately document original and edited timestamps or a stable review ID.

**Synthetic check:** Three Google Play rows contain two replies. One shows a review timestamp on Tuesday and a reply on Monday. Report **2 of 3** with visible replies; leave response time unverified. Do not clamp the negative difference to zero or treat the unreplied review as a zero-hour reply. Even a positive difference is not first-response evidence without the original review and first reply times.

For time-to-first-response on an app you manage, use a history you are authorized to collect, preserve the earliest observed review and reply events, and account for polling delay and still-unanswered reviews. Google's publisher API list is for your own app and covers reviews created or modified within the last week; it does not backfill a history of reply revisions. No live reviews were collected for this example.
