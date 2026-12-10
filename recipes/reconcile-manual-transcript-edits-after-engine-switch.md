# Carry manual transcript corrections to a new ASR export

A new transcription engine can move cue boundaries, split a sentence, or already get a previously corrected name right. Keep the reviewed transcript available. Compare manual edits against the new draft before replacing anything.

## Save what the editor changed

For each edit, keep the media ID, language, old cue’s time range, original words, replacement words, and a little unchanged context. Keep the source and revised transcript versions separate. Match the same cut of the recording; two edits can share a title or URL but have different clocks.

Start by finding possible matches close to the old time, then compare the words and surrounding context. A reused cue number, or a time match alone, is not sufficient.

| Manual edit at old time | New draft | Suggested action |
|---|---|---|
| 12.000 s: Maya Chen → Maya Shen | 12.180 s: one “Maya Chen” candidate | Review the context and carry the correction if it’s the same mention. |
| 20.000 s: Acme Lite → Acme Light | 20.070 s: already “Acme Light” | Mark as already correct; do not insert the text twice. |
| 31.000 s: Aster Road → Astor Road | Same old phrase at 30.750 s and 31.220 s | Review the audio; the time alone cannot tell which mention was edited. |
| 40.000 s: K One → K1 | 40.100 s: “K Nine” | Review rather than replacing a different phrase. |

On a synthetic fixture with a ±400 ms search window, those rows produced one candidate, one already correct and two requiring review, with no writes. That tolerance is for this example, not a default. Split/merged cues and shifted source edits go to review if the matching context isn't clear.

Before publishing, count edits in each bucket, listen to the unresolved intervals, and export a new revision. Keep the earlier reviewed copy and the edit decisions so you can undo a bad match. When working with transcripts from a podcast or video API, keep this edit record separately from the raw export.

Related: [benchmarking transcript versions against a frozen reference](transcript-model-benchmark-frozen-corrections.md). For a public example of a provider migration followed by edit reconciliation, see [AutoLogger’s migration](https://github.com/kwcantrell/autologger/pull/466). This recipe uses synthetic text; no transcription service or Actor was run.
