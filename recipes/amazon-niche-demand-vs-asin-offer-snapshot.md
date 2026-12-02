# Separate Amazon niche demand from a current ASIN price

Start with the question you need to answer. “Are shoppers buying products for this use case?” and “What price is displayed for these three comparable ASINs today?” need different evidence.

| Question | Source | What to record |
| --- | --- | --- |
| Are shoppers searching for and buying in this niche? | Amazon's [Product Opportunity Explorer](https://sell.amazon.com/tools/product-opportunity-explorer/) in Seller Central | Marketplace, niche, reporting window, and the specific search, purchase, or return metric. |
| What does a comparable product listing show today? | A dated Amazon listing snapshot or the [TubeText Amazon Product Search output](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) for a shortlist of known ASINs | Marketplace, exact ASIN and variant, observation time, displayed item price, and condition if verified. Keep a missing price blank. |

Amazon groups niches using products shoppers view or buy after searching. A niche is broader than a single product row. A monthly sales label or rank displayed for an individual ASIN is not the niche search volume or the conversion rate. Do not sum ASIN sales labels into a market estimate or use reviews as a count of units sold.

### Fictional shortlist

An analyst studying portable stands finds a compact model at $24 and a full-size model at $36 in the same marketplace. That establishes two displayed item prices in this example. A $12 gap is not evidence of unmet demand, and the full-size model is not a like-for-like comparator. Keep the compact model in the price sheet, note the variant difference, and consult the appropriate niche and reporting window in Seller Central to support a demand claim.

For a buying decision, confirm [delivered price and offer context](amazon-featured-offer-vs-lowest-price.md) separately. For selling, account for product cost, shipping, fees, and returns rather than treating the display price as margin. This is a static example; no Seller Central account was accessed and no Actor was run.
