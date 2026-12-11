# Recover late-finishing Apify transcript runs in Windmill without starting another run

If a Windmill flow missed a completed TubeText batch, check the existing Apify Run ID before scheduling another transcription. You can recover the existing dataset without starting a new Actor run. This is a read-only recovery recipe, not an importable Windmill flow or a live integration test.

## How a run can disappear from a completion poll

Windmill Hub's [Apify Actor Run Trigger](https://hub.windmill.dev/scripts/apify/23792/actor-run-trigger-(for-polling)-apify), revision 23792, reads a single page filtered to selected terminal states and remembers the first Run ID on that page. When it finds the previous ID, it emits the entries ahead of it. [Apify's run list](https://docs.apify.com/api/v2/actors-runs-get) sorts the requested descending page by **start time**, not completion time.

| Run | Started | Finished |
| --- | --- | --- |
| A | 09:00 | 09:40 |
| B | 09:05 | 09:10 |

After an initialized poll observes B, it remembers B. At 09:41 the list is B, A, so A can be left out even though it just finished. A capped page can also hide older runs, and the first poll and configuration changes intentionally establish a baseline rather than backfill. The trigger cursor isn't confirmation that the downstream destination got the subtitles.

## Recover one known run

1. Fix the Actor identity, for example [TubeText Instagram Reels Transcript](https://apify.com/tubetext/instagram-reels-transcript), and inspect the **exact** recorded ID with [Get Actor run](https://docs.apify.com/api/v2/actor-run-get). Keep in-flight work pending. Handle failed or aborted states separately, not as delivered subtitles. This recipe archives successful runs only.
2. For a matching successful run, read the exact `defaultDatasetId`. Windmill Hub's [Get dataset items script](https://hub.windmill.dev/scripts/apify/22198/get-dataset-items-apify) accepts an explicit dataset, offset, and limit. Treat an error object as a failed read, not a successful empty page. The script returns the items without pagination metadata; when full delivery is important, verify page coverage using [Apify dataset pagination](https://docs.apify.com/api/v2/dataset-items-get) and the same retrieval filters. Preserve the original item order and do not use a moving dataset.
3. Use the [Actor's output schema](https://apify.com/tubetext/instagram-reels-transcript/output-schema) to separate usable speech text or SRT from missing results, budget/status summaries, and optional screen text. A successful run is not proof that each requested Reel yielded subtitles.
4. Save with a unique destination key for the Run ID, dataset ID and stable output item identity. If the destination confirms delivery but your workflow crashes before marking it done, the same key should update or skip the same record, not create a duplicate. Mark delivery only after the durable write succeeds.

## Reconcile more than one run

Prefer recording each submitted Run ID and polling pending IDs until a terminal status. For a bounded backfill, page through a fixed start-time window (use the inclusive `startedAfter` and `startedBefore` with consistent filters). Deduplicate by exact Run ID, keep unresolved IDs, and reconcile again before calling the window complete. A recent window is not full history: choose overlap for the maximum runtime and outage you expect, or retain pending IDs across windows. Avoid a terminal-only moving page for exhaustive discovery. If the run expires or isn't visible to your account, report that instead of assuming it never happened.

If the original **start** request timed out or its response was lost, the status and billing may be unknown. [Apify's synchronous endpoint](https://docs.apify.com/api/v2/actor-run-sync-get-dataset-items-post) has a 300-second HTTP wait limit. A retry of a read for a known run is not the same as retrying the start request. If the returned Run ID is missing, attach a candidate only when you can independently match it to the job. Never use newest-run alone or automatically resend the possibly paid POST.

## Verification

Ten fictional checks covered the missed late finish, capped page, inclusive ties, duplicate pages, lookback boundary, a still-running request, error-shaped data, wrong dataset, status-only output and a failed delivery followed by retry and replay. No credentials, live Windmill execution or paid Actor calls were used. Hosted Windmill and Apify costs vary with your plans; this recipe avoids a new Actor start, not all service charges.
