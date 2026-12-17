# Verify subtitle search results open the right video at the right time

A transcript search can find the right words and still jump to the wrong file or a stale timestamp. Check the source video, subtitle revision and actual playback position separately.

## Build a two-video fixture

Use two short clips you own with the same spoken phrase, **“check the meter.”** Put it in a separate SRT file for each clip. Keep stable clip IDs even if both files display a similar title.

| Video ID | Subtitle revision | Phrase starts |
| --- | --- | --- |
| A | v1 | 00:00:12,000 |
| B | v1 | 00:00:41,000 |
| B, after reindexing a corrected subtitle file | v2 | 00:00:44,500 |

Treat the B revision as a correction for the same video, not an additional result. Choose a fixture where the corrected time points to the spoken phrase and the old time does not.

## Check the complete handoff

1. Index both v1 subtitles. Searching the phrase should return two results, identified by the video and cue rather than merged by matching text.
2. Open each result. Compare the selected video ID and the seek position after the player settles, then listen for the phrase. Pick a seek tolerance appropriate to the destination and document it rather than rounding to whole seconds before comparing.
3. Replace and reindex only B's subtitle. Verify B points to v2 and 44.5 seconds while A still points to v1 and 12 seconds. Verify the previous B result does not silently jump to 41 seconds.
4. If an old result is still open when a revision changes, follow the product's documented behavior: identify it as stale or resolve it against the current revision with a clear indication. If the media itself changed, check that the subtitle was approved for that exact edit before reindexing.

The [public request for searchable external subtitles](https://github.com/larryisthere/Tagivy/issues/127) motivates this synthetic example. It is not a test or integration of that application. TubeText can provide timed exports for supported inputs; search, revision handling and playback are features of the destination.
