# “See price in cart” is not a zero-dollar Amazon offer

A catalog export can have a product and a seller but no visible price. Before you calculate a price change or drop an item from an availability report, distinguish **price visibility**, **offer availability**, and **whether the lookup succeeded**.

[Amazon Creators API offer documentation](https://affiliate-program.amazon.com/creatorsapi/docs/en-us/api-reference/resources/offersV2) describes minimum advertised price (MAP): a price below certain manufacturers' thresholds may not display until a customer takes a further step. It documents availability separately from that restriction. A missing number without an explicit notice is not enough to diagnose MAP, and the API's field names are not assumed to appear in public-page exports.

## Fictional offer audit

Keep marketplace, child ASIN, condition, seller where known, and observed time consistent.

| What the source shows | What to store |
| --- | --- |
| Available listing with a visible $29.99 offer | Observed public item price $29.99; shipping and taxes separate |
| Active listing displays “See price in cart” and no price | Public price unknown, visibility gated; keep the observed availability separately |
| Product page explicitly says “Currently unavailable” | Observed unavailable, price unknown |
| Lookup fails and returns no offer fields | Unknown availability and price; keep the fetch failure separately |

In price history, leave a gap rather than substituting the crossed-out reference price, zero or the prior day’s number. Exclude gated and failed rows from cheapest-price comparisons while showing how many prices are missing. If you already have a legitimate receipt, keep its price in a separate transaction table; it doesn't backfill a public price observation.

[TubeText Amazon Product Search Scraper](https://apify.com/tubetext/amazon-product-search-scraper) documents public product observations such as price and review signals. Don't assume it provides a MAP classifier, a signed-in cart price or a checkout total. These examples are synthetic; no cart, checkout or Actor was used.
