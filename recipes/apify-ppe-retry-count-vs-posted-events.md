# Reconcile a repeated Apify pay-per-event charge response

Two successful log responses are not proof that a user paid twice. The [Apify JavaScript SDK guide](https://docs.apify.com/sdk/js/docs/concepts/pay-per-event#retry-charges-safely) says that a retry under the same idempotency key can report the original `chargedCount`. The key is remembered for three minutes. A repeat after expiry can create a new charge.

| Fictional outcome for one existing run | What to check |
| --- | --- |
| First response says 3; a same-key, same-event retry 30 seconds later also says 3 | The second response may repeat the first count. Don't record six billed units from the log. |
| The same operation appears again four minutes later | Deduplication may have expired. Check run and billing records before deciding whether there was another charge. |
| Run counters differ while billing is still posting | Keep the mismatch provisional. Do not call it a refund, duplicate, or finalized payout. |

Use the [existing run's metadata](https://docs.apify.com/api/v2/actors-run-get) to compare `chargedEventCounts` and `accountedChargedEventCounts` for the same event type. Where you have access, reconcile the billed amount or creator earnings separately for the same period. Do not assume a logged count is cash, and do not paste a token, raw request key, or customer data into a support thread. Check whether the implementation uses the SDK or the raw endpoint; [the raw endpoint documents different handling of success above a user's maximum](https://docs.apify.com/api/v2/post-charge-run). Reconcile the completed run before considering any new execution.

Use the [official Pricing tab](https://apify.com/tubetext/podcast-transcript/pricing) for an example of distinct event types: minutes, processing, labels and start. A legitimate charge for each distinct event is not a retry duplicate. This example is illustrative; no charge endpoint or Actor was called and no TubeText billing issue is asserted.
