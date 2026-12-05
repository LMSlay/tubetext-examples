# Three Apify run endpoints return different things

An imported OpenAPI spec may offer several operations with nearly identical names. For TubeText's transcript examples, choose the one that matches the response your workflow actually reads. HTTP success alone does not mean the response contains a transcript.

| Exact Apify POST suffix | What comes back | What the workflow reads |
| --- | --- | --- |
| [`/run-sync-get-dataset-items`](https://docs.apify.com/api/v2/actor-run-sync-get-dataset-items-post) | Default dataset items; request JSON for rows | The array of items. Check each item before treating it as usable. |
| [`/run-sync`](https://docs.apify.com/api/v2/actor-run-sync-post) | A record from the run's default key-value store, usually key `OUTPUT` | Only use it if the Actor documents the record. A missing record does not prove the dataset is empty. |
| [`/runs`](https://docs.apify.com/api/v2/actor-runs-post) | The new run object, not its finished transcript rows | Store the run ID, wait for completion, then fetch the run's dataset. |

## Static response-shape check

If your fixture starts with `{"data":{"id":"example-run","status":"RUNNING"}}`, your workflow has received a run record. Save that ID; a parser expecting an array should not report “no captions” or start another run. If the JSON response is an array, count source items first, then inspect the fields before exporting. An empty array and an item with unusable transcript content aren't the same condition.

The [maintained TubeText example](../README.md#call-any-actor-in-one-request) uses the synchronous dataset variant and the caller's own Apify bearer token. For long inputs, use the asynchronous approach only when your workflow handles waiting and recordkeeping. If a response is ambiguous after a timeout, [reconcile the first run before retrying](n8n-apify-timeout-before-retry.md).

All three POST variants start an Actor and can incur charges under the [current pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing). Reviewing an OpenAPI description or this fixture is not a run. No live request was made for this guide.
