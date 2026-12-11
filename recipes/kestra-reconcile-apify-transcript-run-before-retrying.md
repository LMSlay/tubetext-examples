# Recover an Apify transcript run in Kestra without blindly launching again

A timeout waiting for the response to a launch does not tell you whether Apify accepted it. Keep the launch, status check, and output read separate.

| What Kestra knows | Next action |
| --- | --- |
| Launch response missing; no run ID | Look up the attempted run in the relevant Apify account before resubmitting. Keep a local job key, launch time and Actor identity for reconciliation; record uncertain or conflicting matches rather than guessing. The local key does not make the launch idempotent. |
| Run ID known; status not terminal | Poll [that exact run](https://docs.apify.com/api/v2/actors-run-get). Do not use the latest run when other jobs can launch the same Actor. |
| Run succeeded | Read its `defaultDatasetId`. Check each record for a successful, nonblank transcript before handing it off. Dedupe imports by run and record identity. |
| Run failed, aborted or timed out | Review the terminal run and its cost before deciding to launch a replacement. |

For a separately configured [Kestra HTTP Request](https://kestra.io/plugins/core/http/io.kestra.plugin.core.http.request), verify that neither the launch task nor its HTTP request retries the paid [Actor Run POST](https://docs.apify.com/api/v2/actors-runs-post) automatically. Read retries are a separate decision. In the tagged [Kestra Apify plugin v1.6.5](https://github.com/kestra-io/plugin-apify/blob/v1.6.5/build.gradle#L63-L65), the native launch uses Apify Java SDK 0.12.0, whose [HTTP implementation](https://github.com/apify/apify-client-java/blob/v0.12.0/src/main/java/com/apify/client/internal/HttpClientCore.java#L371-L406) can retry qualifying failures. Don't infer how many runs were created from the retry count. A per-run `maxTotalChargeUsd` isn't a cap shared across multiple launches.

## Offline decision check

These fictional IDs exercise branching only. No credentials, network requests, Actor runs, or billing tests. The row check follows the [TubeText YouTube output schema](https://apify.com/tubetext/youtube-transcript-fast/output-schema).

```python
def next_action(run_id, status=None, dataset_id=None):
    if not run_id:
        return "reconcile_launch"
    if status == "SUCCEEDED":
        return "read_exact_dataset" if dataset_id else "review_missing_dataset"
    if status in {"FAILED", "ABORTED", "TIMED-OUT"}:
        return "review_terminal_run"
    return "poll_exact_run"

def usable(row):
    text = row.get("transcript")
    return row.get("status") == "ok" and isinstance(text, str) and bool(text.strip())

assert next_action(None) == "reconcile_launch"
assert next_action("r1", "RUNNING", "d1") == "poll_exact_run"
assert next_action("r1", "SUCCEEDED", "d1") == "read_exact_dataset"
assert next_action("r1", "SUCCEEDED") == "review_missing_dataset"
assert next_action("r1", "TIMED-OUT") == "review_terminal_run"
assert usable({"status": "ok", "transcript": "Example speech"})
assert not usable({"status": "error", "transcript": "Example error"})
assert not usable({"status": "ok", "transcript": " "})
```

If the same callback is delivered twice, use the same recorded run ID and do not trigger a second launch. This decision check is not a ready-to-import Kestra flow.
