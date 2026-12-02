# Separate edited Google Play reviews from newly observed reviews

A row can change between two exports without a new review arriving. Compare at the review level before reporting a daily total. For your own app, the [Google Play Developer API](https://developers.google.com/android-publisher/api-ref/rest/v3/reviews) documents a `reviewId` and separate timestamps for the user comment and developer reply. [Google's reply guide](https://developers.google.com/android-publisher/reply-to-reviews) explains that the user comment's `lastModified` reflects the latest submission, so it is not a reliable creation date.

| Fictional observation | Count it as |
| --- | --- |
| The same ID changes from two to four stars | An edit to a known review |
| The same user comment now has a developer reply | A new reply, not a new review |
| An ID appears for the first time in a capped export | Newly observed; creation time still unknown |
| A previously seen ID drops out of the capped export | Not observed this time, not proof of deletion |

Match by store, app and stable source review ID when the export provides one; keep observation date and source filters next to the record. Preserve the original text separately if your report also uses a translation. Do not match on review text, display name or date alone. If an export lacks a stable ID, report snapshot counts, not ID-level changes.

For a competitor snapshot, [TubeText Google Play Reviews + AI Insights](https://apify.com/tubetext/google-play-reviews-ai/output-schema) documents review text, stars and visible Google Play replies. Inspect what your export actually includes before assuming it carries the developer API's review ID or separate modification timestamps. Here's how to [compare samples when an export hits a cap](compare-capped-google-play-review-samples.md). The table is fictional; no live reviews or Actor runs were checked.
