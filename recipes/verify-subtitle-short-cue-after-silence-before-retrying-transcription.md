# Check short subtitles that move across silence after export

When a short caption appears before anyone says it, compare the cue before and after the editor’s cleanup step. [A pyvideotrans report](https://github.com/jianchang512/pyvideotrans/issues/1514) describes a short caption split correctly at first, then joined back across a pause. This is a case to test, not proof every early subtitle comes from regrouping.

1. Find the short phrase in the exact delivery cut and verify where it starts in playback. Keep the approved transcript and any pre-export word or cue timing. Check another short cue in the middle and one near the end; cleanup can use different neighbors when it reaches the last cue.
2. Compare text and times before regrouping, in the saved SRT/VTT, and in the destination player. Find the first stage where the phrase moved. If only final playback differs, check the selected track, timeline origin and renderer before changing the file.
3. Compare the gap to the previous cue and the gap to the next cue independently. A nearby next cue does not make it appropriate to merge backward across a verified pause. Apply your project’s actual gap policy and check the audio. Don't invent a minimum silence duration, or treat negative gaps caused by overlapping speech as silence.
4. Where the approved words and their positions are intact, restore the intended cue boundary and verify the result in the delivery player. Keep meaningful sound cues where applicable, even if the scene has no speech. [W3C’s caption guidance](https://www.w3.org/WAI/media/av/captions/) distinguishes relevant non-speech audio from dialogue.

**Static example:** The first line ends at 12.0 seconds. “Wait” starts at 16.1, and another sentence starts at 16.7. If cleanup shows “Wait” with the first line, that is not fixed by adjusting the entire caption track. Preserve the checked onset around 16.1 and retest both neighboring cues. If word-level timing is unavailable, verify against the same audio instead of guessing the new start.

| First observed difference | Next action |
|---|---|
| Speech is missing or already mistimed before export | Check the source, track, and approved timing; correct the affected span |
| Regrouping changes the start but the spoken words are intact | Fix cue composition from existing timing and preview the file |
| The file timings match but the target player disagrees | Check the selected track and the target playback or sequence settings |

This is a static checklist, not a runtime result for any tool. Do not pay for another full transcription solely to undo a subtitle grouping change.
