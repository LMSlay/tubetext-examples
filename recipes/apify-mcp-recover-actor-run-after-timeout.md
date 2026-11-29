# Recover the original Apify run after an MCP timeout

If your MCP client times out while Video Breakdown is running, check the original Apify run before submitting the video again. A missing tool reply does not tell you whether Apify started work, finished it, or charged any events.

## Save the run receipt up front

Use Apify’s documented generic [`call-actor` tool](https://docs.apify.com/mcp#available-tools) if your connector exposes it. Review the [Actor’s pricing](https://apify.com/tubetext/video-breakdown-ai/pricing) and agree on the input and budget before starting. For an authorized run, pass `waitSecs: 0` to request a receipt without waiting for completion. The tool’s wait setting accepts 0–45 seconds, default 30. The response contains run and storage details, not the video analysis itself.

Save the run ID, dataset ID, and last known status. For example, here is a fictional receipt normalized for your own records, not the tool’s wire response:

```json
{
  "runId": "DEMO_RUN",
  "datasetId": "DEMO_DATASET",
  "status": "RUNNING"
}
```

`callOptions.timeout` controls the Actor’s runtime. It does not extend your MCP client’s deadline or change how long `call-actor` waits for completion. Apify accepts run limits under `callOptions`, separate from the Actor’s input. Check the actual pricing and any applicable limit rather than assuming a short wait stops spending.

## Continue with the same run ID

- **Run ID available:** Use `get-actor-run` on that ID. While running, check again later without launching another run. After it ends, use `get-dataset-items` on the original dataset ID and page the results as needed. Reconcile the run status, expected inputs, and any partial-output or cost-limit diagnostics. A terminal status and a dataset with rows do not by themselves prove every input was processed.
- **No run ID returned:** In [Apify Console](https://console.apify.com/actors/runs), find the original attempt by Actor, start time, and the expected input. If you can match it, save that run’s IDs and continue from there. If the match remains ambiguous, don’t retry automatically. A second submission can start separately billable work.
- **Connector exposes only a dedicated Actor tool:** Check the exposed schema rather than assuming it takes the generic `waitSecs` argument. The [async Run Actor REST endpoint](https://docs.apify.com/api/v2/actors-runs-post) is an alternative for future runs; it returns a run ID and `defaultDatasetId`. Don’t use it to repeat an unreconciled request.

This is a static workflow example. No Actor was started and no charge or dataset was tested.
