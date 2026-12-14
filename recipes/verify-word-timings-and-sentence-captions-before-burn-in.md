# Check word timings and sentence captions before burn-in

A clip can render successfully without its requested captions. Before a batch render, check whether the selected renderer accepts word timings, sentence cues, or both. Then verify what appears in the delivered video.

## Why both fields matter

[Spawn #2309](https://github.com/Spawn-Backrooms/spawn/issues/2309) reports that a legacy clipper accepted timed `caption_words` without sentence-level `captions`, but the output had no captions. In the pinned revision, the [policy layer](https://github.com/Spawn-Backrooms/spawn/blob/c045c0b61069eb7f3891f482e8e96cb365bff31a/services/clipper-modal/spawn_clipper/policy.py#L809-L824) and [renderer branch](https://github.com/Spawn-Backrooms/spawn/blob/c045c0b61069eb7f3891f482e8e96cb365bff31a/services/clipper-modal/spawn_clipper/runner.py#L774-L826) use these fields differently. Don't assume that accepting a payload implies the renderer can display it. A proposed patch or unit test is not verification of captions in your installed build.

## Check the actual renderer and deliverable

1. **State the requested output.** A bare clip, sentence captions, and word-by-word highlights are different deliverables. A bare clip is valid when requested. A sidecar or a visible preview does not prove captions were burned into the exported frames.
2. **Match the inputs to that output.** Keep the approved sentence text, word timings, and clip revision together. Confirm the renderer supports the representation you send. For word highlights, verify the timed words match the approved text and cover the intended clip-local range. Treat absent, null, and empty cue lists according to that renderer's contract, not as interchangeable with valid cues.
3. **Preserve corrections.** If an editor changed the sentence text after the word timings were generated, don't overwrite the edits with stale word text. A sentence-only export is acceptable only if that fallback was requested or approved. Otherwise hold the requested highlights until the affected words can be aligned against the approved clip. Don't guess timing or rerun recognition just to fix a missing render field.
4. **Review the actual output.** Play a short approved fixture in the final file with any player subtitle overlay disabled. Look at where the first caption starts, an edited phrase, and the last caption. If the job reports success with no expected on-screen captions, mark the caption deliverable incomplete and inspect the inputs and renderer before another batch.

## Fictional acceptance cases

| Requested | Source state | Decision |
| --- | --- | --- |
| Bare clip | No captions | Accept if the video itself is correct. |
| Sentence captions | Words are timed but the chosen renderer still requires sentence cues | Hold until trusted sentence cues are supplied or a compatible path is verified. |
| Sentence captions | Approved sentence text exists; stale word text differs | Use the approved sentence cues, not stale highlights. |
| Word highlights | Approved text differs from timed words | Hold for targeted alignment, unless a sentence-only fallback was approved. |
| Burned-in captions | Inputs look valid; final video has no captions once overlay is disabled | Caption delivery failed regardless of render status. |

This checklist doesn't require TubeText or claim that any particular product uses these fields.
