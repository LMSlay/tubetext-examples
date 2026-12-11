# Catch a gap in the middle of an otherwise complete transcript

The final cue can match the recording and the middle can still be missing. In [one documented workflow issue](https://github.com/getcommunityone/open-navigator/issues/3257), a completed meeting transcript omitted a stretch of public comment that two other transcripts included. Run status and the last timestamp answer different questions from “did we capture this passage?”

## Compare only aligned versions

1. Match the recording and edit/revision, audio track and language. If one reference is clipped, record its offset and coverage; if the edit or timeline is unknown, stop and report that the comparison isn't available. Verify at least two audible landmarks for suspected drift. Convert times to the same units. For WebVTT, use the [cue timing syntax](https://www.w3.org/TR/webvtt1/#webvtt-cue-timings), not line numbers.
2. Within the shared time window, merge overlapping cue intervals separately for the result and reference. Subtract result coverage from reference coverage. Flag sufficiently long **continuous unmatched intervals**, not the sum of small gaps across a recording. Use a small alignment tolerance chosen for your data. Exclude music, applause, captions without speech, and translated or otherwise incompatible tracks from speech evidence.
3. Listen to the flagged range in the original, including a short boundary on either side. The reference may omit speech or put it at the wrong time. A gap in both tracks is not proof of silence; mark it as unverified unless you checked the audio. No reference means “not checked,” not “passed.”
4. Keep the first result and record each suspect range and evidence. If a targeted retry is supported and authorized, isolate only the confirmed missing passage, keep original timeline offsets, and check the join before replacing any text. If you cannot recover it, mark the delivery incomplete rather than silently certifying it.

| Fictional cue intervals, seconds | Expected check |
|---|---|
| Reference `0–45, 60–135, 165–220`; result `0–45, 165–220` | Same final cue; flag 60–135 for listening |
| Both have only `0–45, 165–220` | No reference-backed mismatch; middle remains unverified |
| No reference available | Not checked |
| Reference union yields a 60-second uncovered passage despite overlapping cues | Flag it once |
| Two disjoint 44-second passages | Do not combine them into an 88-second gap |
| One-second boundary difference | Below this fixture's threshold |
| Reference from an earlier edit | No valid comparison |

The fictional threshold above is 60 seconds, used to demonstrate the logic rather than to detect every quality problem. This is a check for existing timestamped exports, not a promise that any Actor automatically detects or repairs missing speech. No media or transcription provider was run for these examples.
