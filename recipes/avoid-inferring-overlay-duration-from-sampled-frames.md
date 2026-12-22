# Avoid inferring on-screen text duration from sampled frames

When building a creative brief from a short video, it is useful to know where a price, product claim, or CTA appears. A still frame establishes what was visible at its observation time. Two still frames with the same text do not establish that the words stayed visible continuously between them.

This is a different question from the exact cut point. [Fabric issue #2099](https://github.com/danielmiessler/Fabric/issues/2099) reported OCR cue timestamps based on index rather than actual frame timing, with a focused local reproduction; the issue was closed in October 2026. [PySceneDetect 0.7.3](https://github.com/Breakthrough/PySceneDetect/releases/tag/v0.7.3) documents periodic still-image exports whose spacing depends on scene duration. Its [open VFR issue](https://github.com/Breakthrough/PySceneDetect/issues/569) separately describes the difference between an actual frame ordinal and one estimated from time and average frame rate. These are other implementations, not confirmed TubeText defects.

## Example: one shot, several observations

Suppose an editor has a 10-second reference clip. These are entirely fictional frame observations, not a live product result.

| Observed frame time | Visible text |
|---:|---|
| 0.0 s | No price visible |
| 1.5 s | $29 |
| 3.0 s | $29 |
| 4.5 s | No price visible |
| 7.0 s | $29 |
| 9.0 s | No price visible |

What can the editor assert? The price is visible in the sampled frames at 1.5, 3.0 and 7.0 seconds. The first observed appearance falls at 1.5 seconds. It might have first appeared between 0 and 1.5 seconds; it might also have flashed before the first positive observation. Its exact onset, disappearance and continuous display duration are **not established**. Reporting the display duration as 5.5 seconds (7.0 minus 1.5) would silently include a frame where the price was absent.

Use this separation in the review sheet:

- `observedFrameTimes`: the actual media times associated with positive observations.
- `firstObservedAt` and `lastObservedAt`: observation boundaries, not confirmed onset or end.
- `verifiedDisplayIntervals`: only fill when a reviewer has checked the ranges on the exact version or an appropriate frame-level measurement establishes them; otherwise leave unknown.
- Keep an unobscured absence separate from a failed/unreadable observation. Do not infer that a few samples represent all visual content.

If a claim is repeated across several videos, keep observations tied to the individual video and its version. Never replace the source still time with its row index or convert a variable-rate clip's time into a supposed frame identifier using average FPS.

## Source-to-brief workflow

[TubeText Video Breakdown AI](https://apify.com/tubetext/video-breakdown-ai/output-schema) documents shot start/end, on-screen text, speech and measured cut information. [Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) documents similar creative fields. Such structured annotations can help identify where to review a claim. A shot range is not necessarily a verified continuous text visibility range. The public schemas do not establish that every frame was OCR-checked or that an overlay's exact display duration is measured. For timing-critical briefs, verify the original clip at the observation times and around transitions before making precise timing claims.

This guide uses static example data only. No video was downloaded or analyzed, no OCR or Actor run was performed, and no advertising or compliance result is guaranteed.

Published by TubeText Labs.
