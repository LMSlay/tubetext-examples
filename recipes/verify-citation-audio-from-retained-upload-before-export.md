# Verify citation audio from a retained upload before exporting

A transcript page can play a whole recording even when the “hear the quote” control or clip export can't find that recording. Check the exported citation itself. A successful full-length preview does not prove the clip uses the same audio, starts at the right moment, or is available to the intended reader.

In [Verbatim issue #42](https://github.com/Kapozux/_Verbatim_/issues/42), the reporter could play a retained local recording in the transcript page, but the citation clip failed. The two paths handled the retained file differently. This is a reported case, not a claim about all transcription tools.

## Start with a recording you own

Make a short synthetic recording with a different spoken label before, during and after the target. For example, a 30-second recording has “amber” at 6 seconds, “violet” from 12 to 15 seconds, and “silver” at 18 seconds. Upload it without a source URL. For a second revision, say a different word at 12 seconds; this catches systems that pick a wrong version even when the timestamps match.

Before testing, note the exact recording revision, the reference timeline, the expected range, and which users are allowed to hear and export it. Retaining audio for a workspace does not grant permission to put it in a shared document.

## Check the three paths separately

| Path | Evidence to check |
| --- | --- |
| Full playback | Open the result after upload processing has finished. Confirm the authorized retained revision is playable and the reference cue is at the expected time. |
| Citation preview | Click the quote control. Listen to the actual sound, confirm the quote and surrounding boundaries, and verify it came from the intended revision. A clip URL, response status or waveform alone is insufficient. |
| Exported citation | Open the final export with the same access the intended recipient will have. If it promises audio, verify the attachment or permitted link plays the intended clip. For links that expire, document the lifetime and test the expected behavior after expiry. |

Test the case with no external source and no temporary upload left. If your format uses a link instead of embedding audio, identify the expected authorized destination; a public file URL is not an acceptable substitute for a restricted recording. Test a denied role and an expired or removed result. In those cases, show the audio as unavailable rather than trying a different copy.

## What to do with a mismatch

- **Full playback works but quote preview fails:** Report the exact artifact and control internally, without circulating recordings, signed URLs or private IDs. Keep the citation text if allowed and mark audio unavailable. Re-transcribing isn't a fix for an audio lookup problem.
- **Clip plays but the quote is wrong:** Check the retained revision, trims and timeline. If the click refers to the original timeline but playback uses an edited file, verify the explicit mapping rather than copying the original timestamp.
- **Preview works but the recipient can't play the export:** Compare permissions and expiration with the intended handoff. Do not make a private recording public to pass the test.
- **Retention is off or audio was removed:** Keep the text-only citation if permitted. Don't rebuild the audio from an old upload, proxy copy, alternate identifier or remote source.

This guide is an acceptance checklist using fictional audio, not a patch or a claim that any clip-export feature has been tested live. Timed transcript text can help locate an excerpt; it does not establish the existence, contents, or sharing rights of the underlying audio.
