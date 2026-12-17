# Verify transcript chunk coverage before summarizing

A list of three results is not necessarily the three results you requested. Compare stable chunk IDs and their time ranges before combining transcripts or asking for a summary.

Use an owned synthetic clip, or test only the result-handling logic with this manifest:

| Chunk | Source interval | Expected result type |
| --- | --- | --- |
| A | 00:00–00:20 | Speech |
| B | 00:20–00:40 | Confirmed silence |
| C | 00:40–01:00 | Speech |

- For media with **no audio track**, report that separately from a recognized silence interval. For unreadable or unsupported audio, report that separately too; no transcript is not evidence of silence.
- For audio that does decode, record the expected IDs, start/end times, and result status per ID. Count a validated result explicitly marked silent as covered. A missing result, error, or empty response with no verified silence is not covered.
- Test reordered results and a misleading equal-count case: `A, A, B` contains three entries but lacks `C`. Flag duplicates and unexpected IDs; do not rely on list order.
- If the workflow supports resuming, retry only missing or failed IDs where allowed, keeping the same audio revision, original timestamps, retained successes, and cost limits. Inspect existing results first so a delayed result or duplicate retry doesn't silently inflate coverage.
- If a partial summary is permitted, state the uncovered ranges before the summary and make no claims about them. Otherwise hold the summary until coverage is confirmed. Complete coverage does not itself guarantee transcript or summary accuracy.

Static fixture only. [Codex issue #68686](https://github.com/openai/codex/issues/68686) reports a batch error with recorded audio; a similar message on media without an audio track does not prove a shared cause. No app run or vendor fix was verified.
