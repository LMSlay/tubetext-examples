# Keep completed transcripts available when report generation fails

A transcript and a generated meeting report are separate outputs. If the speech-to-text step succeeded, an optional summary or formatted report should not hide the approved transcript or require another upload.

1. Use an authorized or synthetic meeting with several known speaker turns. Save the completed transcript and identify its meeting and revision. Run a control with no report and verify that an authorized reader can copy or download the same text in order.
2. Simulate failure only in the optional report stage. Refresh the page and reopen the same meeting later. Check that the transcript remains available and unmodified, while the failed report is clearly identified. A previous valid report, if retained, should remain downloadable and be labeled with its revision.
3. Download the transcript and inspect speaker labels, turn order, and special characters. Compare it to the approved original rather than the generated report. Check that an unauthorized reader cannot obtain the transcript, and that incomplete or canceled output isn't described as final.
4. If the product offers a report retry, request it explicitly once and verify that only report generation runs. Copying or downloading an existing transcript shouldn't trigger another upload, transcription, or report charge. Check job records before drawing conclusions about costs.

[meeting-transcriber issue #10](https://github.com/lephuthuc2001/meeting-transcriber/issues/10) describes a workflow where a report failure hides a completed speaker transcript. This is a static acceptance checklist, not an independent reproduction or release claim.

*TubeText*
