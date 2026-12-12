# Check Aegisub subtitle boundaries in both video and audio

A cue can appear on the wrong frame even though the waveform looks right. It can also line up with a cut while missing the first word. Check both views against the file you will deliver before shifting any timestamps.

## Inspect one cue without changing it

1. **Open the delivery edit and its matching audio.** If you load separate audio, verify that it is the same edit and language or mix. Matching titles, durations or names are not enough.
2. **Select the cue and check the audio selection.** The active subtitle and audio selection are not interchangeable. [Aegisub's command reference](https://aegisub.org/docs/latest/commands/) documents separate commands: **Jump Video to Start/End** goes to the current subtitle's frame; the audio selection start/end commands center the audio display. Viewing or centering does not itself change timestamps. Check the commands available in your installed version rather than assuming a default shortcut.
3. **Step a frame on either side and listen across the boundary.** At the start, check the first word and, if relevant, the nearby cut. At the end, check the final word and the next cue. A waveform helps locate energy, not identify what was said. Use actual frame stepping rather than converting every frame number with one constant rate if you have [variable-frame-rate video](https://aegisub.org/docs/latest/video/#variable-framerate-video).
4. **Check another cue near the middle and one near the end.** This tells you whether the problem is just that cue, a repeated offset, or something that changes with time.

## Pick the smallest fix

| What you observed in the same media edit | What to check next |
| --- | --- |
| One cue is wrong; surrounding cues match | Inspect that cue and adjoining boundaries. Don't move the entire file. |
| The same offset repeats at widely separated cues | Verify the source and time origin before applying any shift to a copy. |
| The offset grows or changes across a cut | Check edit boundaries and timecodes. A fixed shift won't fix changing drift or missing material. |
| The phoneme is audible on time but the caption words are wrong | Verify against the sound. Timing and text are separate corrections. |

[Aegisub issue #792](https://github.com/TypesettingTools/Aegisub/issues/792) requests a combined shortcut for the audio and video views. A prototype mentioned in an issue is not a release. The checklist above uses the separate documented commands.

Keep the approved original and reopen the exported sidecar with the actual delivery file. If a supported, authorized video genuinely has no usable transcript, [TubeText's YouTube Actor](https://apify.com/tubetext/youtube-transcript-fast/output-schema) lists SRT as an output option. Use it as a draft, not as proof of frame-accurate timing or correct cut. This is a review checklist, not a live Aegisub or Actor test.
