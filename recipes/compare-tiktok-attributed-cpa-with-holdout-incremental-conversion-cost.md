# Compare TikTok attributed CPA with holdout incremental conversion cost

A video with an attractive hook and low attributed cost per purchase may not produce the most additional purchases. Attribution and incremental impact answer different questions. Do not treat public ad-library duration, visible engagement or a persuasive angle as evidence that a conversion would not have happened without the ad.

[TikTok's Conversion Lift Study](https://ads.tiktok.com/resources/help/article/about-conversion-lift-study) compares a test group with an ad-withheld control group, reports additional conversions, cost per incremental conversion (CPIC), incremental ROAS and confidence. It is a managed service with eligibility, spend and study-duration requirements. The example below is deliberately idealized; it is not TikTok's proprietary estimator, an available self-service option for every account, or a statistically validated test.

## Synthetic comparison with unequal group sizes

Assume two separate randomized studies with the same purchase definition, time window, qualifying audience and measurement coverage. Every counted conversion here is a distinct purchaser, control group has no tested ad spend, no overlap across the two studies, and there is no modeled delayed conversion adjustment.

| Study | Test people | Test purchasers | Control people | Control purchasers | Spend | Attributed purchases |
|---|---:|---:|---:|---:|---:|---:|
| A | 8,000 | 240 | 2,000 | 55 | $800 | 100 |
| B | 8,000 | 200 | 2,000 | 40 | $800 | 80 |

For a simple test-scaled comparison:

- A: 3% test vs 2.75% control; expected baseline purchasers at test population is 220. Estimated incremental purchasers = 20.
- B: 2.5% vs 2%; scaled baseline = 160. Estimated incremental purchasers = 40.
- A attributed CPA = $8; B attributed CPA = $10. A looks better by attribution.
- A modeled incremental cost per purchaser = $40; B = $20. B has the lower incremental-cost point estimate in this example.
- A's relative lift estimate is about 9.09%; B's is 25%. The differences in conversion rates are 0.25 and 0.5 percentage points respectively. Do not compare relative lift without the baseline.

It would be incorrect to subtract the raw control purchaser counts from the test counts because the groups differ in size. A zero or negative incremental estimate does not imply a meaningful positive CPIC; mark that ratio unavailable or not interpretable, rather than ranking it as a bargain. Uncertainty matters: these point estimates alone do not establish which creative wins or whether either lift reliably exceeds zero. Use the eligible study's actual confidence intervals or significance and method, including modeling and the scope of campaigns and conversions under test.

## Tie creative evidence to the right measurement

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) documents analysis of specified creative links (including TikTok), hook, angle, offer, CTA, script and shots. Those fields describe the creative, not customer counterfactuals. Store creative revision IDs and source evidence beside, but not in place of, authorized campaign data. Use separate records for each study's audience split, goal, period, spend, attribution window, incremental estimates and uncertainty. If a study covers an entire campaign or channel, do not assign the full measured lift to every creative in it.

Only compare estimates from suitably designed, comparable tests; keep business contribution and fulfillment costs separate from conversion and revenue measures. No live ad campaign, lift study, paid Actor or AI was run for this example. See [attributed ad results vs observed hooks](compare-observed-video-hooks-with-attributed-ad-results.md) and [creative coding vs measured brand lift](separate-video-creative-coding-from-measured-brand-lift.md).
