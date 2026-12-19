# Separate edited app reviews from new reviews in a triage report

A recent public review can be an edit, not a new reviewer. A [public App Store review workflow report](https://github.com/anthropics/claude-code/issues/113936) describes delayed visibility and difficulty recovering the prior text after an edit. It does not tell us the store's internal moderation state. For authorized apps, [Google Play's Reply to Reviews API](https://developers.google.com/android-publisher/reply-to-reviews) also explicitly limits retrieval to reviews created or modified within the last week. Finishing pagination is not a full historical archive.

Keep two timestamps separate: the store's modification timestamp when available and the time your job first observed the public row. Record app, store, storefront, filters and whether the fetch completed. Use a native review ID only when the source actually returns one; neither reviewer name nor matching text is a reliable substitute.

| Observations in successive snapshots | Safe triage result |
| --- | --- |
| Existing review ID, revised text | One known review with a new observed revision; retain both snapshots |
| Previously unseen ID, no verified creation time | First seen, not necessarily newly posted |
| Previously seen ID, absent after a partial fetch | Not observed in this run; no deletion or moderation conclusion |
| No trustworthy ID | Keep an unmatched observation; do not count it as a confirmed unique reviewer |
| Completed limited-window fetch | Report the actual window and filters, not all-time coverage |

Report new observations, confirmed edits and unavailable records separately. Compare the same app/storefront and collection rules across reporting periods. If the pipeline needs to catch edits, test an edited old review before relying on a new-post-only shortcut.

[TubeText's public reviews export](https://apify.com/tubetext/google-play-reviews-ai/input-schema) documents a mode for reviews posted since the prior run. This guide does not verify that this mode catches edits, exposes stable IDs for every store, replaces the authorized Google Play API, or provides access to private moderation. The table uses synthetic cases; no Actor or store account was used.
