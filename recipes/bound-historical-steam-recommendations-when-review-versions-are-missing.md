# How to bound historical Steam recommendations when review versions are missing

A creation-date filter answers which currently returned reviews originated before a date. It does not rewind their recommendations to that date. This is particularly important when preparing a before/after patch report.

[Steamworks GetAppReviews](https://partner.steamgames.com/doc/webapi/IUserReviewsService#GetAppReviews) documents creation-date filtering, a unique review ID, the latest update date, and the returned recommendation. It does not document a historical version archive in that response. [Steam's review display rules](https://partner.steamgames.com/doc/store/reviews) even allow a post-release edit to remove the Early Access label. Keep the label as observed rather than using the current label to reconstruct an old cohort.

## A fictional cutoff report

Four reviews are visible today. Assume all IDs and date boundaries were verified:

| ID | Created (day) | Last updated (day) | Recommendation actually captured on day 10 | Recommendation returned on day 12 |
| --- | ---: | ---: | --- | --- |
| R1 | 1 | 11 | Negative | Positive |
| R2 | 2 | 2 | Positive | Positive |
| R3 | 3 | 12 | Negative | Positive |
| R4 | 11 | 11 | Not yet created | Positive |

For the three observed reviews created by day 10:

- A saved day-10 snapshot is **1/3 positive** (33.3%). This describes the captured sample.
- Filtering today's records by creation on or before day 10 produces **3/3 positive**. That is their current opinion, not the original score.
- Removing the two subsequently edited reviews yields **1/1 positive**, but only one of the original three remains. It isn't a corrected historical estimate.

### If the old snapshots were never saved

Sometimes the reviewer’s last-update timestamp and the current recommendation are the only evidence. Assume, solely for this example, that the three IDs really constituted the entire target cohort at day 10 and the update metadata reliably identifies all recommendation changes. R2 is unchanged; R1 and R3 are unknown at the cutoff. Under those assumptions, the possible number of positives is 1 to 3, so the historical share is in the range **1/3 to 3/3**, not a precise number. A midpoint would be an arbitrary guess. If all three were edited, the range would be 0 to 3.

If historical cohort membership itself is unknown (deleted reviews, changing filters, incomplete pagination or a capped sample), even that range cannot be extended to the original population. State the missing coverage explicitly.

## Build an auditable report

- For each authorized capture, save app ID, native review ID where available, creation/update timestamps, captured timestamp, recommendation and relevant query filters. Preserve the original observed copies.
- Select the last actually captured version up to the cutoff for each stable ID; identify stale captures and incomplete coverage separately. A capture can show what was observed, not necessarily every change before or after it.
- Report snapshot sample numerators and denominators. When evidence is missing, use a label such as “current recommendations from reviews created during this period.” For a known historical cohort with unresolved recommendations, report bounds and assumptions instead of imputing either opinion.
- Apply the same distinction to edited app reviews. Google Play's [publisher review retrieval guide](https://developers.google.com/android-publisher/reply-to-reviews) describes recently created/modified reviews and an older-review CSV for the owner's app, not an edit-version archive or a general competitor history.

The [TubeText Steam Reviews output schema](https://apify.com/tubetext/steam-reviews-scraper/output-schema) describes `createdAt`, `recommended` and other public review fields but does not document a stable native review ID, last-edit timestamp or historical versions. Verify your own saved authorized export before making such a report; do not retroactively generate missing snapshots. See [new reviews vs updates](steam-review-edits-vs-new-reviews.md), [release cohort checks](audit-steam-early-access-reviews-across-the-1-0-launch.md), and [score scope](steam-review-score-scope-checklist.md). All four rows and counts above are fictional, not a live Steam sample, AI inference or Actor test.
