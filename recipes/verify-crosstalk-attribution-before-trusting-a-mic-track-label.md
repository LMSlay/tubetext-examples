# Check crosstalk before trusting a microphone track label

If a remote participant’s words appear under “Local mic,” check the same moment on both original tracks before changing speaker labels or rerunning transcription. A track label identifies where audio was captured, not necessarily who spoke.

## Review two aligned windows

1. Preserve the original tracks and the exported transcript. Record the recording version, the delivery cut, both track names, and the time range. If one track has been trimmed or shifted, establish the offset using audible landmarks. If the windows cannot be aligned, mark the attribution unresolved.
2. Listen to each track separately, then compare them. For the disputed words, check the timing, whether the mic picked up the same utterance from playback, and whether anyone in the room spoke over it. Check the recorder’s track routing if available. Use a second transcript only as a search aid: it is not independent audio evidence.
3. In the review copy, mark a duplicate only when the two windows and the recording context support the same utterance leaking between tracks. Keep a real reply, backchannel, or repeat even if the words match. If distinct speech overlaps, keep both. If the remote source is absent or too garbled to tell, keep the span and flag it for review rather than assigning it to the mic speaker by default. Do not identify or guess a person from their voice.
4. Log the time window, evidence, and reviewer decision. Keep the source audio and unedited export unchanged. If the destination cannot represent overlap or an uncertain label, include those details in a separate review note rather than silently dropping them.

| What the aligned clips establish | What to do in the reviewed copy |
| --- | --- |
| One utterance, captured twice through leakage | Mark the repeated capture as a duplicate, keeping the confirmed source |
| Same words said twice, or an audible reply | Keep both occurrences |
| Different people talking at the same time | Preserve the overlap |
| Only the text matches, the clocks disagree, or the source is unclear | Leave attribution unresolved |

**Field report:** [Diarscribe issue #2](https://github.com/cgint/diarscribe/issues/2) records a dual-track case where remote speech leaked into the mic track and remote-track transcription errors made it harder to match. The reporter found that bridging some gaps did not resolve all spans. The [versioned project README](https://github.com/cgint/diarscribe/blob/9260229/README.md) describes its separate mic and remote sources. This is a manual review checklist, not a demonstrated fix or a claim that a TubeText tool can diagnose crosstalk.
