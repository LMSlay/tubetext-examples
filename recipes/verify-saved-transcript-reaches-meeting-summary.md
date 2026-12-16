# Verify that a saved transcript reaches the meeting summary

Seeing text in a Transcript tab only proves that the viewer can display it. The summary may read a separate record, revision, or request. Check the handoff before recording or transcribing the meeting again.

## Test with two synthetic meetings

1. Create two test meetings with different facts, for example, A: “The team approved 17 blue sample boxes”; B: “The team postponed the trial until Thursday.” Put a second distinct fact near the end of each test transcript.
2. Save each transcript, then update one fact in A and save again. Record the selected meeting ID and its current transcript revision (or a local fingerprint of the synthetic text).
3. Regenerate from each meeting, switching between them at least once. If you control the integration, verify the meeting ID, revision, non-empty input, and presence of the early and late facts **at the summarizer input**, not just in the UI. If there is a cache, compare a cache hit with a fresh regeneration after the edit; inspect whether selection and revision agree.
4. Check that the summary reflects the right facts without importing facts from the other meeting or the prior revision. A normal summary need not quote either fact verbatim. To check end-to-end transport, run a separate controlled prompt explicitly asking for both synthetic facts. Do not log private transcripts or prompts; use synthetic text and keep production diagnostics limited to necessary internal metadata.

| Observation | What to check next |
| --- | --- |
| Input missing or empty, even though text is visible | Trace which stored transcript the summary reads and whether it finished saving. |
| Wrong meeting ID | Check whether switching views leaves an earlier selection in the summary action. |
| Correct meeting, old revision on a cache hit | Check whether reuse is keyed to the current transcript revision. |
| Correct version, late test fact absent from input | Check truncation, chunk selection, and prompt assembly before blaming the model. |
| Correct full input, summary still claims no transcript | Inspect the prompt/template, message roles, or model response. Delivery alone does not prove grounding. |
| Input unobservable | Report a UI-only result. Do not infer that text did or did not reach the model. |

This is a static QA checklist, not a test of Natively or proof of a root cause. The motivating [public report](https://github.com/Natively-AI-assistant/natively-cluely-ai-assistant/issues/857) describes saved text being visible while regenerated summaries say no transcript was provided.
