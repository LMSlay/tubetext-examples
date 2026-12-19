# Review translated captions and accessibility cues separately

A translated subtitle can be accurate and still disappear too quickly on a phone. It can also play perfectly while omitting a speaker change or a sound that explains the scene. Use two independent checks before publishing a short clip.

## Start with the exact cut

Record the source URL and cut version, the spoken language, and the intended language of each output track. If the exact cut is already on YouTube, [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast/input-schema) accepts the clip URL and offers an `includeSrt` option. Use that export as a timed speech reference. If you already have a source caption file, use it directly. A source export is not proof that the translated track renders, that its sound cues are complete, or that its cue times are individual word timings.

1. **Translation and playback:** Play the target-language export on the actual delivery surface. Check whether key words and numbers stay correct, cue breaks land on natural phrases, text stays clear of overlays, and a reader can finish a line before it disappears. Check a cue across a cut or pause at normal playback speed. A preserved source interval is a starting point, not automatic approval.
2. **Accessibility:** With the sound off, check whether a viewer can tell who is speaking when it matters and why someone reacts to a meaningful off-screen sound. Restore cues lost in translation if this is intended as an accessibility track. If the track is dialogue only by design, label it as such and keep the accessibility track distinct. Visual information unavailable in sound is a separate description question.
3. **Record the failure where it occurred:** log the cut, track language, cue range, observed symptom, and whether you saw it in the file or the rendered video. If a control asks for one word at a time but you only have cue-level times, mark word alignment unverified rather than treating evenly divided times as observations.

## Five static acceptance examples

| Observed | Record |
| --- | --- |
| French source; the viewer menu calls the track English | Track label fails even if the French text is unchanged |
| Accurate translated line vanishes before a normal-speed reader finishes | Translation meaning passes; playback needs retiming |
| Dialogue is right, but an off-screen alarm explaining the reaction is absent | Dialogue translation passes; accessibility cue fails |
| A single cue covers three words and a pause; individual timings are estimated | Cue reference only; word alignment unverified |
| Subtitle file is correct, but the posted clip crops a line under its interface | File check passes; delivery playback fails |

These are synthetic review cases, not an Actor run, a renderer test, or an accessibility certification. See [W3C guidance on captions and subtitles](https://www.w3.org/WAI/media/av/captions/) and [W3C's subtitle translation workflow](https://www.w3.org/WAI/about/translating/resources/subtitles/).
