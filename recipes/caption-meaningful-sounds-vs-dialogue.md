# A dialogue transcript can miss the sound that explains the scene

A timed transcript is a useful starting point for prerecorded captions. It still needs a pass against the final audio. The [W3C prerecorded captions guidance](https://www.w3.org/WAI/WCAG21/Understanding/captions-prerecorded) covers speech and non-speech information needed to understand the content.

1. **Listen once without reading the draft.** Mark sounds that a viewer needs to interpret the next action or response. Do not label every background sound.
2. **Review the same passage muted, with captions on.** Can you tell what prompted the response, and who spoke if it matters? Add a short, timed cue for a missing sound or speaker. Do not infer an effect you cannot verify in the audio.
3. **Keep visual information separate.** If a key instruction appears only on a screen and is never spoken, consider a separate descriptive transcript or audio description. Adding a sound cue does not fix a missing visual instruction.

## Fictional example

A presenter waits for a timer. At 00:04 the timer beeps; at 00:05 she says “Now press Stop.” A dialogue-only SRT covers her sentence but not what tells the viewer to act. A reviewer could add `[timer beeps]` at the sound and keep the spoken cue at its existing time. If “250 °C” is only printed on a display, don't turn it into a line of dialogue or a sound cue; verify it separately as visual information.

The example is synthetic, not an accessibility audit or an Actor run. If you need editable starting cues for an authorized, supported public YouTube video, [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast) offers SRT output. SRT is a file format; it does not establish that the cue text includes every important sound or that the result satisfies accessibility requirements.

Further reading: [W3C captions](https://www.w3.org/WAI/media/av/captions/) and [W3C transcripts](https://www.w3.org/WAI/media/av/transcripts/).
