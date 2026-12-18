# Audit TikTok Shop product-detail coverage before comparing providers

A discovery export with 100 rows does not tell you how many products you can actually compare. If your sourcing sheet needs a USD price and stock for a specific variant, measure how many unique products deliver both for the **same** SKU.

## Keep the shortlist fixed

1. Save the discovery export and timestamp. Choose a fixed set of US product IDs before requesting details. Deduplicate IDs; keep the original card count separately.
2. Give each provider the same IDs in the same time window. If a provider accepts only a shop or category URL, record which shortlist IDs it actually attempted; do not count unrelated returned rows as matches.
3. Join by product ID and, for variant-level work, by the expected SKU. Check price, currency and stock on that SKU. Do not pair a product card's headline price with an arbitrary variant's stock. Numeric stock of zero is data; an omitted field is unknown.
4. Assign one result per shortlisted ID: usable, matching detail incomplete, missing detail, or not attempted. Record unexpected IDs separately. If multiple detail records disagree, mark the match incomplete until reconciled.

## Example: five fictional shortlist entries

| Product | Detail returned | Result |
| --- | --- | --- |
| A | Requested SKU, USD price, stock `0` | Usable |
| B | Requested SKU and USD price; stock field absent | Incomplete |
| C | Only a different SKU | Incomplete |
| D | Attempted, no matching detail | Missing detail |
| E | Never submitted | Not attempted |

End-to-end coverage is **1/5**. Coverage among attempted IDs is **1/4**. If a separate test bill shows $0.10 for the whole workflow, cost per usable product is **$0.10**, not $0.02. With zero usable products, report the bill and zero yield; cost per usable product is undefined. These are fictional figures, not prices or run results.

## For a TubeText export

The [TikTok Shop Actor input schema](https://apify.com/tubetext/tiktok-shop-product-scraper/input-schema) documents US product URLs or IDs, plus store and category inputs. For store and category runs, `includeDetails` distinguishes full records from listing cards. Use the [output schema](https://apify.com/tubetext/tiktok-shop-product-scraper/output-schema) to inspect nested variant records before flattening the export. A store sample is not the full catalog, and a public stock value is not a guarantee of current inventory at checkout.

This is an export acceptance check, not a live benchmark or a claim about any provider's coverage.
