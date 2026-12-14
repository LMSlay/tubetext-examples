# Check filtered subtitle cues before labeling a caption file “no dialogue”

An SRT or VTT with zero readable cues tells you about that export, not necessarily the audio. In [Whisper-Pro-ASR #58](https://github.com/ventura8/Whisper-Pro-ASR/issues/58), the reporter described 37 empty cues in an episode and a standalone period displayed for 29 seconds. [The proposed change](https://github.com/ventura8/Whisper-Pro-ASR/pull/59) also discusses an all-filtered placeholder. That is a writer behavior, not independent evidence of silent audio.

## Decide what to deliver

1. Identify the exact delivery media revision, audio track/language, and affected time range. Keep the original SRT/VTT and any available pre-export segment results. An earlier cut or a different audio track cannot clear the delivery file.
2. Compare segment output before and after filtering. Record which time ranges became blank or were suppressed and why, if the tool exposes that information. Keep numbering contiguous in an edited SRT without renumbering the timeline or stretching neighboring cues across gaps.
3. Review the matching audio at the affected ranges, starting with the longest or any where pre-export text disappeared. If some spans were never checked, report that explicitly. Listen to the full scoped range before declaring that range has no speech.
4. Preserve meaning-bearing non-speech cues such as music or sound descriptions where your delivery requires captions. A punctuation-only artifact can be removed after review; a blanket “symbols only” filter can also erase an intentional music cue. [W3C caption guidance](https://www.w3.org/WAI/media/av/captions/) distinguishes speech and relevant non-speech information.

| Evidence | Delivery status |
|---|---|
| Empty file or generated “no dialogue” placeholder; audio unchecked | Unknown; do not publish the placeholder as a factual caption |
| Speech audible where the export lost text | Missing captions; recover the existing usable text or correct the affected range |
| Text exists in a known-good artifact for the same track and cut | Repair or re-export from that artifact, then preview in the delivery player |
| Reviewed scope has no speech but includes relevant sound | No speech in the reviewed scope; retain the applicable sound cues |
| Reviewed scope has no speech and no relevant captionable sound | Record the verified range in QA notes; follow the destination's rules for empty tracks |

## Static example

A cue at 00:01:12–00:01:41 contains a period. If review of the matching delivery audio reveals speech, the fix is not just to hide the period. Restore accurate captions for the affected speech. If the cue was output noise and there is no captionable audio in that range, remove the cue without changing the times of adjacent captions.

This is an export QA checklist, not a test of an editor, a claim about any transcription provider, or a reason to pay for another full run. If no usable source text exists and speech is confirmed missing, correct or regenerate only the affected span when your workflow supports it.
