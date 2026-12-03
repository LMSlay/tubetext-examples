# An n8n HTTP node can turn green before a transcript exists

When an n8n workflow starts an Apify Actor, separate the request result, the Actor's run status, and each transcript row. These signals can disagree without the workflow interface showing an error.

[n8n's HTTP Request documentation](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest/#response) explains that **Never Error** treats returned HTTP codes as node success. To branch on the actual code, enable **Include Response Headers and Status** and inspect the returned status and body. Check downstream field paths after changing the response shape.

| Fictional response in an asynchronous flow | What the next step should do |
| --- | --- |
| Start request returns HTTP 429 | Route it to diagnostics, not the transcript sheet. Check the provider's limits before retrying. |
| Start request returns HTTP 201, run status `READY`, and a run ID | Save the run ID and check that run later. Do not start it again just because no transcript has appeared. |
| Status request returns HTTP 200 with run status `FAILED` | Record the run failure. A successful status lookup does not mean the run succeeded. |
| Run is `SUCCEEDED`, but a dataset row reports `no_transcript` | Keep that item in diagnostics. Send only rows with the requested usable text or timed output downstream. |

Apify's [start endpoint](https://docs.apify.com/api/v2/actors-runs-post) returns a run object rather than finished output. Its [run status endpoint](https://docs.apify.com/api/v2/actor-run-get) reports whether the run is still active. Use the run's dataset ID to fetch output, and keep the original video ID alongside each result. If a start call times out without a response, check the run history before replaying the POST: an uncertain response doesn't prove no work started.

This is a response-handling checklist, not an importable workflow or a report of an existing template fault. No n8n execution or billable run was used.