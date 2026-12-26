# Compare video hook rates with a common placement mix

A video can have a better early-view rate in each placement and still have a worse aggregate rate. When comparing creative versions, separate the content you inspected from the delivery mix and the outcomes that your authorized ad account actually measured.

## Capture comparable observations

For each video asset, record its verified revision, opening promise, offer, CTA, duration and landing page. For each performance row, record the actual ad account, reporting window, placement, numerator, denominator and metric definition. For this example we define an early-view rate as measured three-second views divided by impressions, using comparable videos at least three seconds long. Do not mix initial plays, unique viewers, selected attribution windows or other definitions into the denominator.

[Meta Insights breakdown documentation](https://developers.facebook.com/docs/marketing-api/insights/breakdowns/v19.0) describes reporting dimensions including placement and restrictions on which metrics can be combined. Use the supported combinations in your current API version or authorized export. A missing breakdown is unknown, not zero.

## Fictional example: the ranking reverses

Both fictional creatives have 1,000 impressions, but placements differ.

| Creative | Placement | Impressions | Three-second views | Rate |
| --- | --- | ---: | ---: | ---: |
| A | Feed | 200 | 100 | 50% |
| A | Stories | 800 | 160 | 20% |
| B | Feed | 800 | 360 | 45% |
| B | Stories | 200 | 30 | 15% |

The actual aggregate for A is 260 / 1,000 = 26%. For B it is 390 / 1,000 = 39%. A has the higher rate within both placements; B has more impressions in the higher-rate Feed placement. Simply ranking the aggregate by rate would identify B despite A's higher within-placement rates.

Choose a common, explicitly stated comparison mix before comparing. With 50% Feed and 50% Stories, the descriptive standardized rates are:

- A: 0.5 × 50% + 0.5 × 20% = 35%.
- B: 0.5 × 45% + 0.5 × 15% = 30%.

These are synthetic weighted rates, not the actual delivery results. Keep actual aggregate values, individual denominators and common weights visible. If one creative has no observations in a required stratum, the common-mix result is unavailable; do not fill with zero or invent a rate. The adjustment handles this one observed compositional difference, not unmeasured audience, time, bidding, targeting, conversion or placement effects. It does not establish causal creative superiority, a universal hook threshold or profitability.

When evaluating your own ad, compare a deliberate single-variable creative test where possible, hold other relevant conditions consistent, and examine actual purchases, acquisition cost and contribution where authorized. Review uncertainty and sample sizes before making a decision.

## Where TubeText fits

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer/output-schema) documents structured observations about accessible ad videos, including an opening hook, angle, offer, CTA, script and shots. Use those fields to classify patterns and develop original creative briefs using your own product evidence; do not copy another advertiser's protected footage or wording.

Public ad visibility or a long-lived creative does not establish spend, placements delivered, sales or profit. The Actor's content analysis does not retrieve the private delivery denominators used in this calculation, and cannot verify a competitor's actual conversion rate. Obtain performance rows from the account you are authorized to analyze and keep them separate from public asset observations. [Pricing](https://apify.com/tubetext/video-ad-analyzer/pricing) explains analysis and other events; failed analysis may still incur other fees. No ad, model call or Actor run was executed for this static example.
