# A Reel's publish date is not when you saved it

When building a research queue from public Instagram Reel links, decide which date the queue needs. The date a creator published the Reel, the date your team added it, and the date an export processed it describe different events.

[TubeText's Reel output schema](https://apify.com/tubetext/instagram-reels-transcript/output-schema) defines `postedAt` as an optional publishing timestamp in UTC. It does not describe when someone saved or received a Reel. Store your own queue times separately; don't fill them from `postedAt`, profile order, or the export's run time.

## Fictional queue

| Reel | Published | Added to our shortlist | Exported |
| --- | --- | --- | --- |
| A | Nov 2, 10:00 UTC | Dec 4, 15:20 UTC | Dec 5, 08:00 UTC |
| B | Dec 3, 12:00 UTC | Unknown; imported from an undated list | Dec 5, 08:00 UTC |

“Newly added on Dec 4” includes A, even though it is not a new post. B should stay in an undated section for that question. If B first appears in this pipeline on Dec 5, you can record that as **first observed by this pipeline**, not as its original save time.

Use the Reel shortcode or a verified canonical public link to match repeated imports. Keep the earliest **known** shortlist event and log later retries separately. If two teams maintain separate shortlists, their add times can legitimately differ even when the public post is the same. Don't merge their queue histories into a single publication time.

Keep the scope to public links you're authorized to process. The export can help enrich those links with text, but it doesn't recover private bookmarks, direct messages, or historic save timestamps. For a digest of *newly published* Reels instead, use the [publication-date checklist](instagram-reels-monitoring-publication-date.md). No Actor or account was used for this fictional example.
