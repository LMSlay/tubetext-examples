# Compare supplier photo matches at your actual order quantity

*Disclosure: I maintain TubeText. The offers below are fictional. No supplier was contacted and no search was run for this guide.*

A reverse image search can turn a public product photo you have permission to use into a shortlist. A close-looking result does not establish the manufacturer, exact variant or whether the seller will quote the listed price for your quantity.

Before sorting on price, match the dimensions, material, variant and how many pieces are in each quoted unit. Then compare the minimum order quantity (MOQ) and the price tier for your planned quantity. [Alibaba’s developer reference](https://developer.alibaba.com/docs/api.htm?apiId=54717) treats minimum quantity, unit, currency and quantity-tier prices as separate fields.

## Example: you need 150 pieces

| Candidate | Displayed offer | What to do |
| --- | --- | --- |
| A | US$0.90 per piece from 1,000 pieces | Exclude for this 150-piece comparison, unless a supplier confirms a different tier. The displayed minimum is US$900 in goods, before other costs. |
| B | US$1.60 per piece for 100–199 pieces | At 150 pieces, the illustrative goods subtotal is US$240. Still check freight and other costs. |
| C | ¥12 per pack, minimum 20 packs | Keep the row but do not rank it until the supplier confirms pieces per pack and the price for your quantity. If there are six per pack, 150 pieces is 25 packs; a confirmed ¥12 at that tier would be ¥300 in goods. |

The same SKU and quantity can still have different packaging, delivery terms, freight or duties. Keep the currency and quote date, and compare delivered costs to the same destination and on the same terms. The table is not a quote or a margin estimate.

## What to keep from the export

The [TubeText supplier-by-image Actor](https://apify.com/tubetext/alibaba-yiwu-image-search) documents listing links, displayed prices and currencies, and MOQ text, number and unit where available. Preserve these raw fields next to separately verified pack size, price tier and delivery terms. Alibaba and Yiwugo calculate their match scores differently; a larger score on one source does not establish a better match than a smaller score on the other. Check the actual listing before adding it to a buying shortlist.

If you already have saved rows, apply those checks before running another search. For a new search, the [Pricing tab](https://apify.com/tubetext/alibaba-yiwu-image-search/pricing) lists the image-search event, extra-match event and applicable start fee. The README describes a charge per eligible source, not one charge for every returned listing.
