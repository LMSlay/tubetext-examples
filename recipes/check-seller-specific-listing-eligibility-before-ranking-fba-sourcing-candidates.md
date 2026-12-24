# Check seller-specific listing eligibility before ranking UK FBA sourcing candidates

A public Amazon listing may look profitable yet be unavailable to a particular selling account. Keep product discovery, permission to sell, and economics as three separate gates.

A [UK FBA sourcing discussion](https://www.reddit.com/r/FulfillmentByAmazon/comments/1yordbm/sourcing/) illustrates the problem: a seller reports using a paid research tool but seeing eligibility disagree with Seller Central. This is a self-reported experience, not a verified diagnosis. SellerAmp's [own troubleshooting note](https://support.selleramp.com/portal/en/kb/articles/eligible-to-buy-issues) identifies a concrete check: the marketplace selected in the research tool and in Seller Central must agree. It also offers an [authorized restrictions checker](https://selleramp.com/restrictions/). Do not assume either tool is wrong based solely on the report.

## Three gates

1. **Find the exact candidate.** Start with authorized supplier catalog records (including pack size, variant, actual cost and availability) and [TubeText Amazon product data](https://apify.com/tubetext/amazon-product-search-scraper) for public product observations in the intended marketplace. Record the actual child ASIN, marketplace, price and timestamp; never transfer a parent's sales signal to a child without evidence. A public monthly purchase signal is not your own sell-through forecast.
2. **Check the specific selling account.** In Seller Central, or via [Amazon's authorized Listings Restrictions operation](https://developer-docs.amazon/sp-api/reference/getlistingsrestrictions), verify the account, marketplace, exact ASIN and intended condition. Preserve the observation time and reasons/instructions if restrictions are reported. An empty restrictions result means none were reported for that request at that time, not a permanent guarantee. A missing, failed or mismatched response is unknown, not clear. The public TubeText output does not include these account permissions. Do not share credentials or private account IDs in a public table.
3. **Estimate unit economics only after the first two checks.** Use the actual variant-specific supplier quote and an [Amazon UK fee estimate](https://sell.amazon.co.uk/pricing/estimate), including relevant taxes, fulfilment, shipping, prep, storage, returns allowance and any other costs. An observed price is not a realized sale. Review eligibility and quotes again before committing to inventory.

## Worked example (synthetic, GBP)

Assume a target of £3 estimated profit and 30% return on goods cost, with quoted cost £8 per unit. The simplified fee column is assumed to contain *all other* estimated costs; in a real analysis document each component and use your own ROI denominator. These invented IDs are not real ASINs.

| Candidate | Price | Other unit costs | Authorized restriction observation | Exact variation verified? | Disposition |
|---|---:|---:|---|---|---|
| A | 16 | 4 | UK, exact account/ASIN/new, none reported | yes | Review candidate: £4, 50% |
| B | 20 | 4 | UK, approval required | yes | Hold despite attractive apparent spread |
| C | 20 | 4 | Not checked | yes | Unknown |
| D | 20 | 4 | US result only | yes | Unknown for UK |
| E | 12 | 3 | UK, none reported | yes | Below target: £1, 12.5% |
| F | 20 | 4 | UK, none reported | no | Hold for exact variant |
| G | 20 | unknown | UK, none reported | yes | Cost incomplete |

Suggested evidence key: (authorized selling account, marketplace ID, ASIN, condition). Store the checked time, source, response status and restriction reasons separately. Do not reuse another account's result, a different condition or a different marketplace. Recheck stale results before a purchase, and record actual sales and settled costs separately from estimates.

## What the existing tool can and cannot supply

The [TubeText output schema](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) describes public observations such as ASIN, currency, displayed prices, coupons and monthly purchase signals when available. Optional details include seller-related information. It does not provide your account eligibility, historical Buy Box shares, actual order outcomes, or complete supplier costs. The sample above uses fictional inputs and decision states: it is a static checklist, not an integration, live run, listing approval or profit claim. Use only authorized account records and data sources; no automated purchase or listing submission is implied.
