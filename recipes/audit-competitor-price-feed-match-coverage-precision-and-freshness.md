# Audit competitor price-feed coverage, match precision and freshness separately

A supplier may advertise excellent matching quality but still leave a large part of your product roster without usable current offers. Before choosing a retail monitoring tool, agree on three different measurements and the exact scope of the work.

A [vendor-published Lyreco case](https://competera.ai/resources/case-studies/leading-office-supplies-retailer) describes a product-matching pilot followed by a multi-country rollout. That is evidence of how a retailer values matching quality; the vendor's reported results do not establish your own coverage, pricing accuracy or return on investment.

## Build the acceptance roster before collection

- Select a fixed list of internal variants and target competitor markets or shops. Each intended check has one key, such as internal variant ID + retailer/market + observation window. Do not count repeated pages or retries as extra covered targets.
- Preserve the matched listing ID, source URL, observed model/GTIN where available, pack or quantity, condition, currency, seller scope and source timestamp. GS1 [identification guidance](https://support.gs1.org/support/solutions/articles/43000734071-how-many-gs1-gtins-do-i-need-for-my-products-) distinguishes size and colour variation. A similar title or image is not enough to override contradictory identity evidence.
- Set a freshness policy before collection. A four-hour maximum age is an illustrative business rule, not a platform guarantee.
- Keep `no candidate`, `not available at source`, `collection failure`, `candidate pending review`, `wrong match`, `verified but stale`, and `verified current price` distinct. Missing observations are not zero price or out-of-stock evidence.

## Static acceptance example

Assume a retailer requests 200 unique target checks. The current offer row, not each individual redundant seller record, is the evaluation unit. The numbers below are invented.

| Result as of the decision time | Target count |
|---|---:|
| Verified correct and within freshness limit | 140 |
| Verified correct but older than the limit | 12 |
| Reviewed candidate rejected as the wrong variant | 8 |
| Candidate returned, identity not yet reviewed | 10 |
| No candidate returned | 30 |
| Total target checks | 200 |

Different denominators answer different questions:

| Metric | Calculation | Result |
|---|---|---:|
| Candidate retrieval coverage | 170 / 200 | 85% |
| Match precision among reviewed candidates | 152 / 160 | 95% |
| Verified match coverage of target roster | 152 / 200 | 76% |
| Verified identity + current offer coverage | 140 / 200 | 70% |

Ten candidates remain unreviewed, so their correctness is unknown. If all ten prove wrong, precision across the 170 candidates is 89.4%; if all prove correct it is 95.3%. The measured 95% precision is conditional on the reviewed subset; do not generalize it to every target or a different market. The 30 missing candidates need source-level investigation before assigning a cause.

Now suppose the price/currency/offer terms on each of the 140 current matches are independently compared with the appropriate buyer-facing source at the relevant time. If 130 match, reported price agreement for the audited current matches is 92.9%; only 130/200, or 65%, satisfy all those acceptance checks. Freshness is not evidence of price accuracy. This also does not prove that a buyer paid the displayed price.

## Apply the checks to a recorded export

For existing authorized exports from [TubeText Amazon Product Search](https://apify.com/tubetext/amazon-product-search-scraper) or [TubeText Idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper), use the documented source fields as evidence, and assign missing identity and price components to the review queue. Amazon supports product discovery and optional public-page details; Idealo provides market-specific shop offers, and marketplace rows may not identify individual marketplace sellers. Neither public description promises independently audited match quality for every target, or visibility into all retailers' private inventory or actual orders.

Review samples stratified by retailer, country, category and variant ambiguity; keep a holding area for unknown or rejected ties. Track the cost per verified current price rather than the number of raw rows. A price alert or human decision should use only rows that pass the relevant checks, with the old observation clearly marked if the new one fails.

See [keeping incorrect matches out of a price history](keep-wrong-product-matches-out-of-price-history.md) for correction of an already approved mapping. These static counts and audit rules are not a live test, an observed TubeText accuracy score, a service-level agreement, or a recommendation to automatically reprice.
