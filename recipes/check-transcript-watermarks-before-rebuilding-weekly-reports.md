# Check transcript watermarks before rebuilding a weekly report

A successful transcript run does not prove your weekly digest included those transcripts. If new audio has already been transcribed, identify which downstream stage missed it before paying to run speech recognition again.

## Compare three checkpoints

| Checkpoint | What to record |
| --- | --- |
| Transcript delivery | Completed run and exact output dataset, expected source IDs, transcript revision, and usable rows |
| Topic processing | Last successful run, exact input manifest or processed-through timestamp plus a tie-breaker, schema version, and missing IDs |
| Published digest | Edition date, immutable publication revision, input snapshot, and the number of accepted transcript IDs represented |

Don't use the newest timestamp alone to declare the batch complete. A row for Tuesday doesn't prove all of Monday arrived, and a corrected transcript may be newer even if the underlying episode is old. Use stable IDs plus revisions; if the source only provides a timestamp watermark, include the boundary again on retry and deduplicate.

## Fix the stage that actually failed

- If the expected transcript is missing or unusable in the completed dataset, investigate extraction for that source ID. Don't restart the whole batch by default.
- If the transcript exists but topics are missing, check the downstream scheduler, schema, and logs. Reprocess the **existing rows** that are missing from the topic output before requesting another transcript.
- If topics are ready but the published edition lacks them, identify the edition snapshot. If previous editions must be preserved, append a labeled correction or route late data under your documented editorial policy. Don't silently replace a historical digest.
- Serialize writes and check exact IDs before publication. A retry that sees already-published IDs and revisions should do no new public work. Keep a schema failure distinct from a valid batch containing zero topics.

For existing TubeText runs, use [Apify's API guide](https://docs.apify.com/api/v2/getting-started) to read the run and its results separately. Do not start a new Actor to recover a downstream table.

[Open Navigator #4582](https://github.com/getcommunityone/open-navigator/issues/4582) describes this mismatch: transcripts arrived, but some editions missed topics, and a later comment identified a stale schema as well as a scheduling gap. This guide explains how to isolate the broken stage using synthetic cases; it does not fix or test that project.
