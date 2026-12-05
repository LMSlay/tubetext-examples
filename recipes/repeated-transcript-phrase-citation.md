# Cite the right occurrence of a repeated phrase in a video

Searching the transcript for a quoted sentence can find the wrong moment when the same words appear twice in the same video. The timestamp link may work perfectly and still cite the wrong evidence.

| Example occurrence | Surrounding context | Interpretation |
| --- | --- | --- |
| 00:12–00:14: “Export the transcript.” | The presenter lists steps they will demonstrate later. | Preview, not the actual export. |
| 01:37–01:39: “Export the transcript.” | The presenter has just selected SRT in the export menu. | The export instruction in context. |

1. **Keep all matches.** Inspect a cue before and after each, not just the phrase. Prefer the occurrence that supplies the requested evidence. If two remain plausible, give both times and label the difference, or leave the link unconfirmed until it can be checked.
2. **Save the occurrence, not just the string.** For every cited excerpt, keep the source video ID, chosen cue/window and start/end in seconds. If you're starting from an existing [TubeText YouTube Transcript Fast export](https://apify.com/tubetext/youtube-transcript-fast/output-schema), use its timed caption data, not the first matching position in flattened text. Find which cue spans the excerpt if it crosses a line break. Existing timing resolution is not necessarily word-level.
3. **Check playback and context separately.** In this example, start around 01:35 so the viewer can see the SRT choice before the sentence. The playback link is a lead-in; the evidence interval remains 01:37–01:39. [YouTube's embedded player documentation](https://developers.google.com/youtube/player_parameters#start) notes that a seek may start near a keyframe. A working seek doesn't confirm that you selected the right occurrence.

This is a fictional example. No Actor run, live video seek, or retrieval benchmark was performed.
