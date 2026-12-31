# Check Google Ads cart COGS coverage before ranking gross margins

A higher reported gross margin is not necessarily the best-performing advertisement. Missing product costs can cause a cart-data report to describe only the part of the basket for which cost information was supplied.

## Match the metric and report view

[Google's cart-data metrics guide](https://support.google.com/google-ads/answer/16564103?hl=en) gives an example where the item without cost of goods sold (COGS) is left out of the gross-profit and margin calculations. So a reported percentage can be based on a revenue subset rather than the whole basket. It is not safe to infer that a missing cost was zero or to multiply the reported margin by total cart revenue.

[Conversions with cart data](https://support.google.com/google-ads/answer/9028254) can report orders and the products ultimately purchased. The advertised-product view and sold-product view answer different questions. When analyzing cross-sell, Google compares the advertised and purchased item IDs; keep the actual report scope rather than grouping products by title or joining at inconsistent levels. Text ads without a product do not necessarily have a lead/cross-sell split comparable to Shopping ads.

## Synthetic comparison

Assume two disjoint Shopping campaign rows with the same currency, date basis, attribution scope and purchase metric. The figures represent aggregate attributed cart item revenue after discounts; there are no refunds or other revenue adjustments in this example. The COGS for some items in campaign A is absent from the feed.

| Metric | Campaign A | Campaign B |
|---|---:|---:|
| Total attributed cart revenue | $1,000 | $1,000 |
| Revenue of items with known COGS | $300 | $1,000 |
| Known COGS | $60 | $600 |
| COGS-covered revenue share | 30% | 100% |
| Gross profit of covered items | $240 | $400 |
| Gross margin on covered revenue | 80% | 40% |
| Advertising spend | $200 | $200 |

If the missing items in A are later confirmed in the merchant's own cost ledger to have $630 COGS, A's complete gross profit becomes 1,000 - 60 - 630 = $310 (31%). B remains $400 (40%). The complete-margin ranking reverses. Multiplying 80% by A's $1,000 revenue incorrectly claims $800 gross profit and treating missing cost as zero incorrectly claims $940.

The 30% coverage figure is an illustrative diagnostic calculated from your own matched cart lines, not assumed to be a built-in column. Before the $630 cost is verified, A's full gross profit and margin remain unknown. If the missing cost is $540, A ties B on gross profit; larger values favor B. Don't fill in a guessed supplier price as actual COGS.

With the confirmed $630 scenario, subtracting the $200 media spend gives $110 and $200 respectively, before other costs. Neither is net profit; fulfillment, payment fees, returns, service, and other expenses can matter.

## Quality gate for a creative review

1. Retain report date, scope, currency, campaign/ad/item identifiers, cart line quantities, discounts and the current conversion attribution definition.
2. Reconcile purchased item IDs against the applicable cost records. Distinguish absent cost from explicitly verified zero cost. Flag variant, currency, bundle and effective-date mismatches.
3. Report complete and covered-only margins separately; calculate coverage from matched revenue rather than count of SKU names. No valid denominator means the percentage stays unknown.
4. Compare advertised-item and sold-item reports separately. If an ad sells a different item, don't assume the advertised product's supplier cost belongs to that sold item.
5. Join creative tags only at a verified ad/asset mapping and compatible report granularity. Compare similar scopes and fully reconciled cost coverage before deciding which creative hypotheses to test.

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) documents hook, angle, offer, CTA, script and shot-list analysis for supported videos. It cannot retrieve competitor cart data or COGS, guarantee a complete cost ledger, or prove profitability. This is a static synthetic worksheet, not a live Google Ads or Actor result.

Primary sources: [cart-conversion metrics](https://support.google.com/google-ads/answer/16564103?hl=en), [cart-conversion overview](https://support.google.com/google-ads/answer/9028254).
