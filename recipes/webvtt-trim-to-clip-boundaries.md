# Trim WebVTT subtitles to match a video clip

Trim a **copy** of your source captions when publishing a clip. If the clip starts at 01:00 in the original video, its own player still starts at 00:00. Merely subtracting one minute produces negative start times for cues already on screen at the cut.

For a single uninterrupted clip played at the original speed:

1. Keep the original caption file and record the exact start and end of the exported media on the original timeline.
2. Keep cues with a positive-duration overlap with the clip. Clamp each retained cue to the clip boundaries, then subtract the clip's original start from both times. A cue starting exactly on the end boundary is excluded.
3. Order the new cues by start time. Don't remove legitimate overlaps just to make the file sequential. If any cue has inline timestamps for words or karaoke, those are on a timeline too: adjust and recheck them in a caption editor rather than changing only the cue boundaries.
4. Play the clip with its new subtitle track and listen at both cut points. A clipped cue can contain words spoken outside the clip; trim the cue text if necessary. Multiple edit cuts, speed changes or a different media version need a different mapping.

## Example: source 01:00.000–01:10.000

| Cue position in source | Position in 10-second clip |
| --- | --- |
| 00:58.000–01:02.000 | 00:00.000–00:02.000 |
| 01:05.000–01:08.000 | 00:05.000–00:08.000 |
| 01:09.000–01:12.000 | 00:09.000–00:10.000 |
| 01:10.000–01:13.000 | Excluded |

[WebVTT's cue rules](https://www.w3.org/TR/webvtt1/#webvtt-cue-timings) require an end later than the start, and allow overlapping caption cues. Keep source times in your transcript or notes when readers need to jump back to the original; use clip times only for the clip's player.

If you already have a WebVTT track for the correct media version, edit a copy rather than retranscribing. The [TubeText Podcast Transcript Store page](https://apify.com/tubetext/podcast-transcript) documents a WebVTT option for supported public inputs. This example is a separate edit on existing cues, not an Actor trim feature, media upload or live run.
