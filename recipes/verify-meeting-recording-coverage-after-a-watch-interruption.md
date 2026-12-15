# Verify meeting recording coverage after a watch interruption

A saved first clip is good news, but it does not prove the rest of the meeting was recorded. Check capture coverage before ordering a transcript or combining files.

1. **Establish the expected interval.** Use the start and end of the portion you were authorized to record. Record the approximate interruption and any manual restart. If you cannot establish the intended interval or align the clips to a shared timeline, label coverage unverified.
2. **Check the files independently.** Preserve the originals. Confirm each clip is playable and identify its source start and end using reliable timestamps and known events where available. Do not treat a recording indicator, a resume message or a file name as evidence of newly recorded audio. Check near both sides of the interruption. File coverage is not proof that speech inside the file is intelligible.
3. **Account for gaps and overlaps.** Put the verified clips on the shared timeline. Mark missing intervals and retain any uncertainty about their boundaries. Do not close the gap by silently moving the second clip earlier. An overlap can contain duplicate speech; confirm it before stitching.
4. **Choose the transcript scope.** If authorized, transcribe the verified segments and report known gaps separately. If an independently recorded and authorized copy covers a gap, verify alignment and the right to use it before filling it. Re-running transcription cannot recover audio that was never captured.

| Evidence | What to report |
| --- | --- |
| Only the pre-interruption clip can be verified | First portion saved; post-interruption recording not verified. |
| Two verified clips leave an interval between them | Recording resumed; gap remains. |
| Recorder said it resumed but no new playable audio was verified | Resumption unverified, not gapless. |
| Verified clips cover the intended interval with no known gap | Timeline coverage verified for that interval; audio clarity still needs checking. |

**Example:** In a fictional one-hour meeting, a playable clip ends at 00:20:00 and a second begins at 00:25:00 on the shared timeline. Report 00:20:00–00:25:00 as uncovered. Concatenating both files can produce a playable 55-minute file, but it cannot document what happened in those five minutes.

[VivaDicta issue #441](https://github.com/n0an/VivaDicta/issues/441) reports a saved first segment and missing automatic restart after a watch interruption. That report was not reproduced. [Apple’s audio interruption guidance](https://developer.apple.com/documentation/AVFAudio/handling-audio-interruptions) describes session handling, not proof of capture after resumption. The timeline checks used 12 synthetic cases; no actual meeting audio was read or recorded.
