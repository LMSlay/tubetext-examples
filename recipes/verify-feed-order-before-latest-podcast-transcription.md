# Check feed order before transcribing the latest podcast episodes

“First two entries in the feed” and “latest two published episodes” can mean different things. If a feed lists older episodes first, keeping the first 200 entries and then sorting those entries won't recover a recent episode at position 201.

## Select episodes before running transcription

1. For a permitted public feed, inspect the first and last several items. Check the source's episode page if the feed appears to be truncated or stale. Treat that spot check as a warning, not proof of the feed's full order.
2. For a selector you control, use the publication date rather than the feed position. Read the permitted document to the end within an input-byte and parsing budget, then choose the newest N items with valid publication dates at or before the observation time. For a large feed you can keep only the best N candidates as you parse; the limit should constrain the retained results, not stop the parser after the first N encounters. Use stable episode IDs, not titles, to avoid recounting duplicates within the same feed.
3. Separate undated items from malformed or future dates. Don't invent dates or quietly rank by a modification timestamp. If the parser stopped early, the host supplied only a window, or an undated entry could matter, label the result as partial or uncertain, not as the latest across the complete archive.
4. Before launching a chargeable transcript job, compare the chosen episode titles and dates with the publisher's recent episodes. If a particular episode is required and feed coverage is uncertain, use its allowed direct episode URL rather than assuming a larger N will help.

| Synthetic input | Expected check |
| --- | --- |
| 250 dated items, oldest first versus newest first | The same two IDs are chosen if all entries are examined. |
| One newly published item at position 201 | A 200-entry prefix can't establish the latest result. |
| Missing, invalid, or future publication date | Don't treat it as an ordinary released episode with a known date. |
| Parser stops at a documented byte limit | Report only the most recent eligible items among entries read, with an explicit incomplete-coverage flag. |

In the [RSS specification](https://www.rssboard.org/rss-specification#hrelementsOfLtitemgt), an item's `pubDate` is optional. [JSON Feed](https://www.jsonfeed.org/version/1.1/) distinguishes `date_published` from `date_modified`. These are selection checks, not evidence of a bug in a particular transcript service.

The [TubeText Podcast Transcript RSS example](https://apify.com/tubetext/podcast-transcript/examples/podcast-rss-latest-episodes-to-text) is a copyable two-episode configuration. It is not a free execution or a guarantee of complete archive coverage; review the [current pricing](https://apify.com/tubetext/podcast-transcript/pricing) before running. These scenarios are synthetic. No live transcription or host compatibility test was performed.
