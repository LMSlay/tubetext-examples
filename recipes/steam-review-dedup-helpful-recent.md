# Deduplicate helpful and recent Steam reviews before indexing

A review can show up in both a Helpful sample and a Recent sample. If you index both copies, the same review can appear twice in search results and make one complaint look like two independent reports.

## Keep one row and keep both reasons it was picked

1. For a single Steam app ID, collect the two samples with matching language, recommendation, purchase, and off-topic filters. Record each sort, capture time and, for Helpful, its effective day range when available. Steam's current [GetAppReviews documentation](https://partner.steamgames.com/doc/webapi/IUserReviewsService#GetAppReviews) says the Helpful sort can widen its day range, while Recent is a separate sort. The [migration notes](https://partner.steamgames.com/doc/webapi/IUserReviewsService#migrating) mark the old Store endpoint deprecated.
2. Merge by the app ID and Steam's `recommendationid`. Preserve the exact ID as a string in your index; Steam documents it as an unsigned 64-bit field. Do not substitute the author's ID or the review text. Two distinct reviews can have identical text. If the same ID has differing text, compare `timestamp_updated` and keep the revision information.
3. Keep each review's selection labels and sample ranks independently. If an input hasn't supplied a stable ID, report it as unmatched rather than silently guessing or declaring the dataset deduplicated.

For example, five Helpful rows and five Recent rows with two shared IDs give **eight unique reviews**, not ten. A review ranked 2nd in Helpful and 4th in Recent becomes one searchable record labeled with both ranks. If you cap the output at 200 unique reviews, apply that cap after the merge. If you want to fill a shortfall, keep fetching only within an explicit page budget; do not assume 200 qualifying reviews exist.

This merged set is useful for finding examples. Its complaint counts aren't estimates for all players or all Steam reviews: each source is a ranked slice, not a random sample.

## Check the export before batching

TubeText maintains a [Steam Reviews Scraper](https://apify.com/tubetext/steam-reviews-scraper) with separate most helpful and most recent sorts and exported review text, language, recommendation, creation time and hours played. Its public sample doesn't establish that it exports Steam's exact `recommendationid` or `timestamp_updated`. Check your actual export for both before using it for exact identity and revision handling. The eight-review example above is synthetic; no Actor or Steam data request was run for it.
