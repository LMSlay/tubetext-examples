# Keep Amazon holiday return windows separate from refund-cohort maturity

A holiday product with three returned units so far may look better than a product with nine. But the buyers may still be allowed to return holiday orders, and the seller may already have refunded units that have not come back.

For Amazon's US 2026 holidays, [Amazon's December 4 announcement](https://www.aboutamazon.com/news/retail/amazon-holiday-return-policy) describes a seasonal return-window extension: most products bought from Nov 1 through Dec 31 have a Jan 31, 2027 return deadline, with Jan 15 for Apple-branded products in that interval. Confirm actual order-specific eligibility and exceptions; the general announcement is not an order-level entitlement or a guarantee that a shipment or refund will be completed by the deadline.

## Separate three dates before comparing product quality

1. **Order cohort and policy cutoff:** group actual eligible purchased/shipped units by market, seller SKU, exact ASIN, fulfillment channel and purchase interval. Preserve the confirmed deadline for the order rather than infer it from today's listing or from the brand alone.
2. **Return event and physical receipt:** use authorized seller records. Amazon's [FBA Returns Report](https://developer-docs.amazon/sp-api/docs/report-type-values-fba#fba-returns-report) records items received back at its fulfillment centers. The separate [seller-fulfilled Returns Reports](https://developer-docs.amazon/sp-api/docs/report-type-values-returns) report requests and explicitly exclude FBA returns and returnless refunds. Do not treat one report as a complete cross-channel refund ledger.
3. **Financial reconciliation:** match the seller's own payment/refund, fee, reimbursement and return/disposition records to the original order item. An open request, physical receipt, financial refund, replacement shipment and reimbursement are distinct events. Include confirmed returnless refunds from the payment records and avoid double-counting a single unit's successive events. If a line cannot be matched unambiguously or exports are incomplete, leave it open for reconciliation. A reporting or transit delay can outlast the policy cutoff.

The [TubeText Amazon product scraper](https://apify.com/tubetext/amazon-product-search-scraper) [public output schema](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) includes ASIN, public price, rating, rating count, optional seller and a displayed recent-purchase signal. Use these as dated competitor listing context and to shortlist relevant ASINs. They are not a private order cohort, return report, realized sales quantity or exact return eligibility. Public review excerpts may suggest a defect worth investigating, not establish its return rate.

## Fictional worksheet

The illustrative rows use correctly matched **unique units** and policy cutoffs confirmed in the hypothetical order records. Counts refer to physically received returns, not refund transactions. The export dates and amounts are examples, not observed merchant data.

| Cohort | Eligible shipped units | Received returns at Dec 28 | Confirmed deadline | Status at Dec 28 |
| --- | ---: | ---: | --- | --- |
| Prior nonholiday cohort | 100 | 9 | Nov 15 | Elapsed and reconciled (assumed for example) |
| Eligible Dec holiday cohort | 100 | 3 | Jan 31, 2027 | Still open |
| Eligible Apple holiday cohort | 20 | 2 | Jan 15, 2027 | Still open |
| Exception, actual deadline unknown | 20 | 0 | Unknown | Unknown |

The physical return-to-shipped-unit observations are 9%, 3% and 10% respectively. The 3% is **not** the holiday cohort's final rate. The zero in the fourth row is not confirmation of no future returns. For like-for-like analysis, compare a fixed elapsed interval after shipment, and still flag differing policy exposure, pending returns and sample composition. Do not estimate a competitor's rate from a public rating count or rounded recent-purchase label.

If the three holiday receipts correspond to units A/B/C, and the seller's payment ledger confirms a refund for B and a separate returnless refund for D, the count of physically returned units remains three while confirmed refunded units are two. B appears in both ledgers; adding counts to infer five affected units would double-count it. The union is four distinct units; the monetary amount needs the actual refund and fee records, not the listing price.

At Feb 1, even an elapsed Jan 31 cutoff cannot close a cohort if a previously accepted return is in transit or the export is missing. Record provisional vs reconciled separately, use a later follow-up for unresolved events, and avoid treating today's incomplete return ledger as final margin. This is an operational comparison method, not tax or accounting advice.

Documentation checked Dec 28, 2026. Static worksheet only; no merchant data, Seller Central account, API call, Actor run or refund initiated.
