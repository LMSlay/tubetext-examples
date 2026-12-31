# Compare TikTok creative CPA at equal conversion maturity

Two ad groups may show different cost per acquisition on the day after exposure because their customers take different amounts of time to convert. A fast first-day reading is useful operationally, but it does not establish the final relative performance of the creative.

TikTok's [Time To Conversions documentation](https://ads.tiktok.com/resources/help/article/attribution-analytics-how-to-view-time-to-conversions) (November 2026) describes a delay distribution for attributed events, with a conversion-count-weighted average and an indication of when the observed distribution reaches 80% coverage. Its [Performance Comparison documentation](https://ads.tiktok.com/resources/help/article/about-attribution-analytics-performance-comparison?lang=en) describes alternate click/view attribution windows and the choice of impression date versus actual event date. Use impression-date reporting when comparing to the corresponding Ads Manager delivery data. Keep the attribution type and window fixed when comparing delay patterns.

## Synthetic example: two mature seven-day click-through cohorts

Assume both cohorts used the same purchase event, click-only attribution, currency, reporting date basis and $600 spend. The numbers are invented disjoint delay buckets, not four independent attribution-window totals.

| Delay bucket | A attributed purchases | B attributed purchases |
| --- | ---: | ---: |
| Day 1 | 50 | 30 |
| Day 2 | 20 | 20 |
| Day 3 | 10 | 10 |
| Day 7 | 20 | 60 |
| Other days within this example's window | 0 | 0 |
| Total after day 7 | 100 | 120 |

- At day 1, CPA is $12 (A) vs $20 (B); at day 7 it is $6 vs $5. The rankings reverse.
- Average observed delay, weighting each bucket by its purchases, is 2.6 days for A and about 4.33 for B. Do not average the four displayed day numbers equally.
- A reaches 80% of its seven-day total by day 3 (80/100). B has only 50% then (60/120) and reaches the threshold on day 7. This is retrospective coverage within the observed window, not a claim about all eventual purchases.

If the dashboard instead supplies cumulative results of 50 purchases in a one-day window and 100 in the seven-day window for the same scope, do not add them to make 150 purchases. Under a nested and otherwise identical attribution definition, the difference is another 50 attributed events within the longer window, not proof of 50 incremental purchases caused by the ad.

## Practical review

1. Store the exact report window, event, impression or event date basis, account timezone, attribution type, and event-count rule. Retain spend and the identity of the ad group and creative. The [ad group settings guide](https://ads.tiktok.com/resources/help/article/attribution-settings-at-the-ad-group-level?lang=en) explains attribution settings are fixed after publication; available choices can depend on the setup.
2. Compare equally mature interaction cohorts and account for incomplete or delayed reporting. If recent rows have not had enough time to mature, label them preliminary rather than treat missing future events as zero or extrapolate them from this example.
3. If the delay report is aggregated by campaign or ad group, do not assign that full distribution to every creative in it. For creative-level decisions, separately verify the relevant authorized measurement scope.
4. Review creative revisions independently: opening hook, offer, demonstrations and CTA may suggest hypotheses, but neither a later conversion nor a shorter delay proves a specific visual element caused the purchase.

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) provides creative descriptions and structure for supplied video links. It does not expose a competitor's private conversions, lag distribution or spend. A buyer can align public or authorized creative annotations with their own separately obtained report, without reconstructing anyone's private data. See [attributed CPA versus measured incrementality](compare-tiktok-attributed-cpa-with-holdout-incremental-conversion-cost.md).

All example metrics are synthetic. No campaign, Actor, AI or actual reporting account was run or accessed.
