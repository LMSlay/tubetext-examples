# Compare the price of the exact Amazon child ASIN

A search card can help find a product family. It doesn't establish the price for the size, color or pack you want. Amazon's [listing documentation](https://developer-docs.amazon.com/sp-api/lang-en_EN/docs/retrieve-a-product-type-definition) distinguishes the parent variation container from child listings. Use the parent for grouping, not as your only key for recording a price.

| Fictional observation | Recorded price | Usable for the black 1 L bottle? |
| --- | ---: | --- |
| Family card, selection unverified | $12 | No: record as discovery only |
| Blue 500 mL, child A | $12 | No: different size and color |
| Black 1 L, child B | $18, shipping included | Yes, after matching seller terms |
| Black 1 L, child B, second seller | $16 + $4 shipping | Yes; compare $20 delivered against seller A's delivered total |

For a price history, keep marketplace, child ASIN, selected variant, seller, condition, shipping context and observation time. Keep the source link too. If the product page resets the selected variant, confirm the child and price together rather than borrowing a price from the first screen. If the exact child is unavailable, don't substitute a different size. Report no verified comparable offer.

The [TubeText Amazon Product Search Scraper](https://apify.com/tubetext/amazon-product-search-scraper) can provide public search or product observations. Treat a saved search result as a shortlist until you have confirmed the selected child and the relevant seller terms. This guide doesn't assume every result includes variation relationships or final checkout prices. See [Featured Offer versus delivered price](amazon-featured-offer-vs-lowest-price.md) for comparing sellers. Example data is fictional; no Actor or checkout was run.
