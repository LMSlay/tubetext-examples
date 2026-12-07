# A podcast episode's RSS date is not when your monitor first saw it

If a backfilled episode disappears from a “new since yesterday” job, check whether the job filters by the episode's publication date or by the first time it observed that episode. A feed migration and a corrected release date can change the visible list without creating new audio.

[RSS 2.0](https://www.rssboard.org/rss-specification#ltpubdategtSubelementOfLtitemgt) treats item `pubDate` as the publication date. A reader may choose to defer items dated in the future. [Apple's RSS guide](https://help.apple.com/itc/podcasts_connect/en.lproj/itcb54353390.html) describes release time separately from the episode GUID and asks publishers to keep the GUID stable when metadata changes.

## Fictional feed observed at 12:00 UTC on December 7

Assume a valid feed was successfully read yesterday; this is not a first-ever import.

| Episode GUID | Published time (UTC) | What the monitor observed | Safe queue action |
| --- | --- | --- | --- |
| A | Dec 1 09:00 | First seen today after a backfill | Newly observed but not newly published; process only if backfill is in scope |
| B | Dec 7 08:00 | Same GUID already transcribed before a date correction | Keep the existing output unless an actual audio update is separately verified |
| C | Dec 8 09:00 | First seen today with a future date | Hold for the intended release if the workflow excludes future episodes; don't assume subscribers already see it |
| D | Missing or unparsable | First seen today | Keep publication time unknown; don't silently substitute the scan time |

Store a stable show identifier and the case-sensitive GUID together. Keep raw publication text plus parsed UTC, first-seen time and latest-seen time separately. Reappearance after a failed feed fetch is not a new identity. For a feed URL migration, confirm which feed is the same show before merging its history; don't deduplicate different shows merely because they reuse a GUID string.

The [TubeText Podcast Transcript input](https://apify.com/tubetext/podcast-transcript/input-schema) accepts RSS or Apple Podcasts links, including an episode URL when you already know which episode to process. This example's first-seen ledger and eligibility rules are your own preflight; they aren't a documented Actor feature. The example is synthetic and no Actor ran.
