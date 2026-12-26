# Separate comment publication times from video playback positions

When analyzing reactions to scenes in a video, keep the time a comment was posted separate from any point on the video's playback timeline. Confusing the two can produce convincing-looking but meaningless reaction charts or subtitle overlays.

## A concrete request

On December 25, 2026, [Morphe issue #7099](https://github.com/MorpheApp/morphe-patches/issues/7099) requested scrolling, translated YouTube comments in the style of Niconico. It was still a feature request in the backlog when checked. That is a request for a playback interface, not evidence that ordinary YouTube comments contain the original positions at which viewers watched the video.

The official [YouTube comment resource](https://developers.google.com/youtube/data/reference/rest/v3/comments) defines `publishedAt` and `updatedAt` as publication and editing times. It separately distinguishes the display text from the original text. Neither date field is a video playback coordinate.

Some comments mention a time in the video. Others refer to a scene by description. A danmaku stream may have a native playback position in its source data. These are different types of signal.

## Static example: five fictional comments

Assume a permitted three-minute video with a product reveal near 00:42 and a closing shot near 02:35. Every value here is invented.

| Row | Published time (UTC) | Comment text | Playback evidence | Appropriate interpretation |
| --- | --- | --- | --- | --- |
| A | 2026-12-25 12:05 | "At 0:42 the lamp lights up" | Explicit reference 42 s | Candidate referenced moment, not an observed viewer playhead |
| B | 2026-12-25 12:06 | "The lamp lighting up looked great" | Scene description | Candidate association with the reveal, requires review |
| C | 2026-12-25 12:07 | "Lovely explanation" | None | Video-level reaction only |
| D | 2026-12-25 12:08 | "Look at 4:15" | Referenced 255 s exceeds duration | Invalid for this version, review before linking |
| E | unknown | "Nice reveal" | Source-native danmaku cue 43.2 s | Position as recorded by that source; no inferred publication time |

Posting A at 12:05 does not establish that the viewer reached the reveal five minutes after posting began. It establishes only when the comment was published. B may plausibly refer to the same scene, but could be about another shot. D cannot validly locate a frame in this three-minute version. E is an illustrative native cue; it must not be relabeled as a YouTube comment or assumed to represent an exact human reaction latency.

For automatic placement, store each cue's evidence type and the current video identity/version. If the video has been trimmed, a once-valid reference can be wrong. A generated overlay should not imply that manually assigned display positions are original viewer timing.

## A reviewable export

- Record the permitted video ID, duration, revision if available, collection time and sampling coverage.
- Keep original/comment display text, publication and edit times, referenced playback seconds and source-native cue separately; mark unavailable values unknown.
- Save the evidence method: explicit text reference, scene mention, semantic candidate, native cue, or none. Keep translation in a separate field rather than replacing the original text.
- Check cited time against video duration and, when authorized, verify the actual scene. Treat inferred alignment as tentative rather than frame-accurate placement.
- Never place a comment by its publication time or infer a playback coordinate when its evidence is unknown. Keep sample-level sentiment distinct from a complete audience census.

## What TubeText can provide

[TubeText YouTube & TikTok Comments API](https://apify.com/tubetext/youtube-tiktok-comments-api) documents public comment sampling, optional moment analysis for longer YouTube videos and Bilibili, and evidence fields such as `signalSources`, `timecode`, and `alignment` (`timestamp`, `text_mention`, or `semantic`). The `coverageNote` helps distinguish observed data from unavailable signals. Shorts and TikTok support theme and sentiment summaries rather than the same long-video replay-peak workflow. Bilibili samples are limited. The run-scoped anonymous author key is not a persistent identity across collections.

These fields support reviewing potential highlights. They do not reconstruct viewers' original playheads, guarantee complete comments, implement a scrolling-comment player, translate every comment, or certify exact synchronization. For authorized media and comments, verify source timing and any translation independently before creating an overlay.

Check the [current pricing](https://apify.com/tubetext/youtube-tiktok-comments-api/pricing) before execution; collection, analysis, additional volume and applicable processing charges may differ. This recipe uses synthetic text and no live Actor, media processing or paid calls.
