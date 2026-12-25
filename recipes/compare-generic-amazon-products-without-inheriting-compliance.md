# Compare generic Amazon products without inheriting another seller's compliance evidence

Two unbranded products can look identical in search results and still require different listing, sourcing and safety checks. For a US children's-product sourcing shortlist, keep commercial comparisons separate from product and seller-specific eligibility.

## Build a shortlist, not an approval list

- Record the marketplace, ASIN, product URL, title, observed price and currency, and collection time. Capture brand and specifications when available. Do not turn an absent brand field into a confirmed generic product.
- Identify your own proposed model, manufacturer, materials and intended age/use from authorized supplier records. A competitor photo cannot establish these facts about your product.
- Amazon's [generic product guidance](https://sell.amazon.com/blog/sell-generic-products) says sellers must create their own listing for a product similar to someone else's generic listing. Public visibility does not establish that your seller account can offer that item.
- Keep an independent safety evidence checklist. The [CPSC children's-product certificate guidance](https://www.cpsc.gov/Business--Manufacturing/Testing-Certification/Childrens-Product-Certificate) describes required testing and certification for children's products subject to applicable rules. Which rules, tests and exceptions apply depends on the actual product. The party responsible for certification should review its model and batch coverage, underlying reports and applicable import requirements, with qualified assistance where needed. The [CPC FAQ](https://www.cpsc.gov/FAQ/CPC) addresses reliance on another party's test evidence; copying someone else's certificate is not equivalent to issuing a valid certificate for your own product.
- Consult the current [Seller Central compliance help](https://sellercentral.amazon.com/help/hub/reference/external/GUTZ2R2DD6P2UMVB) and your authorized account's requirements for the exact proposed listing. A public listing or a supplier's claim is not confirmation of that account's review outcome.

## Fictional comparison

| Candidate observation | Supplier evidence for proposed product | Own account status | Research decision |
|---|---|---|---|
| A: Generic, $12.99 | Similar photograph only | Unknown | Hold: model identity, testing and account evidence missing |
| B: Generic, $15.99 | Report for a different model | Unknown | Hold: report scope mismatch |
| C: Branded, $18.99 | No brand authorization evidence | Unknown | Hold: do not relabel or copy a branded listing |
| D: Brand not returned, $10.99 | No model information | Unknown | Hold: don't assume generic |
| E: Generic, $16.99 | Model-specific documents collected for qualified review | No decision yet | Review the documentation and account requirements; not approved |

All values are invented; the table illustrates missing-evidence gates, not a certification or a recommendation to source any product. Even E cannot be classified as approved. Price ranking is a separate exercise and does not override these gates. If the product is materially changed, recheck whether existing evidence still covers it before depending on it.

## Where TubeText fits

[TubeText Amazon Product API & Scraper](https://apify.com/tubetext/amazon-product-search-scraper) helps organize public market observations. Its [output schema](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) documents optional `asin`, `country`, `marketplace`, `url`, `title`, `price`, `currency`, `rating`, `reviewCount`, and detail fields such as `brand` and `details`. Filter successful status and valid identity; missing data or non-successful requests remain unknown. Preserve separate source and retrieval timestamps. Reviews, sales signals and listed specifications do not prove product safety or testing.

The Actor does not inspect private seller-account restrictions, validate CPCs, verify laboratory report scope, or make approval decisions. Use the resulting shortlist only as an input to your own authorized sourcing and compliance review, and consult current official requirements before importing or listing. Product/detail and Actor Start charges can apply; see current pricing. No actual product, test report, account, purchase or Actor run was used for this static example.
