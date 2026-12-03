# Reconcile an Apify run before retrying a timed-out n8n request

A request timeout tells you the workflow did not receive its expected result. It doesn't tell you whether Apify received the request or started the work. The [synchronous Actor endpoint](https://docs.apify.com/api/v2/actor-run-sync-get-dataset-items-post) has a 300-second wait limit. The [synchronous Task endpoint](https://docs.apify.com/api/v2/actor-task-run-sync-get-dataset-items-post) explicitly says its timeout does not abort the run. A shorter client or network timeout can leave you with an uncertain result sooner.

## Avoid creating a second run

Save a local request ID, the Actor or Task, the submission time in UTC and the normalized input or its fingerprint before submitting. If you already captured a run ID, use it. Otherwise open the account's matching [Actor run history](https://docs.apify.com/api/v2/actors-runs-get) and compare times and, where available, the saved input. Do not choose the newest run just because it is close in time.

For example, a fictional request for videos A and B timed out at 12:01 UTC:

| Run history | Next action |
|---|---|
| 12:00:08 UTC, input A and B, still running | Keep checking that run. Do not start another. |
| 12:00:10 UTC, input C and D, succeeded | Leave it alone; it belongs to another request. |
| Two plausible matches, or no match with incomplete visibility | Keep the request unresolved and reconcile it before retrying. An empty result is not proof no run started. |

Once you have a matched run ID, read its status and use its associated dataset only when appropriate. If a matched run failed, check any partial output and what a retry could cost before deciding whether to submit the remaining inputs. For future workflows, prefer an [asynchronous start](https://docs.apify.com/api/v2/actors-runs-post) followed by [read-only status checks](https://docs.apify.com/api/v2/actor-run-get): retry reading a known run rather than blindly repeating a start request. A local request ID helps your bookkeeping; it is not a service-side deduplication key.

This is a fictional operator checklist, not a fix applied to a live n8n template. No Actor, job, or billing test was run. For a successful request that still produced no usable text, see [HTTP status versus transcript delivery](n8n-transcript-http-status-vs-success.md).
