# Estimate Video Breakdown AI batch cost before choosing a proxy mode

The per-video rate is only the starting point. Estimate the successful breakdowns and extra minutes first, then look at possible traffic and startup charges. Use the current [Apify event table](https://apify.com/tubetext/video-breakdown-ai/pricing), not the marketing headline, for your plan.

## A six-video estimate

This is a fictional Free-plan batch with one billed start, five delivered videos under three minutes, one delivered video at exactly ten minutes and no other charges:

| Event | Calculation | Subtotal |
| --- | ---: | ---: |
| Video breakdown | 6 × $0.03 | $0.18 |
| Extra video minutes after minute 3 | 7 × $0.01 | $0.07 |
| Actor Start | 1 × $0.00005 | $0.00005 |
| Total without residential traffic | | **$0.25005** |

If the run additionally reports eight billable residential MB, add 8 × $0.015, bringing this example to **$0.37005** before credits. Eight MB is an assumption, not a prediction. The [Actor's pricing notes](https://apify.com/tubetext/video-breakdown-ai#pricing) describe residential traffic as optional and the extra-minute charge as capped at 30 extra minutes per video. That is not a cap on the total run bill.

## Check the receipt against what you can use

- Match the run's charged events to the returned rows. Keep attempted, delivered and usable videos separate. If four of the six delivered breakdowns meet your brief, use four as the denominator for cost per usable result; don't assume every successful row contains the exact shot you need.
- At the time of writing, the event table still lists **Failed download attempt**, while the Actor README says that event is not applied. The listing alone does not show what any given run charged. Use the actual run's billed events before treating failed inputs as free or charged.
- When comparing providers, count required starts, per-run caps, video durations and traffic. The [ending-coverage checklist](check-video-analysis-ending.md) helps check whether a usable report covers the part of the video you needed.

No Actor ran for this example. The estimates exclude shared credits and do not measure TubeText's model cost or margin.
