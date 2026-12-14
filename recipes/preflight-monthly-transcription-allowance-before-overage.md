# Check a monthly transcription allowance before allowing overage

A rate limiter controls how often a request can start. It doesn't tell you how much the requests cost. Keep **included monthly allowance**, **maximum authorized extra spend**, and **individual run limits** separate.

## Before submitting a job

1. Confirm the company or workspace, the billing period and its timezone, the intended audio, and the price terms. Identify add-ons and rounding that affect the estimate. Use an upper estimate for the requested run when it is available; don't treat an average as a cap.
2. Compare the estimate with both posted usage and amounts reserved for other pending jobs in the same account and period. Reserve the new amount together with the approval decision so two simultaneous submissions can't both spend the same remaining allowance.
3. Check whether any overage is explicitly authorized for this account, billing period and amount. If there is no authorization, stop before starting an over-limit job. A generous per-run setting doesn't authorize a monthly overage.
4. Persist the original operation reference. If submit times out or the job status is uncertain, look up that operation before retrying. A timeout doesn't prove the provider didn't start or charge.

## A simple preflight

Invented figures: $5.00 included for the month, $4.10 posted, $0.60 already reserved. Only **$0.30** of the included amount is uncommitted.

| New estimated maximum | Extra spend authorized | Decision |
| ---: | ---: | --- |
| $0.25 | None | Reserve $0.25 if it also fits the individual run limit. |
| $0.40 | None | Don't start; $0.10 would exceed the included amount. |
| $0.40 | Up to $0.20 for this period | Within the monthly threshold; still check the individual run limit. |
| $0.40 | Up to $0.05 for this period | Don't start; projected overage exceeds the approval. |

Use fixed-point currency or integer minor units with an explicit rounding rule. Once actual charges post, replace the reservation with the posted amount rather than adding both. Only release an unused reservation when the relevant status and charge evidence justify it. If a timeout, cancellation or month boundary leaves the amount unresolved, keep it visible and reconcile it according to the provider's billing policy; don't silently restart or move usage into a new period. A provider that can't enforce an in-flight limit may still incur costs beyond your estimate.

[Quote Master #326](https://github.com/andrewwhite7/quote-master/issues/326) asks for a company-level transcription allowance and distinguishes it from the request counter in [its proposed rate-limiter change](https://github.com/andrewwhite7/quote-master/pull/325). The issue discusses possible overage billing, not a shipped policy. The figures above illustrate a decision check, not an existing TubeText allowance, a payment estimate, or a guarantee against overrun.
