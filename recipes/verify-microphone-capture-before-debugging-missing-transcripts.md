# Verify microphone capture before debugging a missing transcript

A flat microphone meter is a clue, not a diagnosis. The recorder might have captured usable speech even if the meter did not update. Conversely, a moving meter does not prove the transcription engine received the intended recording, or that the resulting text was pasted into the destination.

In [Hex issue #3983](https://github.com/anomalyco/hex/issues/3983), the reporter described intermittent dictation and said a flat visualization sometimes still produced text. That's a reason to test recording, transcription and delivery separately, not evidence that another app or the microphone caused the problem.

## Use one short, local test

Pick a non-sensitive test phrase, such as “violet seven, amber three,” with a short pause. Start a new attempt with the intended microphone selected. Record which device and app were in use, the approximate attempt time, and which stage you could actually inspect. If the app offers an authorized local recording preview, listen to the same attempt and check that the full phrase was captured. A separate voice memo may show the microphone works in that app; it doesn't prove dictation received the same recording.

| What you can verify for this attempt | What to check next |
| --- | --- |
| The local capture is empty or contains the wrong input | Check the recorder's selected device, permission, start/stop behavior and input route. A separate meter may listen to a different route. |
| Capture contains only part of the phrase | Check where capture begins and ends before assuming the transcription engine dropped those words. |
| The recording contains the whole phrase but the engine yields no result or an error | Check the transcription stage. Distinguish still processing, failed and unobservable; don't assume silence. |
| The engine produced the phrase but your target field stayed empty | Check text delivery, focus and permission in a blank test field. Don't re-record to debug a paste failure. |
| The phrase arrives but the meter was flat | Record a meter mismatch separately. Don't mark a successful attempt as a recording failure. |
| There is no way to inspect an intermediate stage | Mark it unknown. Do not upload private speech or expose diagnostic logs just to fill the gap. |

Compare a failed and successful attempt under the same settings, then change only one variable, such as the selected device. Keep a short local record of the observed stage without including actual private dictation or account details. If the app cannot show both capture and engine output, say what you know: for example, “No text arrived, and actual captured audio isn't observable.” That is more useful than guessing from the meter.

This is a diagnostic checklist for a fictional phrase and authorized local cues. It isn't a Hex patch, a claim about any app's internal recording path, or a recommendation to move recordings to a hosted service.
