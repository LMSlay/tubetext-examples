# Verify a transcription job has stopped before retrying after a disconnect

A timeout tells you the client didn't receive a response. It does not tell you whether the original task stopped, finished, or incurred charges.

In [TypeWhisper #2185](https://github.com/TypeWhisper/typewhisper-mac/issues/2185), a maintainer reports that disconnected clients can leave long transcription work active, and subsequent attempts can get a busy response. That's a report about one server implementation, not a general rule about cancellation in other APIs.

## Recover the original job first

1. Keep the existing job ID and source/settings reference. Use the service's supported status or result lookup when you have access. For example, [Apify exposes a run lookup](https://docs.apify.com/api/v2/actor-run-get) by run ID; status and result delivery are separate checks.
2. If it's still processing or cancellation is pending, don't start a duplicate. In a bounded wait, follow the provider's status guidance. If it succeeded, retrieve the original result if available. If it failed or stopped, check whether the failure is retryable and whether another attempt is authorized.
3. If you can't establish the state, keep the result unknown. Only use a same-key recovery path if the service documents idempotency for the same account, operation, input and retention window. [HTTP's retry guidance](https://www.rfc-editor.org/rfc/rfc9110#section-9.2.2) warns against automatically retrying non-idempotent requests without a basis to know it's safe. A matching request body alone doesn't make a new submission safe.

**Invented example:** A request for a long interview times out. The original run changes from running to cancellation pending. Do not submit it again while cancellation is pending. If the original result becomes available, retrieve it instead. Otherwise, before starting a new run, confirm the original reached the relevant terminal state and that another attempt is allowed.

Record charges separately. A successful cancellation doesn't necessarily undo work already done or make the run free. Use the provider's actual usage or invoice rather than inferring cost from the connection state.

Static TubeText example. No transcription, cancellation, or live API request was made.
