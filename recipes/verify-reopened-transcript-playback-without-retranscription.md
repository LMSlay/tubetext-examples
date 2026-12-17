# Verify a reopened transcript without paying to transcribe it again

A dashboard can show a saved transcript while the app quietly asks for it again. Verify three things independently: the reopened revision is the one you reviewed, a cue still seeks to the right audio, and no new extraction or transcription job was started.

## Two synthetic records

- **Completed:** episode E-17, audio revision A, transcript revision T-3. A cue begins at 14.2 seconds with the text “blue lighthouse.” An earlier draft said “blue light.” The revised audio actually says “blue lighthouse” at that time.
- **Missing:** episode E-18, no saved transcript. Opening the record may show an explicit transcription control, but it should not submit a new job until you choose it, if that is the intended product behavior.

Use synthetic media and an isolated workflow. The example is a checklist, not a test of ReaderPod or the TubeText runtime.

## Check the three outcomes

1. **Stored text:** Close and reopen E-17 from the saved list, including one cold app start. Identify the returned media and transcript revisions instead of comparing just episode titles. Verify the reviewed words and cue start/end times still match the saved export. An old draft that happens to have the same first line is not a pass.
2. **Playback:** Click the cue in the reopened view. Check that the player selects the intended audio and that playback is near 14.2 seconds, where the marker is audible. Choose the seek tolerance before testing. A correct stored timestamp does not prove that the UI used it, and a player may land slightly off because of buffering or seek granularity.
3. **No new processing:** Compare authorized test job counters before opening and after delayed work would have been queued. Check extraction and transcription separately, including server-side jobs if you can observe them. A media request during playback is not a transcription job; conversely, no request in browser DevTools does not prove the server queued nothing. If server-side activity is not observable, mark it unverified.

Add the missing-transcript record as a negative control. Reopen it without accepting transcription and check for zero queued jobs. Then verify the control can request only that episode in a test setup with spending disabled or a stubbed worker. Also check that an intentional new media revision does not silently reuse a transcript tied to an older edit. Keep the original review and export available.

If the stored transcript is sound and only playback is wrong, fix the media selection or seek path first. TubeText can supply source transcript material for its supported inputs; this checklist makes no claim that TubeText controls another reader’s cache, playback, or retry behavior.

[ReaderPod #459](https://github.com/alexj11324/readerPod/issues/459) describes the difference between back-end reuse and reopening a completed transcript in the native reader. It was open when checked. The maintainer reported a synthetic storage-path test, not proof of device playback.
