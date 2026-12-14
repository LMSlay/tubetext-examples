# Check whether a saved summary matches the current transcript

A summary can accurately reflect the transcript used to create it, yet not reflect the transcript now selected for review. Say which of those claims you are making before someone reuses or sends the summary.

[Chatterbox issue #538](https://github.com/FgForrest/chatterbox/issues/538) describes a workflow strip that calls a summary outdated when a different transcript becomes preferred, while the summary card shows no warning because its original transcript has not changed. Those two checks answer different questions. The report is not evidence that every release or every summary is affected.

## Keep the source and the selection separate

1. Record the original item's ID, transcript source, transcript ID and revision with the summary. Separately resolve the transcript currently selected for that same item. Identical revision labels on two different sources do not make them the same input. If an ID or revision is missing, show that provenance is unverified rather than claiming a match.
2. Give the summary card, list or workflow step consistent language for the same claim. If the question is whether the summary matches the current selection, use the same comparison and refresh inputs wherever you display the result. A preference switch and an updated revision can each change the answer even if the original artifact remains readable.
3. Before reusing a consequential summary based on another input, review the differences and, where appropriate, check the relevant timestamp against the original audio you are authorized to access. Keep the original summary and its source. If a new draft is needed, create it separately from the approved transcript; don't rerun transcription just because a preferred source changed.
4. Keep manual edits, approval, and previous delivery separate from provenance. A source switch by itself should not overwrite edited text, invalidate a historical delivery record, expand access, or trigger a resend.

| Saved input versus current selection | Suggested label |
| --- | --- |
| Same item, source, transcript and revision | Matches current transcript |
| Same item, verified earlier revision or another verified source | Based on another transcript or revision |
| Missing provenance, or input points to a different item | Source not verified for this item |

If you use TubeText for transcription or a media analysis step, keep the input IDs and export version with any downstream summary. Check that both views agree when the selected transcript changes but the previous source does not. Also test a revision update, a missing source, and an edited summary that was already sent. A static comparison check does not prove your live application invalidates its cache or protects delivery history.
