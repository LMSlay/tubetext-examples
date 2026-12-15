# Verify caption corrections with an independent audio reference

A spelling or wording suggestion from a second transcription is a lead, not a correction. Compare it with the actual recording at the flagged time. Keep the approved caption and its timing until you have evidence to change them.

[MulmoCast issue #121](https://github.com/receptron/mulmorecast/issues/121) describes Japanese panel mishearings that can persist when a correction stage only sees the same Whisper transcript. The proposal is to use an optional independent audio-derived reference while retaining the existing timing. This is the reporter's experience, not a benchmark for either model or a tested integration.

## Review only what changed

1. Identify the exact recording, audio track or language, cut, cue ID, and surrounding cues. An alternate dub, trimmed clip, or edited podcast can be a different reference even when its filename looks right.
2. Use the already approved audio and any existing alternate transcript derived independently from it. A paraphrase of the first transcript is not an independent signal. Don't send the recording to a second service or retain a new transcript without authorization.
3. Listen to each flagged span, including nearby words. For names or specialized terms, use an approved spelling list when it applies. If the source stays unclear, keep the approved wording or mark the uncertainty for review; agreement between models does not prove accuracy.
4. Record the proposed wording, cue ID, and reason. Change only text when the reviewed words fit the existing cue. Re-time separately if the change would otherwise put words under the wrong speaker or move them out of the spoken interval. Preserve an unchanged copy and identify the revised export.
5. Open the delivered file with the correct video or audio, seek to the exact cue, and check spelling, speaker, sync, clipping, and nearby cues. Verify that untouched cues did not move. If used, cache only an authorized reference scoped to the exact source revision and retention policy.

## Synthetic acceptance checks

These are decision examples, not a comparison of models or a live transcription run.

| Fixture | Expected decision |
| --- | --- |
| Independent transcript suggests a term and the audio confirms it | Accept text-only correction if the timing still fits |
| Second text is just a rewrite of the first transcript | Do not count it as independent evidence |
| Models disagree and the speech is inaudible | Hold the correction for review |
| Both models agree but contradict audible speech | Use the recording, not agreement |
| Reference was generated from a different cut | Match the exact source before comparing |
| Reference is for the commentary or dubbed track | Find the intended track |
| Proper name is audible and an approved glossary confirms spelling | Correct the name without shifting the cue |
| Longer correction crosses a verified speaker boundary | Review timing and attribution separately |
| Match is close but points to a different repeated phrase | Pass the time and surrounding words check before editing |
| Audio is not approved for second-provider processing | Do not upload it |
| Old cached reference points at a replaced revision | Do not reuse it for this version |
| Candidate export shifted an untouched cue | Hold the export and inspect the diff |

A passing review shows exactly what changed and why, and separately verifies that changes to timing were intentional.
