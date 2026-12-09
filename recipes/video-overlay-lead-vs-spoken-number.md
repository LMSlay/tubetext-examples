# Check whether a number appears before the narrator says it

Measure the finished video you will ship. A correctly timed subtitle line can begin before the specific word that the visual is meant to reveal.

### Fictional 150 ms lead limit

Suppose a subtitle cue starts at 21.200 s with “And the total is forty.” In the rendered export, “forty” starts at 21.680 s. The first video frame where the number is legible is at 21.440 s.

- Visual lead: 21.680 − 21.440 = **240 ms early**, so it fails the fictional 150 ms limit.
- Measuring from the start of the subtitle cue would instead put the visual 240 ms **after** your reference and miss the failure.
- If the first legible frame moves to 21.560 s and speech is unchanged, the measured lead is **120 ms**. Check the rendered export again; the timing in an editor is not proof of the output.

Write down what counts as the visual start: first pixel, first legible frame, or fully visible graphic. Pick the spoken anchor you mean, such as the start of the first word of the number, and check it against playback or the audio waveform. For variable-frame-rate footage, use [actual frame presentation times](video-variable-frame-rate-shot-timestamps.md), not frame number divided by an average frame rate. Use the same media timeline for speech and frames. If the uncertainty crosses your limit, mark the result inconclusive rather than passing it.

The [W3C media-timed-events note](https://www.w3.org/TR/media-timed-events/#synchronized-graphics) describes the broader synchronization problem for overlays. It does not prescribe the example's limit. [TubeText Video Breakdown AI](https://apify.com/tubetext/video-breakdown-ai) can help locate candidate narration and visual changes for supported inputs; verify exact words and frames separately. This is a paper example, not a measured export or paid run.
