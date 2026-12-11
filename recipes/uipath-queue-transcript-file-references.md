# Pass an existing Apify transcript to UiPath by file reference

A subtitle export can be too large for an Orchestrator queue field even though the source run finished normally. Keep the actual SRT as a private file and use the queue to carry a reference. A queue retry can then reuse the file without starting another Actor run.

This is a static workflow pattern for UiPath Automation Cloud. Examples are fictional; no live UiPath tenant, Actor run, or paid execution was used.

## Check the whole serialized field

[Orchestrator field limits](https://docs.uipath.com/orchestrator/automation-cloud/latest/api-guide/rate-limits#queue-items-large-data-fields) specify 51,200 UTF-16 code units for `OutputData` and 256,000 for `SpecificData`. Measure the serialized field, including property names and escapes, not the number of visible characters or a file's UTF-8 bytes. In a local fixture, `JSON.stringify({s: "📝".repeat(25600)}).length` is 51,208; the same object with 40,000 copies of `文` is 40,008.

## Write the file before completing the queue item

1. Identify the exact completed [Apify run](https://docs.apify.com/api/v2/actor-run-get) and its dataset. [Read that dataset](https://docs.apify.com/api/v2/dataset-items-get) and select the intended video and language. Treat an empty subtitle, error row, or mismatched identity as a separate state; do not mark the delivery complete.
2. Store the actual SRT bytes in a private destination available to the consuming robot, such as an [Orchestrator storage bucket](https://docs.uipath.com/orchestrator/automation-cloud/latest/user-guide/about-storage-buckets) with the right folder access. Record a stable opaque artifact ID, byte count, and digest. Include the run, video, language, format and version in the identity used by your own delivery ledger. An opaque ID is not a permission check; the consumer still needs authorized access.
3. Confirm that the write succeeded before setting the queue transaction status. If the file already exists after a retry, compare its digest; reuse matching bytes and flag conflicting bytes rather than overwriting. The consumer should use the same artifact identity to deduplicate its downstream writes.
4. Put only a small pointer in the queue output. Do not put subtitle text, API tokens, public file URLs or signed URLs in queue fields or logs.

```json
{
  "artifactId": "fixture-subtitle-v1",
  "byteLength": 42,
  "sha256": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
}
```

The digest and size above are placeholders for a schema test. Compute both from the bytes you actually write.

## Recover without starting another run

If the storage write failed, retry the write from the known dataset. If the write succeeded but the queue status update failed, verify the existing file and finalize the transaction without replacing the file. If the consumer cannot read the file, check folder permissions and retention before attempting recovery. [Queue reference uniqueness](https://docs.uipath.com/orchestrator/automation-cloud/latest/user-guide/about-queues-and-transactions) has exceptions for retried and deleted items, so it is not an exactly-once guarantee for your delivery.

If testing with UiPath [HTTP Request 2.3+](https://docs.uipath.com/activities/other/latest/developer/http-request), **Test Request** sends a real request. Use fictional data offline or an authorized read of a known run; don't attach a run-start POST to mapping tests. Check [Studio Web API Workflow licensing](https://docs.uipath.com/studio-web/automation-cloud/latest/user-guide/api-workflows-licensing) separately if using that feature. Storage, UiPath execution, and Apify usage are separate.

Offline checks: ASCII boundary, CJK, emoji, escaped strings, wrong dataset, empty SRT, failed file write, failed status update, conflicting bytes, recovery, repeated completion and pointer size.
