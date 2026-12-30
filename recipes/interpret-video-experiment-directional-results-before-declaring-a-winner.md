# Interpret video experiment directional results before declaring a winner

A creative breakdown can tell you what changed. It cannot tell you whether the change improved a business metric. Even an experiment with a better-looking observed CPA can lack enough evidence to decide.

## Set the question before looking at the result

In the authorized Google Ads account, use a video experiment with a control and a treatment. Predefine the success metric, conversion action, reporting window, planned duration and comparison criteria. Keep the creative revisions, intended audience, bidding strategy and other campaign settings in the record. Avoid labeling a whole-creative change as an isolated hook test if the offer, voiceover or CTA also changed.

Google distinguishes early directional results (70% or 80% certainty) from its completed 95% results. Its video-experiment help also documents a 100-conversion threshold for campaign-level conversion metrics in this experiment type; click and view metrics have no stated action-count minimum, but still need statistical evidence at the selected level. Do not substitute a combined conversion count across arms for an under-threshold campaign. Other experiment types can have different requirements.

Sources: [monitor video experiments](https://support.google.com/google-ads/answer/10436252?hl=en-en), [create a video experiment](https://support.google.com/google-ads/answer/10436762?hl=en).

## Separate the creative evidence

For videos you own or are authorized to use, [TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer/input-schema) supports direct video links; its [output schema](https://apify.com/tubetext/video-ad-analyzer/output-schema) includes identifiers when available, duration, hook text/type, angle, offer, CTA, shot list, and variation ideas. Keep those as descriptive evidence with a reviewed asset/version identifier. A generated rationale or suggestion warrants a hypothesis, not a performance claim.

The analyzer does not provide private campaign performance or experiment confidence intervals. Join the creative record to your own authorized, matching report using your verified identifiers and window. A missing creative analysis is not zero performance.

## Example: two arms, fictional numbers

Assume the same reporting period and the same conversion action in both arms, with purchase CPA selected before running the test:

| | Control | Treatment |
|---|---:|---:|
| Spend | $1,000 | $1,000 |
| Impressions | 100,000 | 80,000 |
| Clicks | 1,500 | 1,600 |
| Attributed purchase conversions | 80 | 90 |
| CPM | $10.00 | $12.50 |
| CTR | 1.50% | 2.00% |
| Observed purchase CPA | $12.50 | $11.11 |

CTR = clicks/impressions. CPM = spend/impressions × 1,000. CPA = spend/purchase conversions. Treatment CTR is 33.3% higher relative to control; observed CPA is 11.1% lower. Equal spend did not produce equal impressions. Google explains that the arms can win auctions at different prices while user assignments do not overlap.

The combined 170 purchases do not solve the two campaigns' individual conversion-data shortage (80 and 90). If the experiment interface shows collecting data or insufficient data for conversion metrics, record that status and do not claim a purchase-CPA winner.

A second fictional, later report might have adequate purchase counts and show a CPA difference estimate of -11%, with a **reported** 95% interval from -23% to +8%. Because the interval includes zero, it is compatible with no difference under the test's assumptions. Don't declare statistical equivalence, guarantee a positive result or label the original hook a winner. The interval is illustrative and is not calculated from the first table. Even if a different metric, such as CTR, is significant, the predefined CPA decision remains separate.

## Reporting checklist

- Preserve experiment ID, campaign arms, exact creative revisions, chosen success metric, time range and data freshness.
- Store spend, impressions, clicks, matching conversion-action counts, raw metric estimates and the platform-reported evidence status at the chosen certainty level.
- Distinguish directional evidence, inadequate data, inconclusive results and conclusive differences.
- Assess creative production cost, product margin, refunds and other costs separately before making a business-profit claim. Reported conversions and CPA are not net profit.
- Treat the decision to stop or extend an experiment as a budget and design decision. Don't mechanically reset, repeatedly change the metric or selectively stop at a favorable reading.

This is a static worked example, not an Actor run or a live ad experiment. No campaign access, spend, conversion tracking, confidence estimation, or actual creative performance is demonstrated.
