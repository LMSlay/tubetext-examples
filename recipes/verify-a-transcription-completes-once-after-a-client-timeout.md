# Verify a transcription completes once after a client timeout

The client times out, so no transcript exists, right? Not necessarily. A gateway can stop waiting while a worker keeps going. Starting over can create a duplicate job or charge without fixing the first request. In [Wizard Agent Service issue #935](https://github.com/humanitylabs-org/wizard-agent-service/issues/935), the reporter described a long recording whose frontend timed out while backend work later finished. That's a reported incident, not a general timeout threshold or a confirmed fix.

## Separate the job from the connection

| What you know | What to verify before sending another request |
| --- | --- |
| You received a job ID | Check that original job rather than creating another. A timeout while checking status does not change the job's state. |
| No acknowledgement reached the client | Treat submission as unknown. Reconcile by the service's documented request or job identifier if one exists. Without a reliable lookup or idempotency guarantee, hold the retry rather than assuming there is no job. |
| Original is still queued or running | Keep the same logical request visible. Use a bounded status check; a “pending” notice is more accurate than a second submission. |
| Original reached a documented terminal failure | Check what was actually billed and whether retry is allowed. If retrying, link the new attempt to the original request and verify the remaining budget. |
| Original succeeded | Check the exact media revision and requested settings, expected language and coverage, and that the consumer receives the result only once. |

The [HTTP standard's idempotency guidance](https://www.rfc-editor.org/rfc/rfc9110#section-9.2.2) distinguishes repeating requests with the same intended server effect from retrying a non-idempotent request after a connection failure. A generated tracking string is not proof the server honors it as an idempotency key. One visible result is also not proof of one upstream execution or charge.

## Run a small test with owned or fictional input

Use a fixture with clear spoken markers near the start, middle and end. In a test harness, have the worker accept it and outlast the client's response window. Check the original job after the disconnect. Verify the delivered transcript contains all expected markers, then replay the completion signal and verify the destination still has one accepted artifact. A partial text file or a second success notification does not pass.

Vary one thing at a time:

1. The job ID arrives, but the first status request times out.
2. The first submission might have arrived, but the acknowledgement is lost.
3. The first job fails terminally, or its cancel request has not yet been confirmed.
4. Two attempts return, with one using a different clip revision or language.
5. Completion is replayed after an export already succeeded.

Record the logical request ID, attempts and job IDs, terminal states, result identity, accepted deliveries, and any measured charges separately. Where supported, key destination deduplication to the logical request and authorized output revision. Preserve unrelated requests even if they share a title or filename.

**Pass:** You can account for what happened to the original job, your intended transcript is complete, and the destination received one accepted result. If upstream billing or attempts are unknown, leave them unknown. This is a synthetic acceptance checklist, not a guarantee about any provider's retry, refund, or billing behavior.
