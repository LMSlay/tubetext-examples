# Label which parts of a short video support a breakdown

A timestamped transcript can support a spoken quote. It cannot show what was on screen at that moment. When you hand off a short-video breakdown, state which intervals you actually inspected and what source supports each claim.

**Synthetic example:** A 45-second product demo has captions for 00:00–00:45. The reviewer checked video intervals 00:00–00:08 and 00:35–00:45. At 00:19 the captions say “look at this offer.” Since the reviewer did not inspect that frame, the offer amount is **not checked**, not “missing.” If the amount matters, open the original and review around 00:19 before publishing it.

| Claim | Record it as |
| --- | --- |
| The speaker says “look at this offer” at 00:19 | Caption evidence; check against audio if the exact quote matters |
| The end card says “See details” at 00:42 | Visual evidence if a reviewed frame shows it |
| The offer did not appear anywhere | Unsupported with these intervals; do not infer absence |
| The opening makes a strong hook | Interpretation; attach the specific spoken or visual evidence |

For each clip, keep the source URL, the media version, the audio or transcript coverage, and the separately verified visual intervals. If you checked sampled frames rather than continuous playback, record the sample times or cadence. A short overlay between samples may be missed. [Google's video understanding docs](https://ai.google.dev/gemini-api/docs/video-understanding) describe frame sampling and clipping controls as an example of why scope matters; those controls are not a claim about a particular Actor run.

[TubeText Video Breakdown AI](https://apify.com/tubetext/video-breakdown-ai) documents hooks and shot lists for supported videos. Use the output to find moments worth checking, then verify important claims against authorized source media. This synthetic example does not assume frame-by-frame coverage, a particular output schema, or support for private media or carousels. No Actor was run.
