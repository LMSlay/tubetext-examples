# Estimate BuildShip credits for a transcript job: wait or use a callback?

A workflow can spend time waiting for a transcript without doing any local transcription. Keep that waiting cost separate from any Apify Actor charge and from the time your customer waits for a result.

[BuildShip pricing](https://buildship.com/pricing) describes a standard time-based rule for most nodes: the first three seconds account for one credit, then each additional second accounts for one more. Some core nodes are unmetered. Use this as an estimate for the applicable nodes, not an invoice. Start with the documented [API Call node](https://templates.buildship.com/node/buildship_api-call/api-call-node); don't assume a built-in connector exposes every Apify Actor.

## Compare the same fictional job

| Approach | Example metered timings | Example credits |
| --- | --- | ---: |
| One API node keeps the connection open and returns the finished result | One 45-second API node | 43 |
| Start an Apify run, then handle a success callback and fetch its result | One 2-second start node, one 2-second processing node, one 4-second fetch node | 4 |

The second row counts only the three indicated nodes. The callback might arrive later than the open connection would have returned. Include other metered work, retries and recovery checks when estimating a real deployment. This example didn't use BuildShip credits or run the Actor and doesn't calculate Apify fees.

## Don't turn a timeout into another paid run

1. Start the [documented Apify run](https://docs.apify.com/api/v2/actors-runs-post) and persist its ID when returned. A request deadline is not proof the run failed. If the start call didn't return an ID, reconcile the attempt before starting it again.
2. For the async route, associate the [success event's run ID](https://docs.apify.com/integrations/webhooks/events) with the original request; authorize the callback, confirm run status and read that run's output. Keep failed or timed-out runs separate so they don't look permanently pending. Never use “latest dataset” as a substitute.
3. Duplicate callbacks shouldn't start a new Actor or deliver two transcripts. Store one delivery outcome per run and validate that the result actually contains the expected transcript. Keep credentials server-side and don't expose an anonymous endpoint that can spend your account's credits.

If the job is short and you need a same-request response, a single waiting node may be simpler. If jobs often outlive the caller's deadline, measure the start-and-callback route separately. Compare node credits and [Actor pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing) against usable transcripts delivered, not starts or HTTP successes alone.
