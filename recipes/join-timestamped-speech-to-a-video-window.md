# Join timestamped speech to the same video window as the frames

[AutoRAG issue #2305](https://github.com/Marker-Inc-Korea/AutoRAG/issues/2305) describes a video window that returned frames but missed spoken evidence. Its proposed implementation explicitly requires a local speech model. The checklist below is for testing the shared timeline, not for replacing that model with a cloud service.

Use the exact source revision and one source clock for both frames and timed text. For a half-open request `[start,end)`, select cues with `cueStart < end && cueEnd > start`, rejecting invalid durations first. Keep each cue’s original times; optionally compute the portion visible in the clip by intersecting it with the requested window and subtracting the window start. A clipped cue is not a word-level alignment.

| Cue in source seconds | Window [15, 23) | Clip-local interval |
| --- | --- | --- |
| [14, 16) | Include crossing start | [0, 1) |
| [22, 24) | Include crossing end | [7, 8) |
| [12, 15) | Exclude; touches start only | None |
| [23, 24) | Exclude; touches end only | None |

Record whether speech was observed, the selected audio track is absent, or the transcript is missing or incomplete. Zero matching cues in a partial transcript is not an observation of silence. Keep frame evidence and speech evidence labeled separately. A clip title or on-screen text cannot stand in for dialogue.

[TubeText's transcript export](https://apify.com/tubetext/any-video-podcast-transcript) can supply per-item text for supported media; it is not a local model or a frame-and-speech joiner. Seven offline interval checks passed for these synthetic examples. No video, transcript provider, or AutoRAG instance was run.
