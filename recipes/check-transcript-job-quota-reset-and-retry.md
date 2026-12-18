# Tell a transcript job to wait only when waiting can help

A retry that has a chance after 30 seconds is different from a daily quota that will not reset for hours. When a transcript queue stalls, log what actually happened before making the user wait or starting another potentially billable attempt.

[mothergod #2185](https://github.com/bugabinga/mothergod/issues/2185) reports three transcript reads waiting through the same retry ladder after a daily quota error. Those timings were reported by the project, not reproduced for this checklist.

| Synthetic response | What to check | Expected decision for this example |
| --- | --- | --- |
| 429 with provider-documented daily quota exhausted, reset at 08:00 UTC and a verified matching quota scope | Which project/model/limit is affected? Is reset absolute or relative? | Mark those items pending for the confirmed reset, without repeated short sleeps. |
| 429 with provider-documented short-window limit and `Retry-After: 30` | Is there 30 seconds left in the allotted retry window? | Wait at least 30 seconds before a permitted retry, or defer when there's no time. |
| Temporary 503 and no retry hint | Is the operation safe to retry, and did the first attempt possibly create a job? | Use a bounded retry policy only after checking for an existing run when creation was ambiguous. |
| 429 with an unclear body and no verified reset | Is quota scope actually known? | Record an unknown limit and defer or use an explicitly bounded retry policy. Don't invent a reset time. |

[HTTP 429](https://www.rfc-editor.org/rfc/rfc6585#section-4) can include a retry hint; the status code doesn't identify the provider's quota scope. [Retry-After](https://www.rfc-editor.org/rfc/rfc9110#section-10.2.3) can be a delay in seconds or an HTTP date. Use provider documentation for any reset metadata that isn't specified by HTTP.

Keep completed transcript IDs and pending items separate. Save enough information to reconnect to an existing job, and retry only the affected items once it is appropriate. Two model labels may use the same quota: treat them as independent only if the provider confirms that for your account and plan. Do not silently switch credentials or move work onto a paid route.

This is a static acceptance checklist. The examples do not run TubeText or any provider, and they don't establish how often a given platform returns these responses.
