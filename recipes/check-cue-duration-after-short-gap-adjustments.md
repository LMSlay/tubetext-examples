# Check subtitle cue durations after short-gap adjustments

Subtitle post-processing may lengthen a cue slightly to avoid a distracting flash of empty space. But a signed gap is not always silence: a negative gap indicates that two cues overlap. Clipping a cue to the next start without checking the sign can reverse its timestamps. An [open WhisperX pull request](https://github.com/m-bain/whisperX/pull/1548) reports such a case. The discussion motivates an export acceptance check, not an assertion that the proposed fix is merged or that another service has the same bug.

## Separate timing validity from optional editorial changes

For caption or subtitle WebVTT tracks, the [W3C WebVTT specification, cue timings](https://www.w3.org/TR/webvtt1/#webvtt-file-structure) requires starts to be in nondecreasing order and each end to be strictly later than its own start. Caption cues may overlap. A technically valid time range is not proof that the corresponding speech has been transcribed or aligned correctly.

For every cue, keep the original ID (if present), start/end and text. Test each cue independently and compare it with the previous cue's start. Inspect the actual audio and intended display for overlaps. Do not automatically delete or shorten text merely because two valid intervals intersect.

## Fictional time fixtures

All values below are seconds. As an illustrative house editorial rule only, suppose an editor may extend a cue across a *positive* silence gap of at most 0.5 seconds. This example is not a requirement of the WebVTT format and not an automatic repair recommendation.

| Cue start | Original end | Next start | Gap (next start minus end) | Result under illustrative rule |
|---:|---:|---:|---:|---|
| 1.0 | 3.0 | 2.8 | -0.2 | Preserve original end; review overlap |
| 2.0 | 4.0 | 1.5 | -2.5 | Preserve original end; separately flag order of starts if these are consecutive cues |
| 4.0 | 5.0 | 5.0 | 0 | No change |
| 4.0 | 5.0 | 5.4 | +0.4 | Possible extension to 5.4 after editorial review |
| 4.0 | 5.0 | 5.5 | +0.5 | Possible extension to 5.5 after editorial review |
| 4.0 | 5.0 | 6.0 | +1.0 | Leave gap unchanged |
| 2.0 | 1.5 | 4.0 | — | Invalid duration; quarantine for review |
| 2.0 | 2.0 | 4.0 | — | Invalid zero duration; quarantine for review |

The second row illustrates the danger of using the next cue's start as a replacement end: an originally positive 2.0-second span would become negative. Preserve the source values while investigating; do not fabricate a replacement timestamp. If the starts are in the wrong order, correct output order only after confirming that the intended chronological order and cue identities are preserved. Equal starts are permitted; touching or overlapping intervals are not automatically errors. If next start or source duration is unknown, don't invent a silence interval.

## Export acceptance

- Preserve the unedited timecoded source and a distinct edited version.
- Validate finite, nonnegative offsets, positive duration and chronological start ordering after any transformation, including serialization to millisecond precision. For example, a short positive sub-millisecond source interval rounded to identical serialized endpoints requires review.
- Keep a separate flag for legal timing overlap and a separate flag for invalid duration or order. Verify known media duration when available; an end beyond the actual media is a delivery concern even if the interval alone is positive.
- Verify alignment by listening to the authorized media at the affected times, including overlaps and boundaries. Inspect the target player's rendering, text placement and readability. A structural timing check alone is not a complete subtitle quality or accessibility test.

The [TubeText Podcast Transcript input schema](https://apify.com/tubetext/podcast-transcript/input-schema) documents optional WebVTT export (`includeVtt`) and optional timestamped segments (`includeSegments`). Those artifacts can be inputs to a customer's separate acceptance check. This guide does not establish that the Actor performs the gap adjustment, fixes timestamps, preserves all simultaneous speakers, or guarantees standards conformance. Confirm the media edition, language and exact exported format before evaluation.

*TubeText Labs · Fictional timing examples, no live transcription or player test. Product usage may incur fees.*
