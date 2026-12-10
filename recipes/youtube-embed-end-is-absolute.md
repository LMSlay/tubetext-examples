# End a YouTube embed at the transcript timestamp

If a quote runs from 1:35 to 1:47, the embed should use `start=95&end=107`. Putting the 12-second duration in `end` points the player at 0:12, before the requested start.

## Keep the exact citation next to the preview

| Field | Fictional example |
| --- | --- |
| Caption range | 1:35.200–1:46.800 |
| Embed bounds in source seconds | `start=95&end=107` |
| Duration of the rounded preview | 12 seconds, not an embed parameter |

[YouTube's player parameters](https://developers.google.com/youtube/player_parameters#Parameters) count both bounds from the start of the video. For a preview that includes the full quote, round the start down and the end up. YouTube can seek to an earlier keyframe, so keep the exact caption range visible and watch through both boundaries before publishing. Don't use a player preview as a frame-accurate trim.

Store the source video ID and language with the quoted line. A player that opens successfully still cannot verify that the quoted words appear in the cited caption export. Check the exact text against the authorized transcript, then listen to the clip to catch a mismatch. If the quote follows an edit to the source, [recheck the old timestamps](youtube-studio-trim-same-url-transcript-timestamps.md) even when the URL hasn't changed.

[TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast) is a separate caption retrieval workflow for supported, authorized sources. It does not change player permissions. This is a static parameter example, not a live embed or Actor test.
