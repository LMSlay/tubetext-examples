# Stop retrying a confirmed caption-duration mismatch on unchanged input

A storage timeout can clear on retry. A repeatable difference between the selected picture stream and the catalog's expected end needs a different response. Retrying both indefinitely spends work and leaves the reason for the missing result unclear.

[Analyzer issue #9](https://github.com/zaentrum/analyzer/issues/9) reports repeated failures on unchanged inputs in one installation. Its [released duration check](https://github.com/zaentrum/analyzer/blob/v0.6.7-rc.1/src/analyzer/pipelines/captions.py#L1210-L1224) distinguishes a structural failure. The corresponding [catalog selection code](https://github.com/zaentrum/katalog-manager/blob/v0.6.7-rc.1/internal/captions/backfill.go#L433-L484) applies backoff and can already recognize some explicit held findings. A worker's error classification helps only when the next component keeps and uses it.

## Decide whether to retry or inspect

1. Confirm the exact source revision, selected stream, timestamp origin, catalog record and reader/probe configuration. Establish that the probe reached the intended end before deciding a result is structural.
2. Use bounded retries for a transient problem such as a temporary read timeout. Keep unknown or incomplete evidence separate. If the same complete probe confirms a structural mismatch, hold that input revision for review. Record the reason and evidence in the result the scheduler reads, not only in a log message.
3. When a relevant file, catalog field or reader configuration actually changes, permit a deliberate recheck and keep the old record. A new worker attempt by itself is not an input change.
4. Preserve the source and any previously accepted captions. A held read does not show that captions are absent. Don't widen the tolerance, trim media or shift subtitle times merely to make the check pass.

## Example

A fictional catalog expects 600.000 seconds from the chosen origin. A complete probe of the selected picture stream ends at 597.700 seconds from the same origin; the audio end has not been checked. If a repeat confirms that mismatch, hold the caption job for that exact input. That evidence does not say whether audio continues or how the caption track ends. If the catalog duration is then corrected against the intended source, recheck once against the corrected revision and inspect any resulting captions before accepting them.

This is a workflow checklist with fictional values, not a tested repair or a universal duration tolerance.
