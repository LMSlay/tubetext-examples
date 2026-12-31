# Reconcile TikTok unique reach before comparing cost per 1,000 people reached

Two ad groups can show the same video to many of the same accounts. Adding their reach figures will overstate campaign coverage, lower the calculated cost per reached account, and make a creative portfolio look less repetitive than it was.

## Three metrics, two different denominators

[TikTok's reach documentation](https://ads.tiktok.com/resources/help/article/what-is-reach?lang=en) distinguishes exposures from the number of accounts reached. Reach is ordinarily estimated, and some breakdowns also use modeling. The Frequency Breakdown Report for Reach & Frequency buying is a stated exception with exact reach. Reach is not population size or unique people across platforms.

[TikTok's basic metric definitions](https://ads.tiktok.com/resources/help/article/basic-data?lang=en&redirected=2) separate frequency, CPM and cost per 1,000 people reached. For a matched reporting scope, the conceptual calculations are:

- CPM: spend / impressions × 1,000.
- Cost per 1,000 reached: spend / unique reach × 1,000.
- Frequency: impressions / unique reach.

Use the platform's own reported results where available, especially when modeling or rounding makes these arithmetic approximations.

## Original synthetic campaign comparison

Same currency, date range, objective and hypothetical scope. The figures in this exercise are exact invented sets, not actual TikTok estimates.

| Portfolio | Spend | Impressions | Reach |
|---|---:|---:|---:|
| A / group 1 | $60 | 12,000 | 8,000 |
| A / group 2 | $60 | 12,000 | 8,000 |
| A / campaign total | $120 | 24,000 | 10,000 |
| B / campaign total | $100 | 20,000 | 10,000 |

In A, 6,000 accounts saw both groups. The campaign reach is 8,000 + 8,000 − 6,000 = 10,000, not 16,000. Both campaigns have a CPM of $5.

| Portfolio | CPM | Cost per 1,000 reached | Frequency |
|---|---:|---:|---:|
| A (incorrect summation) | $5 | $7.50 | 1.50 |
| A (campaign total) | $5 | $12.00 | 2.40 |
| B (campaign total) | $5 | $10.00 | 2.00 |

The incorrect reach denominator makes A look cheaper than B for coverage. The correct denominator reverses that ranking. It also reveals greater repeated exposure in A. Neither result proves creative fatigue, purchases, or incremental sales; those require additional evidence.

## Reporting checks

[TikTok's guidance on mismatched totals](https://ads.tiktok.com/resources/help/article/troubleshooting-why-ad-metrics-may-not-add-up?lang=en) explains reach deduplication across reporting levels, overlapping interest/behavior/audience dimensions, and deleted campaign elements. Use the campaign-page total at the intended scope rather than summing reach columns. If deleted ads or groups are missing from an export, verify the status filter before interpreting the discrepancy.

- Keep the date, currency, buying type, campaign scope and filters stable. Do not sum daily reach and describe it as unique weekly reach.
- Compare spend and impressions only from a matched, nonduplicated export. When joining creative tags, prevent a multi-label creative from replicating delivery counts.
- If the campaign total is not available, leave combined reach and its cost/frequency unknown; don't silently substitute a sum. Missing values are not zero.
- Do not treat a difference between a modeled dimension and its total as measured overlap. For concurrent campaigns, use the platform's appropriate deduplicated scope rather than adding campaign reach.
- Code hooks, offers and calls to action separately from performance metrics. Assess repeated exposure together with time-matched response and business results from an authorized campaign report.

## Where TubeText fits

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer/input-schema) documents analysis of specified video sources including authorized TikTok links or supported ad datasets, and structured creative observations such as hooks, scripts and shots. Join those observations to your own authorized reporting export using independently verified ad/creative identifiers; keep unidentified matches unresolved. It does not establish access to an advertiser's private deduplicated reach, frequency, spend, conversion data or audience overlap. A competitor's public creative is a reference, not a performance report.

All numbers are synthetic. No live Actor, private advertising data, ad changes or paid runs were used.
