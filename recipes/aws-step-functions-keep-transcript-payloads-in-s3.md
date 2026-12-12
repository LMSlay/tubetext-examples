# Keep long transcript payloads out of AWS Step Functions state

If an already completed transcript export is large, pass a small reference through AWS Step Functions instead of passing the transcript itself. The [service quota](https://docs.aws.amazon.com/step-functions/latest/dg/service-quotas.html) is 256 KiB (262,144 UTF-8 bytes) for task, state and execution input or output. Count the serialized bytes, including field names and escapes. A fixture with 88,017 characters occupies 264,017 bytes.

This is a static recipe with fictional data. It does not start an Actor, deploy AWS resources, or run a live TestState call.

## Read and stage outside the state payload

1. Supply the exact completed [Apify run ID](https://docs.apify.com/api/v2/actor-run-get) to a worker, such as Lambda where your workload fits. Confirm the run and expected dataset before reading [its existing results](https://docs.apify.com/api/v2/actor-run-dataset-items-get). Use a credential only in the worker's private configuration. Do not call a run-start endpoint to recover a failed import.
2. Read the raw data in the worker with bounded pages and verify expected JSON, response status, order and pagination. Keep failed and missing-caption rows distinguishable from results with usable text. If using page objects, finish and reconcile all pages before committing the manifest.
3. Write verified bytes or an immutable manifest to private S3. Pass only a small object reference and integrity metadata back to the state machine, for example `runId`, `objectKey`, `versionId` (if applicable), `byteSize`, and `sha256`. A worker can later read the bytes directly; putting a full S3 response back into state reintroduces the limit.

[Step Functions error handling](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html) documents `States.DataLimitExceeded` for oversized connector and state outputs. Don't rely on a downstream `ResultSelector` to rescue an oversized connector response, or on `States.ALL` to catch this error. State history and log retention are separate from the quota; keep transcripts and secrets out of both.

## Recover storage without starting another run

Use an identity scoped to the exact source snapshot. With [S3 conditional writes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html), only create an absent object (`If-None-Match: *`). If the precondition fails, reuse the existing version only after verifying the bytes match; a conflict needs review, not overwrite. For a retryable storage conflict, retry storage only within a bound. Do not emit a successful reference if the write or verification failed.

Use fictional data for offline mapping, or [explicit TestState mocks](https://docs.aws.amazon.com/step-functions/latest/dg/test-state-isolation.html) where supported. AWS execution, worker, S3 and Apify costs are separate. This layout avoids a large payload; it does not make execution free.

Fifteen offline checks covered UTF-8 boundaries and escapes, exact run, terminal state, partial HTTP response, malformed JSON shape, failed storage, bounded storage-only retry routing, replay and conflicting bytes. No paid or production run was performed.
