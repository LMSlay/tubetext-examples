# Separate new Steam reviews from edits to old reviews

A review that appears in today's export might have been written last month. If an older review changes its text or recommendation after a patch, keep that change separate from today's newly written reviews.

## Compare like-for-like snapshots

Save the app ID, export time in UTC, language, review filters, sort order and sample size with each export. If your source provides a stable review identifier or verified review URL, match on that within the app. Do not use the review text, author display name or row position as identity. No stable identity means no reliable edit count.

| Fictional observation | Count it as |
| --- | --- |
| R1 was written on Nov 3 and appears in both snapshots. The reviewer changes “crashes on launch” to “launch fixed.” | An observed text change to an older review. |
| R2 has a verified creation date in the reporting period and is in the new snapshot. | A new review in that period, within your sampled data. |
| R3 was written before the period and appears only in the new snapshot. | An older review newly visible to this sample; not a new review. |
| R4 is no longer in a capped or differently filtered view. | Missing from the sample; not a confirmed deletion. |

When comparing two saved snapshots, you know a change occurred between the observed copies, not necessarily when the author edited it. Use a trustworthy separate update timestamp only if your source provides one. Compare text and recommendation independently of helpful votes, playtime and developer replies; those can change without the reviewer editing their text.

[TubeText’s Steam Reviews output schema](https://apify.com/tubetext/steam-reviews-scraper/output-schema) documents review date as `createdAt`, not an edit history. Do not promise edit-level matching from that field or assume a stable ID or update timestamp from the public schema. If your saved export lacks the required fields, use it only for creation-date cohorts and manual review of known cases; an independent, authorized source with stable identifiers is needed for edit tracking.

This uses fictional rows, not an Actor run or a measurement of a particular game.
