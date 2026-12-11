# Check an SRT file when the attachment preview is blank

A chat or document viewer may show a subtitle attachment as a generic file. Before rerunning transcription or converting the file, check what was actually delivered.

1. Download the original attachment. If the download is a sign-in page, an HTML error, or zero bytes, resolve delivery or access first. Renaming the file won't fix it.
2. Open the downloaded file in a local plain-text editor or import it into a subtitle editor. For SRT, spot-check that cues have a number, a start/end time, and caption text. If you are checking JSONL instead, confirm that each nonblank line parses independently as JSON.
3. Check a few cues against the source, including a late cue. A readable file is useful evidence that preview support is the issue, but it does not prove the subtitle covers the whole recording.
4. Keep the original SRT as the file to import. If a reviewer needs an inline preview, attach a separate TXT excerpt containing the clip name and the cue times. Label the excerpt as a preview, not the full subtitle. Don't send a preview of private speech to anyone who is not already authorized to read it.

| What you downloaded | Next action |
| --- | --- |
| A nonempty SRT that opens locally, but the chat preview is blank | Keep and import the SRT; share a TXT preview only if needed |
| A webpage asking you to sign in | Fix permission or fetch from the authorized source |
| A file with an invalid timestamp or no usable cues | Verify the original export; correct or re-export before delivery |
| An SRT with valid cues only through the first few minutes | Verify duration and speech coverage independently |

[This attachment viewer issue](https://github.com/efrizalde/koko/issues/331) describes valid subtitle and JSONL files without inline text previews. The observations apply to that viewer; don't use the MIME label alone to judge file validity. The table uses static examples, with no hosted calls or claim that every viewer behaves the same way.
