# Check whether exported SRT includes the saved caption edits

A review preview may display an unsaved correction while export reads the last saved caption track. An export may also come from the transcript rather than captions. Before rerunning transcription, check one changed line and one deliberately deleted cue in the delivered file.

## Verify the saved track and the export together

1. Note the project, sequence, caption track, and language. Save the review changes, then reopen the same sequence and confirm the edit and deletion. If reopening loses an edit, fix the save or track selection first.
2. Export from the intended caption track and range. In Premiere, [Adobe documents caption track and sidecar export](https://helpx.adobe.com/premiere/desktop/render-and-export/export-files/export-caption-tracks.html) separately from [transcript export](https://helpx.adobe.com/uk/premiere/desktop/render-and-export/export-files/export-transcripts.html). Check the actual command in your editor; names and draft behavior vary.
3. Open the delivered SRT, not the project preview. Compare expected text and time ranges; compare a stable cue ID in your review manifest if you have one. SRT sequence numbers can be reassigned after deletion, so they are not durable review identifiers.

| Synthetic check | Expected after review | File that still shows old state |
| --- | --- | --- |
| 00:00:02,000–00:00:04,000 | “Gate **four** is open.” | “Gate **for** is open.” |
| 00:00:05,000–00:00:06,000 | Deleted filler; this cue is absent. | “Uh.” still appears. |
| 00:00:08,000–00:00:09,500 | “Bring the red card.” stays unchanged. | Presence alone does not confirm either edit. |

The delivered file passes this sample only if it includes the correction, omits the deleted cue, and keeps the unchanged cue at its expected time. If the saved track is right and the file is not, export that track again with a new filename and check the actual bytes or cue content before replacing the handoff.

This example is invented. It doesn't claim a particular editor exports unsaved changes or require a paid transcription call.
