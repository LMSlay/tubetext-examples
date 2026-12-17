# Verify audio coverage before summarizing a partial transcript

A transcript response can be readable but incomplete. Before summarizing, compare the returned chunks with the intervals you asked to transcribe. Keep the prompt and successful chunks; retry only the missing parts if the interface you use permits it.

## Synthetic example: one missing minute

For a three-minute recording, request three half-open intervals with IDs for the same recording revision:

| Chunk | Source time | Initial result |
| --- | --- | --- |
| A | 0:00–1:00 | Transcript returned |
| B | 1:00–2:00 | No result returned |
| C | 2:00–3:00 | Transcript returned |

Coverage here is **2 of 3 intervals, or 120 of 180 seconds accounted for by returned chunks**; that's not a claim about word accuracy. A partial report should say **“The interval 1:00–2:00 was not available; findings cover the rest.”** Keep B as a gap, not empty speech. A detected silence can be recorded as a separate known status if you have evidence; it is not the same as a failed or absent result.

## Verify the retry and summary separately

1. **Classify the input.** Confirm the audio track exists before requesting transcriptions. Distinguish no audio stream, verified silence, and an expected chunk missing from a response. A successful audio probe alone does not prove transcript coverage.
2. **Reconcile by recording revision and chunk ID.** Don't use the number or order of returned results alone: a duplicate C must not count as B. Store the expected bounds and result status for each chunk. If windows overlap, count unique covered time, not the sum of durations.
3. **Retry just B.** Ask for the original interval or use an authorized extract covering it, if the workflow can do that. Keep existing A and C. If extracted audio restarts at 0:00, add the original extraction offset once; for example, B's local 0:08 maps to source 1:08. Reject a result from the wrong revision. Repeating the merge must not create another B.
4. **Verify the displayed report.** Use distinct synthetic phrases in A, B and C. In partial mode, B's phrase must not appear as a finding, and the gap notice must be visible. After accepting B, rerun the report with the same prompt and require B's cited evidence to point to its original playback time. Confirm the source manifest is complete before removing the gap notice. If the interface can't recover the interval, keep the report partial or ask for the missing input.

The checklist does not fix a vendor error, diagnose recording length, or assume any platform supports interval retries. TubeText may supply source transcript material for supported inputs; this example does not claim it retries another product's failures or guarantees completeness. No provider run was performed for this synthetic example.

[Codex #68686](https://github.com/openai/codex/issues/68686) reports an incomplete transcript response and explicitly asks for selective retry and disclosure of gaps. It was open when checked. A shorter sample worked for one reporter, but that does not isolate duration as the cause.
