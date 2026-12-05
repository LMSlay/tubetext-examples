# Verify a short on-screen overlay before saying it never appeared

A scene summary can correctly describe what was sampled and still miss a quarter-second correction or product label. “Not in the breakdown” is not the same as “not in the video.”

1. Mark the exact claim or label and the likely time interval. Keep the source video and revision; don't verify a screenshot from a different cut.
2. Inspect the authorized clip frame by frame around that moment and record the first and last visible times. If text is too small or blurred, mark it unreadable instead of completing it from narration or guesswork.
3. Treat a sampled analysis as a shortlist. For example, [Google's Gemini video-understanding docs](https://aistudio.google.com/docs/video-understanding) explain that its video API defaults to one frame per second and allows a different sample rate. This explains one way a short overlay could be missed, not the effective sampling settings of every tool or run.

**Synthetic example:** A card saying “demo only” appears from 7.20 to 7.45 seconds. Samples taken at 7 and 8 seconds show neither the card nor the warning. Record “not observed in the sampled frames.” After checking actual frames, cite the warning with its time range rather than reporting it absent.

[TubeText Video Breakdown AI](https://apify.com/tubetext/video-breakdown-ai) documents a shot list, narration and visual analysis for supported videos. Use those outputs to locate candidates, not as proof every frame was inspected. This example does not identify the Actor's sampler, run a model, or promise detection. TubeText Labs maintains the Actor.
