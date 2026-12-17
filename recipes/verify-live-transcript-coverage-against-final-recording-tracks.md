# Verify a live transcript covers the final recording before reusing it

A meeting can have a full-looking timeline even if live captions missed an entire audio track or stopped finalizing before the call ended. Compare finalized live text against the recording you intend to deliver, by track and time interval, before deciding how much to reuse.

## Two-track synthetic example

Both tracks use an agreed final recording clock from 00:00 through 03:00. For this fixture, expect speech across both tracks; real calls can include documented silence or intentionally excluded portions.

| Source track | Live transcript state | Reuse decision |
| --- | --- | --- |
| Local microphone | Finalized 00:00–03:00, matching the recorded microphone | Keep the reviewed cues. |
| Remote audio | Finalized 00:00–02:00, provisional 02:00–02:30, no live result after 02:30; speech continues until 03:00 | Keep 00:00–02:00. Validate or replace only the unresolved remote span. |

Looking at the latest cue across all tracks makes this appear complete at 03:00. A per-track comparison instead shows **5 of 6 track-minutes finalized** before verifying the unresolved remote minute. That's a duration-of-coverage check, not word accuracy, and in real audio the denominator must distinguish recorded speech, silence, absent audio and intentional exclusions.

## Verify and reuse

1. **Inventory the final recording.** Keep its revision, actual track IDs, bounds and clock offsets. Mark channel changes, interrupted tracks, muted intervals and simultaneous speech. If the recorder didn't capture required audio, that is a recording gap, not a missing transcription to retry. Do not assume every microphone has one speaker.
2. **Check finalized status and position.** Compare intervals per compatible track or against a verified mixed recording mapping. Use interval unions within each track to avoid counting overlapping cues twice. Spot-listen to identifiable phrases around the beginning and end, interruptions and known overlap. A live preview is not a finalized record; coverage also doesn't prove the speaker attribution is correct.
3. **Retain and fill selectively.** Keep original cue IDs and timestamps for reviewed segments. If the workflow supports it and the audio is authorized, review or process only the missing or provisional remote material. If you need a little neighboring context, keep it separate from the committed span; translate extract-local timestamps to source time once and check the seam for duplicates. Never substitute a repeated live provisional cue for verified content.
4. **Check the final merged deliverable.** Confirm the late remote phrase can be found and played at the correct time; independently check that the earlier reviewed phrases survived. If a tool cannot process just the gaps, record that limitation and the tradeoff before rerunning the whole recording. Separate the savings in processing time from changes in coverage and accuracy.

[meeting-transcriber #1117](https://github.com/pasrom/meeting-transcriber/issues/1117) asks about reusing live coverage and was open when checked. Its timing example came from one customized setup, not a general benchmark. This guide is a synthetic control and does not assert that TubeText ingests live streams, merges results or performs the illustrated retries. It can supply source transcript material for supported inputs.
