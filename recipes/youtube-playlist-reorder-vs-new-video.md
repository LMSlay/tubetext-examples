# Did a YouTube playlist gain a video, or just change order?

If your weekly playlist sync uses row number as its key, putting an old video first can make half the playlist look new. In the [YouTube playlist item resource](https://developers.google.com/youtube/v3/docs/playlistItems), the item `id` identifies an entry, `snippet.position` is the order, and `contentDetails.videoId` identifies the video.

| Snapshot | Position 0 | Position 1 | Position 2 |
| --- | --- | --- | --- |
| Before | item-a / video-A | item-b / video-B | — |
| After | item-b / video-B | item-c / video-C | item-a / video-A |

In this fictional example, A and B moved, C was added, and nothing was removed. Update the playlist order but don't re-transcribe A and B because they moved. If C already has a suitable export from a different playlist, reuse it if the video, language, source mode, and freshness match. If the same video was removed and re-added with a new item ID, record it as a membership change, not necessarily new transcript work.

Compare complete snapshots of the same playlist. If one capture was capped, failed midway, or hid inaccessible videos, treat a missing entry as unverified rather than deleting it. Keep the original video ID and each snapshot date so you can distinguish a reorder from a genuinely new upload.

[TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast) documents public playlist input and video IDs in transcript rows. Keep a separate playlist membership snapshot if you need to track positions; for a targeted refresh use supported individual video URLs. This example compares fictional data, not an Actor run.
