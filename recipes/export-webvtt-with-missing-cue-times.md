# Export WebVTT without inventing missing cue times

A transcript can be complete as text and incomplete as captions. If a recorded interview rehearsal has a spoken line with no reliable endpoint, don't stretch it to the next line just to produce a complete-looking `.vtt`.

## Decide what to export

1. Match the timing source to the exact recording and cut the audience will play. A valid-looking timestamp from another take or a pre-trim export is not evidence.
2. Keep the full transcript as plain text. For a complete caption export, require each line's observed or aligned start and end, measured from the beginning of that recording. An actual start at zero is valid; a missing value isn't zero.
3. If a line is missing timing, leave the complete-caption export unavailable. If the operator explicitly chooses a partial preview, keep only verified cues, label the file as partial, and show the omitted cue count next to the download. If none are verified, offer text only.
4. For a caption track, order cues by start time, require end after start, and preserve verified overlaps. Do not infer timing from word count, the next cue, or equal spacing. Use UTF-8, a `WEBVTT` header, and an application-generated filename such as `session-07.partial.vtt`, not an interviewee's name or an uploaded path.
5. Play the caption track against the exact recording on the destination player. Check a cue near the start, an overlap if present, a cue after a gap, and the final cue. Syntax validation alone doesn't establish sync.

| Output from the timing source | Export decision |
| --- | --- |
| Verified 0.000–1.200 s | Keep, including the zero start. |
| Verified 0.900–2.000 s, overlapping the previous caption | Keep both; review playback. |
| Start 2.400 s, end absent | Keep text; omit from an explicitly requested partial track. |
| Start and end both 3.200 s | Reject the cue; don't stretch it. |
| Start 4.000 s, end 4.600 s, from another cut | Reject timing for this recording. |

The table is synthetic, not a live export or test of the interview app. See the [WebVTT cue-timing rules](https://www.w3.org/TR/webvtt1/#webvtt-cue-timings) and [file structure](https://www.w3.org/TR/webvtt1/#file-structure).

If you already use [TubeText Video Breakdown](https://apify.com/tubetext/video-breakdown-ai/input-schema#includetranscript) on supported media, start by inspecting the transcript requested with `includeTranscript`. Treat this check as a separate export step: the option does not guarantee a complete WebVTT-ready track, a native WebVTT export, or support for the rehearsal app.
