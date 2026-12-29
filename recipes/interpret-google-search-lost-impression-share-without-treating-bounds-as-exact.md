# Interpret Google Search lost impression share without treating bounds as exact

A low Search impression share does not, by itself, tell you whether the creative needs rewriting or the campaign needs a higher budget. The public ad library cannot answer either question.

## Read the right report

Google Ads defines Search impression share as received Search impressions relative to estimated eligible opportunities. Two companion fields describe loss attributable to insufficient budget and to Ad Rank. They need compatible campaign type, reporting level and dates. Google's help notes the campaign-level budget-loss column is unavailable in the ad-group report; rank loss can also be unavailable at the ad-group level when the campaign ran out of budget during the period.

The [Google Ads API v26 metrics reference](https://developers.google.com/google-ads/api/reference/rpc/v26/Metrics) documents reporting boundaries:

| Field | Raw example | Interpret as |
|---|---:|---|
| `search_impression_share` | 0.0999 | Below 10%, not an exact 9.99% estimate |
| `search_impression_share` | 0.1 | 10% |
| `search_budget_lost_impression_share` | 0.9001 | Above 90%, not an exact 90.01% estimate |
| `search_rank_lost_impression_share` | 0.9001 | Above 90% |
| missing metric | null | Not reported, not zero |

Do not use sentinel values as ordinary measured proportions when estimating counts, calculating differences or averaging rows. Keep the raw value and a human-readable boundary label.

## Example: same headline share, different causes

The following are invented campaign-level reports, not live Google results.

| Search campaign | Impressions | Share | Budget loss | Rank loss | Next diagnostic |
|---|---:|---:|---:|---:|---|
| A | 4,000 | 40% | 45% | 15% | Check budget constraint and marginal return |
| B | 4,000 | 40% | 5% | 55% | Investigate Ad Rank factors |
| C | 4,000 | Less than 10% | Above 90% | Not reported | Keep a bound; do not calculate exact totals |

For A and B, a rough eligible-opportunity denominator is 4,000 / 0.40 = 10,000 each, subject to estimation and rounding. For A, the budget-loss illustration is 4,500 opportunities and rank loss 1,500; B instead gives 500 and 5,500. These are illustrations of how to read the ratios, **not** a forecast of recoverable impressions or conversions. For C, 4,000 impressions with share below 0.1 implies an estimated denominator above 40,000, not exactly 40,040.04. Do not claim a precise figure from the bound.

## Keep competitor creative evidence separate

[TubeText Google Ads Transparency Video](https://apify.com/tubetext/google-ads-transparency-video) documents publicly visible video ads, video links, dates and creative IDs. These can be useful to analyze a message or hook. They do not reveal competitors' private auction eligibility, spend, impression share or conversion outcomes. Nor should Search campaign loss metrics be attributed to a YouTube creative simply because both appear in a Google report.

For your own authorized campaigns, verify reporting scope, account budget, bid constraints, keyword/landing-page relevance, and business return before changing spend. Request the relevant aggregate from the source rather than averaging shares across unlike campaign types; Google says impression share is tracked separately by campaign type. This guide uses synthetic numbers only; no Actor run, ad account access, campaign change or outcome test was performed.

Sources checked 2026-12-29:
- [Google Ads Help: get impression share data](https://support.google.com/google-ads/answer/7103314)
- [Google Ads Help: about impression share](https://support.google.com/google-ads/answer/2497703)
- [Google Ads API v26 metrics reference](https://developers.google.com/google-ads/api/reference/rpc/v26/Metrics)
