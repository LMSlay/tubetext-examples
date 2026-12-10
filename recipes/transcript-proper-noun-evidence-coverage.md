# Count which transcript name corrections your evidence can support

To check names in a transcript you already have, audit the saved cues before paying to transcribe again. A name list can establish how somebody's name is spelled, but not which person was mentioned in ambiguous audio. Score evidence coverage separately from correction accuracy.

The [three-row JSONL fixture](assets/transcript-proper-noun-evidence-fixture.jsonl) is fictional. `reference` is the answer key, not an input to the correction step. Evaluate on held-out cases when comparing systems.

| Cue | What the evidence supports | Expected action |
| --- | --- | --- |
| case-1 | The agenda and a listening check identify the same place. | Change South Port to Southport. |
| case-2 | Two names fit; the audio and directory don't resolve which. | Flag for review; don't silently rewrite. |
| case-3 | Already correct; a name list is irrelevant. | Leave unchanged. |

Report these separately: **2 known errors**, **1 supported edit**, **1 unresolved error**, **1 correct control**. Resolving the first cue is one verified correction, not proof that all name errors are fixable. The first two counts use the answer key for scoring; a real production audit may discover only some errors. Track wrong edits on the correct control as well.

Apply accepted text edits only to the identified cues. Keep their cue IDs and start/end milliseconds unchanged, preserve the original transcript, and record the evidence for each edit. If an edited line is longer, review readability separately; do not silently retime it. See [checking a technical term against audio evidence](verify-caption-technical-term-without-changing-speech.md).

Offline fixture checks: three unique cues; one replace, one review, one keep; each end exceeds its start. No source audio, paid run, reference corpus, ASR accuracy claim or customer data.
