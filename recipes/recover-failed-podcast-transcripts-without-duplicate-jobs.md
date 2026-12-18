# Recover a failed podcast transcript without starting a duplicate job

A recording can still have no transcript after the queue says it was delivered. The queue acknowledgement, the transcription attempt, and saving the result are separate events. Treat them separately before deciding what to retry.

## Check the old job first

1. Keep a durable key for the recording ID, audio revision, and transcript options. For example, a remixed episode or a change to speaker-label settings should not accidentally reuse a different result. Store the existing run or provider job ID as soon as it is known, with the attempt count.
2. If a result already exists for that key, reuse it. If a job is running, wait for it. If it finished successfully, retrieve and validate the existing output, then repair the missing result pointer. Neither case needs a new transcription. On Apify, use [Get Run](https://docs.apify.com/api/v2/actor-run-get) and the run's dataset ID to check the stored output; nonempty, usable results are not guaranteed by the run status alone.
3. If submission timed out before a job ID came back, mark the outcome **unknown**. Reconcile using a provider-supported idempotency key or look up the original attempt if the provider offers that. Don't assume issuing the same request repeatedly is safe, or that Apify accepts an idempotency key for starting a run.
4. Retry a **known, retryable failure** only within a configured attempt and age limit. Claim the retry atomically by the durable key so a scheduled sweep and a duplicate delivery cannot both start a new job. Use backoff and keep the terminal failure visible. Explicitly acknowledged messages will not be redelivered by [Cloudflare Queues](https://developers.cloudflare.com/queues/configuration/batching-retries/#explicit-acknowledgement-and-retries); if you acknowledge a failed delivery, the persisted retry state and sweep must be able to recover it.
5. If audio is missing or unreadable and won't recover without a new upload, record that reason and stop starting jobs. A download or provider attempt may have a cost even when no transcript was saved; check the applicable cost rather than assuming a failed job is free.

## Expected decisions in a synthetic fixture

Example policy: at most three starts per key, including the initial start, and at most 24 hours since enqueue. These are illustrative limits.

| Existing state | Next action | New starts |
| --- | --- | ---: |
| Transcript already saved for this revision and options | Reuse | 0 |
| Provider job still running | Poll the same job | 0 |
| Successful job, usable output, local pointer missing | Fetch and save the old result | 0 |
| Start reply timed out, job existence unknown | Reconcile before starting another job | 0 |
| First job definitively failed with a transient error; two consumers see it | One atomic claim can schedule a replacement | 1 |
| Permanent failure or attempt/age limit reached | Record terminal reason | 0 |
| Successful status but empty output | Validate cause; don't silently mark done or immediately resubmit | 0 |

[Rabble Radio issue #1035](https://github.com/rothgar/rabble.radio/issues/1035) is a concrete example of the missing recovery path. This is a generic workflow checklist, not a patch to that project. [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) is an optional transcription input for supported, authorized podcast sources; your caller owns the job ledger and recovery policy. No provider or Actor was run for the fixture.
