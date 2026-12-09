# Check dubbed word timestamps against the released audio

A translated sentence can start at the same video cue as the original and end at a different word boundary. When producing word-by-word captions for a dub, validate the timestamps against the final dubbed audio, not the transcript of the original voice.

## Separate two failure checks

In this fictional example both versions are 12 seconds and start at zero, but the replacement voice says “open the report” later. The original phrase is 07.30–08.45; in the dub it is 08.00–09.68.

| Evidence in the delivery | What it establishes |
| --- | --- |
| Original 07.30–08.45 reused for the dub | Numerically valid, but the words can light up before they're spoken. |
| A later dubbed word starts before the preceding word's start | An ordering problem for this one-speaker word stream. Don't sort the rows and silently reassign the words. |
| A dubbed timestamp ends at 12.30 in the verified 12.00-second audio timeline | It exceeds the available timeline. Confirm units and time origin before clipping it or generating again. |

Start by checking which audio track and revision you're timing. Read the timestamps in the coordinate system of the final audio or composite video; account for any trim, inserted silence, or offset. For the expected single-speaker stream, check empty or inverted intervals, unexpected reversals, and bounds. Then listen to one early and one late phrase, since a monotonic list can still reference the wrong speech. Keep legitimate simultaneous speakers distinct rather than removing overlaps without listening.

[WebVTT](https://www.w3.org/TR/webvtt/#webvtt-cue-timings) defines cue timestamps against playback; that doesn't validate the placement of an individual dubbed word. [YouTube's audio-track guidance](https://support.google.com/youtube/answer/13339776?hl=en) shows why you should explicitly verify the active audio. For a subtitle workflow, keep the chosen track and timing revision alongside the captions.

Fictional example only; no dubbing engine, media file, or TubeText run was tested. See also [why YouTube's dubbed audio and transcript can differ](youtube-auto-dub-caption-language.md).
