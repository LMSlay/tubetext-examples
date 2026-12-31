# Reconcile TikTok assisted and referred conversions before comparing channel CPA

An awareness ad may introduce a product, while a customer later searches for it or returns directly. A different attribution report can legitimately credit a different channel for the same purchase. Adding both reports together does not create a second order.

## Separate the two categories

TikTok's November 2026 [Assisted Conversions help](https://ads.tiktok.com/resources/help/article/attribution-analytics-how-to-view-assisted-conversions-in-tiktok-ads-manager?lang=en) distinguishes attributed conversions in its Conversion Insights report:

- **Referred**: TikTok provided the final interaction in the conversion journey.
- **Assisted**: TikTok had an earlier interaction, while another channel supplied the final one.

The [overview documentation](https://ads.tiktok.com/resources/help/article/attribution-analytics-how-to-view-the-overview-page) describes Conversion Insights, including spend, acquisition cost, attribution windows and journey impact. Keep the event type, account, window, time basis and filters with the export. Within the matching report and scope, the two categories partition attributed conversions; that does not establish exclusivity with another platform's attributed total.

## Example: a synthetic order ledger

Suppose the advertiser has 100 distinct paid orders and has independently reconciled the paths with authorized first-party purchase identifiers in this *invented* example. Assume that the TikTok and last-touch reports happen to cover exactly the same order window and event definition.

| Journey group | Distinct orders | TikTok attributed? | Other-channel last touch? |
| --- | ---: | --- | --- |
| TikTok last | 20 | Yes (referred) | No |
| TikTok earlier, search/direct last | 30 | Yes (assisted) | Yes |
| No TikTok touch | 50 | No | Yes |
| Total distinct orders | 100 | 50 | 80 |

TikTok's assisted share in this example is `30 / (20 + 30) = 60%`. There are 50 TikTok-attributed orders, not 50 plus the 30 assists. Adding 50 TikTok-attributed orders and 80 other-channel last-touch orders incorrectly counts 130: the 30 overlapping orders are repeated.

If TikTok spend was $500, then spend per TikTok-attributed order is $10; spend per TikTok-referred order is $25. Both are descriptive ratios with named denominators. Neither says TikTok caused 50 or 20 incremental sales. A causal lift test needs an appropriate comparison group; the report alone does not supply that counterfactual.

## Before joining the exports

1. Choose one conversion event (for example, successful paid purchase, not an add-to-cart). Record timezone, currency, aggregation level, date basis, attribution windows and export timestamp.
2. Check that the referred and assisted rows came from the same TikTok Conversion Insights scope. Do not add overlapping campaign cohorts or independent platform claims.
3. If available and legitimately accessible, use the advertiser's own deduplicated order ledger to reconcile actual transactions. Do not assume the aggregate TikTok report contains per-order identifiers or an exact cross-platform join key. If you cannot establish the overlap, report it as unknown instead of subtracting an estimated number.
4. Retain separate last-touch, platform-attributed, ledger and incremental results. Review [TikTok's reporting discrepancy guidance](https://ads.tiktok.com/resources/help/article/conversion-discrepancies?lang=en) for attribution settings, date basis and timezone differences; do not force two reports to match.
5. Use [Touchpoints to Conversions](https://ads.tiktok.com/resources/help/article/conversion-insights-how-to-view-touchpoints-to-conversion-analytics?lang=en-GB) when available to inspect campaign paths, not to count every interaction as another purchase.

For the creative side, [TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer/input-schema) accepts specified public ad media URLs or supported advertiser-library inputs and documents hook, offer, script, CTA and shots. Attach those tags to a verified internal creative identifier when evaluating your own authorized results. A public creative and these observations cannot reveal competitor purchase paths, private attributed conversions, spend, CPA or causal lift; a model's suggested reason a hook could work is not performance proof. Review the [output schema](https://apify.com/tubetext/video-ad-analyzer/output-schema) and actual pricing before requesting analysis.

This is a static measurement example, not a live ad-report export or a TubeText execution.
