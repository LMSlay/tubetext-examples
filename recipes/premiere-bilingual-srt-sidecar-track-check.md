# Verify both language sidecars after exporting captions in Premiere

If both languages are visible in the timeline but delivery includes only one SRT file, check the selected caption track and the export type before reimporting or retranscribing anything. [Adobe's export guide](https://helpx.adobe.com/premiere/desktop/render-and-export/export-files/export-caption-tracks.html) documents one caption stream per SRT sidecar. With multiple tracks enabled, the default can be the lowest-numbered track, not the language you intended to send.

1. Preserve the two reviewed subtitle sources. Keep each language in its own native caption track if the recipient needs to edit it independently. If you also make graphics or titles for a stylized version, keep that as a separate delivery. Visible text alone doesn't prove the native caption export included it.
2. Select the intended track during sidecar export. Export each language separately as, for example, `lecture.en.srt` and `lecture.zh.srt`. Inspect the export control instead of trusting the filenames or assuming both enabled tracks become one file.
3. Open both files as text or reimport them into a scratch project. Compare the text and time range against each approved source and spot-check a corrected cue. A row count match can still conceal two copies of one language. Don't assume SRT retains graphics, independent language layers, or word-level highlighting.

## Sample handoff check

Both expected files contain two cues starting at 1,000 ms and 3,400 ms. Those counts and times alone let the wrong file pass.

| Delivery | First reviewed EN cue | First reviewed ZH cue | Result |
| --- | --- | --- | --- |
| Two distinct sidecars | Open the settings. | 打开设置。 | Matches this sample |
| Chinese filename, English text inside | Open the settings. | Open the settings. | Wrong language track |
| Video with both lines baked in, no SRT | Not present as a file | Not present as a file | Viewable, not the requested sidecar delivery |

If a recipient asks for a *single bilingual file*, confirm they want one stream with both languages as text in each relevant cue. Keep the separate originals so subsequent edits can still target one language. For frame-level timing checks, see [short captions on the Premiere frame grid](premiere-short-caption-vs-frame-grid.md).

The handoff examples are synthetic; no Premiere project or transcript service was run.
