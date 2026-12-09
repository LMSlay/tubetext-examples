# An RSS episode is missing in Apple Podcasts: check the catalog before retranscribing

An item can be present in your published feed and absent from Apple Podcasts. First identify which layer failed: the host's feed, Apple's catalog, or the transcript itself.

1. **Host:** Find the intended item in the public RSS URL your host publishes. Keep its GUID, publication date and enclosure URL. If the item isn't in that feed, fix the host's publication settings first.
2. **Catalog:** If Apple Podcasts still doesn't show the item after 24 hours, Apple's checklist calls out an `itunes:block` tag and duplicate GUID or enclosure values. Check the show status and last refresh in Apple Podcasts Connect if you manage the show. Fix the cause at the host first; then use Refresh Feed if needed.
3. **Text:** After confirming the intended public episode and exact audio, look for an existing publisher transcript. A missing Apple listing doesn't prove the text is missing, and regenerating text won't fix catalog ingestion.

## Worked example (fictional)

| RSS item | GUID | Enclosure | Next check |
| --- | --- | --- | --- |
| Episode 12 | demo-12 | episode-12.mp3 | Existing public catalog entry is the control |
| Episode 13 | demo-12 | episode-13.mp3 | Compare both GUIDs; repair the accidental collision at the host, without changing the established Episode 12 identity |
| Episode 14 | demo-14 | episode-14.mp3 | If it carries `itunes:block`, ask the publisher whether the omission is intentional |

These are illustrative checks, not a test feed or an Actor run. Do not remove an intentional block on a private feed. A directory exclusion tag is not access control; don't share private feed links or submit private audio elsewhere.

If you already verified the exact public item and have permission to process its audio, [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) can work from a public RSS feed or an Apple Podcasts episode link. With a feed, match the returned episode title/date to the intended item; the newest-N cap can omit older items. This does not publish, refresh or repair the Apple Podcasts catalog.

References: [Apple's podcast availability checklist](https://podcasters.apple.com/support/850-troubleshoot-podcast-availability), [RSS refresh instructions](https://podcasters.apple.com/support/838-refresh-a-podcast), and [catalog distribution versus following a feed by URL](https://podcasters.apple.com/support/5108-how-apple-podcasts-distributes-your-shows-to-listeners).
