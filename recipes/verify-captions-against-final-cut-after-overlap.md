# Check subtitle timing against the final cut after a dissolve

A caption can be right on the source clip and wrong in the delivered video. Check it against the final audio after applying trims, duration changes and transition overlaps. Use a copy of the final cut and two unmistakable spoken markers.

## Worked example

This is a synthetic fixture, not an editor or TubeText runtime test. Times use seconds on a zero-based timeline.

| Clip | Source interval kept | Final placement | Spoken marker |
| --- | --- | --- | --- |
| A | 2.000–8.000 | 0.000–7.000: six seconds of source picture plus a one-second still to accommodate an audio tail | Source 4.250 → final 2.250 |
| B | 1.000–5.000 | 6.500–10.500: starts half a second before A ends | Source 2.250 → final 7.750 |

In this fixture, A's separately placed voice tail has a marker at **6.750** and continues into the 6.500–7.000 dissolve; B's marker is after it. A's marker in the source interval maps to final time by subtracting A's trim-in. B's source-relative offset is 1.250 seconds, so its marker is at 6.500 + 1.250 = **7.750**. Putting B after A with no overlap shifts it **0.500 seconds late**. Placing B from the pre-extension six-second duration minus the dissolve shifts it **1.000 second early**. If your editor extends the audio without extending A's picture, use its actual separate audio and video placements instead.

## Acceptance checklist

1. Inspect the final timeline and write down source in/out, final clip starts, audio extension and transition overlap. Measure audio and video placements separately when they differ. Use the actual destination timebase when converting frames.
2. Play or inspect the exported audio. Locate the two spoken markers and the tail marker on its timeline. Verify no clipped or inaudible speech survived as an orphan caption.
3. Export the delivery SRT or VTT. Compare cue starts and ends to the actual audio, including the transition. Choose a tolerance suited to the delivery format (for example, within one frame for fixture markers once the frame rate is known); distinguish intentionally extended reading time from timing drift.
4. Open the exact delivered caption file with the final video. Verify the first cue on each side of the dissolve as well as the tail. Do not reject overlapping cues automatically: simultaneous speech or separate positioned cues can be intentional. If the delivery player can't represent an intended overlap legibly, resolve it editorially and recheck playback.

Keep the reviewed transcript if the words are correct. Fix the timeline mapping or cue positions before paying for new transcription. TubeText can supply source transcript material where its existing tools support that source; this checklist does not imply TubeText edits, remaps, mixes, or validates a final cut.

Historical example: [drama-mesh #6](https://github.com/Zoybzo/drama-mesh/issues/6) documented the risk of building subtitle timing before trims, audio extension and transitions. The issue was closed when checked; this example does not assess the project's fix.
