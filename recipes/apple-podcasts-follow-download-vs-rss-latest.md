# Why Apple Podcasts downloaded a different episode from the newest RSS item

If you subscribed to a series to check which episode a transcript job should process, the episode downloaded on your phone is not a reliable answer. The podcast app chooses a listening starting point; an archive job needs to select the actual episode intended for processing.

[Apple's automatic download rules](https://podcasters.apple.com/support/1662-automatic-downloads-on-apple-podcasts) distinguish episodic shows from serial shows. Following an episodic show usually downloads the latest episode; following a serial show can download its initial episodes instead. Apple documents additional rules for seasons and complete series, and device settings can change download behavior.

## Fictional example: a completed six-part series

You follow a complete, single-season serial show. The app automatically downloads parts 1–3, but the feed's newest published full episode is part 6. Neither selection is broken. To build a transcript for the final episode, choose part 6's explicit episode link or match the feed GUID and its enclosure, rather than sending the show link and assuming it returns the same episode as your app.

- **Need the opener?** Select part 1 by its episode link. Don't send part 6 just because it has the newest date.
- **Need every part?** List expected episode IDs, compare them with the delivered transcripts and retry only IDs missing from the batch. Don't count bonus/trailer rows as required full episodes.
- **Checking a local download?** Verify the episode title and audio version before using its timestamps against a feed enclosure.

See [latest-episode schedule coverage](podcast-latest-episode-schedule-coverage.md) for a feed-based workflow and [select the full episode rather than a trailer](podcast-full-episode-vs-trailer.md) for a selection check. No Apple account, media download, or TubeText Actor run was used in this synthetic example.
