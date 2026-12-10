# Migrate a Pipedream YouTube-to-transcript workflow without duplicate rows

Pipedream says Workflows and String will shut down on **March 31, 2027**. This does not apply to Pipedream Connect, its MCP servers or API Proxy. The [project JSON export](https://pipedream.com/docs/workflows/export-workflows) is a reference for rebuilding the latest deployed workflows, not a running replacement or a backup of event history, credentials or stored data. [Shutdown notice](https://pipedream.com/docs/workflows)

1. Privately export your own project. List the trigger, video ID, requested language, transcript text or timed cues, and final destination. Copy only sanitized field names and fixtures into a ticket; do not publish the export.
2. Check what the existing destination actually stores. If it has nothing but text, don't invent source timestamps or a language tag. If the old step transcribed audio and the replacement reads available YouTube captions, check missing captions and auto/manual track choice explicitly. Those are different sources.
3. Replay one synthetic video event twice. Use the canonical video ID plus the selected language and track type as your destination key. The same transcript should not create a second row; two explicitly selected tracks for the same video should not overwrite one another. If an export arrives without a confirmed track, keep its state separate rather than labeling it manual or automatic.
4. Make the destination enforce uniqueness (for example, with a database unique key and intentional upsert), not a read-then-insert check that can race. During cutover prefer a dry-run or read-only shadow of the old flow, then reconcile the last processed video before enabling writes from the replacement. If retries can also call a paid transcript step, check for already-completed work before that step; destination dedupe by itself does not prevent a second API charge.

### Synthetic acceptance example

| Video ID | Language | Track | Delivery | Expected new rows |
| --- | --- | --- | --- | ---: |
| DEMO-001 | en | manual | Initial | 1 |
| DEMO-001 | en | manual | Retry | 0 |
| DEMO-001 | es | manual | Separate track | 1 |
| DEMO-001 | en | auto | Separate track | 1 |

An actual provider can return multiple tracks with the same language and type. If you let users select those separately, keep the provider's stable track identifier as well. Keep a separate processing and retry policy for source-video edits and intentional reprocessing.

For workflows that already use Apify, see [how to confirm the run's actual output dataset](pipedream-apify-empty-output-dataset.md) before remapping its fields. This checklist uses synthetic IDs. It does not claim an export imports directly into another service, or that any live or paid Actor has been run.
