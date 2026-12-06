# Check webhook delivery separately from a transcript import

Apify can report an Actor run as successful, and your webhook endpoint can accept that event, while your spreadsheet or application still contains no transcript. These are three different outcomes: the Actor finished, your endpoint acknowledged the event, and your importer saved the actual data.

## Track the run through each step

1. Record the triggering Actor run ID from the event. Use it to find the run's dataset. Don't substitute whatever run happened to finish most recently.
2. Acknowledge delivery after putting the work into durable storage. Keep the job in a separate import state: queued, imported, or failed. An HTTP success response only acknowledges the notification and should not mark a job imported.
3. If the same event arrives twice, reconcile both against the original import job. For a single destination, one job per run ID and event type is a useful starting point. Use a stable record key in the destination too, so a partial import can be retried without duplicating rows. 
4. Mark the job imported only after verifying the destination row and expected content. Separate explicit no-transcript results from empty or failed imports. Retry the import against the existing run if its dataset is still available; don't automatically start another run.

## Static example

| Observed state for synthetic run `run-A` | Correct next step |
| --- | --- |
| Actor succeeded, receiver returned 202, job still queued | Wait or inspect the importer rather than claiming the transcript was saved |
| Same success event appears twice | Match the existing job; don't append two copies |
| Dataset contains a transcript but destination insert failed | Retry the downstream write with the same identity |
| Destination has one verified transcript record | Mark import complete |

[Apify's webhook events](https://docs.apify.com/integrations/webhooks/events) document the triggering run ID. Its [delivery rules](https://docs.apify.com/integrations/webhooks/actions) distinguish a successful HTTP response from retryable delivery errors and recommend asynchronous handling when work takes longer.

Maintained by the author of [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast). This is a downstream checklist, not an integration test or a guarantee that every completed run contains a transcript. No webhook was configured and no Actor was run.
