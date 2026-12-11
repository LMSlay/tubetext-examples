# Pabbly Connect: retrieve transcripts from the exact Apify run

Two runs of the same Actor may finish close together. If A's notification arrives after B finishes, looking up the **latest** run can send B's transcript to A's destination. Use the identifier from the completion event, not the order the notifications arrive.

The [native Pabbly Apify integration](https://connect.pabbly.com/integrations/apify/) lists Finished Actor Run and Finished Task Run triggers and a Get Dataset Items action. It also offers Find Last Actor Run and Find Last Task Run. Those last-run actions aren't suitable for matching a particular completion. This recipe assumes a transcript run already exists, for example from [TubeText's YouTube Transcript Actor](https://apify.com/tubetext/youtube-transcript-fast/api).

1. Inspect a completion event for your setup. Map the exact **run ID**, not the Actor ID, task ID, or notification time. If you cannot find the run ID, stop and reconcile it with the upstream record; do not substitute the latest run.
2. Check [Apify's run record](https://docs.apify.com/api/v2/actor-run-get) for that ID if the event does not give you a trusted terminal status. Match the expected Actor or task and wait for `SUCCEEDED`. Route failures to review instead of calling them delivered, even if some rows are readable.
3. Read [the exact run's default dataset](https://docs.apify.com/api/v2/actor-run-dataset-items-get) via `GET /v2/actor-runs/{runId}/dataset/items`, or map the same run's verified dataset ID to the native Get Dataset Items action. Keep authentication in the connection or credential store. Check pagination and check that the expected source and output are present; a successful run can still include item-level errors or an empty transcript.
4. Make delivery idempotent. Use the run ID plus the dataset row identity and destination, and only record successful delivery after the destination confirms it. A repeated event should not create another copy.

[Pabbly's action timeout](https://docs.pabbly.com/pabbly/doc/pabbly-connect-timeout-limit-error-response-not-received-within-allowed-time.855) is 120 seconds. A timeout while fetching results doesn't justify starting a second transcription job. Retry or reconcile the read of the *same* run. A workflow with extra lookups or a delivery step may exceed the step allowance on Pabbly's [Free plan](https://www.pabbly.com/connect/#pricing); Apify and optional services have separate usage rules.

| Fictional input | Safe outcome |
|---|---|
| A's event arrives after B | Read A, not B |
| Event lacks run ID | Stop for reconciliation |
| Run record belongs to an unexpected Actor | Reject it |
| Run is still running | Wait; don't deliver |
| Run failed with partial rows | Review; don't mark delivered |
| Run succeeded with no usable requested transcript | Flag missing output |
| Delivery was already confirmed for this row and destination | Skip duplicate destination write |

These are offline examples. The exact Pabbly event mapping and your destination behavior should be checked before relying on the workflow; no live Pabbly flow or paid run was used here.
