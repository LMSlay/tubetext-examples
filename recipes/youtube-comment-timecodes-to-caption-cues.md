# Match YouTube comment timestamps to caption cues before cutting highlights

A comment such as “4:23 the mic goes quiet” is a useful clue for an editor. It marks where a viewer pointed, not necessarily when the line begins or ends. Match the timestamp against captions from the exact same upload and check the surrounding audio before choosing a cut.

## Compare using the video ID and elapsed playback time

1. Start with comments from the video you’re allowed to analyze. The [YouTube comments API](https://developers.google.com/youtube/data/reference/rest/v3/commentThreads/list) supports a video filter and paginated top-level threads; embedded replies [can be incomplete](https://developers.google.com/youtube/data/guides/implementation/comments). Only fetch them if you need them. Treat timestamp-like text in comments as unverified, and reject references to another video, ambiguous wall-clock times and values outside the video’s duration.
2. Use caption cues from that exact video ID, not an edited clip of the same stream or a reupload. Save the actual caption language. Parse elapsed `M:SS` or `H:MM:SS` to seconds; match a containing cue by `start ≤ timestamp < end`. Include neighboring cues for context. In a gap, label any nearby cue as “nearby” rather than “matched”; if several cues overlap, show them all.
3. Preview the source at the reported point. A caption can miss silence, music, a gesture or several people talking. Group nearby verified comments as editorial leads; use distinct comment IDs for counting and omit commenter details from the handoff unless necessary. Keep your cut boundaries separate from the comment time and the cue boundaries.

| Synthetic input | Caption result | Review action |
| --- | --- | --- |
| `4:23` (263 s) | Cue 261–265 s contains it | Preview this cue and its neighbors; verify the actual moment. |
| `4:25` (265 s) | First cue has ended; next starts at 269 s | Show the gap. Check the audio rather than assigning a line. |
| `9:41` (581 s) on an eight-minute video | Out of range | Do not generate a clip from this timestamp. |

## Get a timed track only where you need one

Reuse your existing SRT or other authorized timed export before importing more data. If you need existing public captions on a shortlisted video, [TubeText’s YouTube Transcript API](https://apify.com/tubetext/youtube-transcript-fast) documents an SRT option (`includeSrt: true`). To keep that pass captions-only, explicitly set `aiFallback: false` and handle `no_transcript` as a missing track. TubeText supplies the timed text for this workflow, not the comments, clip, or highlight score. Review the [current pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing) for transcript and start events before running; AI fallback is normally on and can add per-minute charges.

The table uses fictional inputs. No Actor, comment import, or clip export was run for this example.
