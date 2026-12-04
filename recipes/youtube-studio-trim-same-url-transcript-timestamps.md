# YouTube Studio trim: the URL is unchanged, but old transcript times can be wrong

**If a video was trimmed in place, check old timestamp links and subtitle files against the current player before reusing them.** The URL alone does not tell you which edit a saved transcript describes.

[YouTube Studio's trim guide](https://support.google.com/youtube/answer/9057455) says you can remove the beginning, middle or end without uploading again; the URL, view count and comments remain. [A new upload gets a new URL](https://support.google.com/youtube/answer/55770). That distinction matters when your transcript, clips or search index are keyed by video ID.

## Example: remove 20 seconds from the middle

This is a synthetic timeline, not a recording or a YouTube test. Imagine that a 90-second video loses the section from **0:20 to 0:40**, with no other edits:

| Phrase in old export | Old time | Expected place after cut |
| --- | ---: | --- |
| “Here's the first step” | 0:12 | 0:12 |
| “Try this shortcut” | 0:30 | Removed |
| “Check the final result” | 0:55 | 0:35 |

Subtracting 20 seconds from every timestamp would break the first link. Keeping every timecode because the link still opens would break the third link. A caption that straddles a cut may need its text split or rewritten, not just its time shifted.

## Check one video before updating your index

1. Keep the old transcript as a separate version. Record the source URL, export date, language and, if available, the verified player duration at export.
2. Once the edited video is actually playing, confirm its duration and listen at one known cue on either side of the cut. If the edit is unknown, find the same distinctive phrases rather than guessing an offset from duration alone.
3. Compare the current caption track and a fresh copy of your transcript or SRT against those anchors. If both are out of sync, verify against the audible words before replacing anything. Don't apply the same cut twice to a track that is already adjusted.
4. Update timestamp links, subtitle files and retrieval chunks together. Keep `video_id` as the identity and an export revision or checksum as the version. A shorter duration is a clue, not proof of the exact edit.

For a supported public video, [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast/input-schema) offers an optional `includeSrt` output. Treat any export as a candidate until you compare it with playback. This example did not run the Actor and does not establish when YouTube updates any particular caption track or cache. If you already have aligned captions, reuse them; an edit does not automatically require paying for transcription again.
