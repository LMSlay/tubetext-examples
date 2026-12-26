# Merge overlapping stream-marker review windows before captioning clips

A streamer may mark several moments in one broadcast yet still spend hours searching, reframing and timing captions. Separate **review windows** (where to look), **final cuts** (what to publish) and **caption time** (where a line appears in the final cut). One marker is not one finished clip.

## Capture once, review deliberately

- For future streams, Twitch's [stream marker documentation](https://dev.twitch.tv/docs/api/markers/) describes live marker creation by authorized broadcaster/editor workflows with stored past broadcasts enabled. Retrieved markers have positions measured from the source broadcast/video; use the matching VOD identity rather than the latest VOD by accident. Reading markers also requires appropriate authorization.
- A manual timestamp or note can substitute for unavailable official markers if its clock is known. Neither method recovers unmarked moments from a past broadcast automatically.
- Select a pre-roll and post-roll for review, not an automatic final cut. Keep each marker and its description even when several markers share one review window.

## Static example: four markers, three review windows

Assume a fictional 120-second source video. Use 8 seconds before each marker and 12 seconds after, clamped to the source boundaries. Treat the intervals as half-open, and merge overlapping or touching windows from the **same** source ID and version.

| Marker source offset | Requested review window |
| ---: | --- |
| 4 s | [0, 16) |
| 40 s | [32, 52) |
| 47 s | [39, 59) |
| 115 s | [107, 120) |

Separate review totals 16 + 20 + 20 + 13 = 69 seconds. After merging, the windows are [0, 16), [32, 59), and [107, 120), totaling 56 seconds. The overlap of 13 seconds is reviewed once. This is a demonstration of interval arithmetic, not a measured time or fee saving. Preserve both 40 s and 47 s marker IDs in the middle window.

If a marker is on a different file, broadcast version or clock, don't merge its timestamp into this set. Unavailable or invalid source offsets need review instead of a guessed clip.

## Caption the version the viewer actually sees

After reviewing the middle window, suppose you choose [38, 54) from the source. The final uninterrupted clip is 16 seconds. A source-time speech cue [43, 45) becomes clip-local [5, 7). A cue [53, 56) intersects the chosen source range, so only [53, 54) maps to [15, 16); listen and revise if the edit removes part of an utterance. A cue [35, 37) does not intersect and is omitted. When the cut changes, or multiple segments are rearranged, recalculate per segment or transcribe the final export. Do not use one constant offset across a multi-cut edit.

For already clipped, authorized footage, [TubeText Podcast Transcript & Video to Text](https://apify.com/tubetext/any-video-podcast-transcript) documents Twitch clip and direct media links, timestamped text, SRT and optional segments. Transcribing the final clip gives clip-local timing for that exact file. A full Twitch VOD URL, automatic highlight detection, framing, burned-in subtitles and finished social export are **not** established by this Actor's documented clip route.

Record source ID/version, marker offset, review window, final cut bounds, exported file/version, caption language and result status. Match the returned caption to the final media, check game names, speech boundaries, safe placement and lip-sync in the editor. Verify the actual picture: a funny moment may be visual and silent. Missing speech is not evidence of missing action.

## Decide whether the workflow saved work

Compare identical source sessions by accepted publishable clips, manual review minutes, caption correction minutes, and total cost. Check [current pricing](https://apify.com/tubetext/any-video-podcast-transcript/pricing), any per-started-minute or Actor Start charge and your run budget before starting any paid work; overlapping review windows are not automatically an equivalent amount of billed transcription. Do not count a generated subtitle or successful API run as a finished video.

This guide uses a fictional 120-second example. No clip, account, source media or paid Actor was run or accessed to validate the workflow.

*TubeText Labs — static workflow note, December 2026.*
