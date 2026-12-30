# Separate FBA Grade and Resell relisting from realized recovery

An eligible returned unit that has been relisted is not the same as a unit sold for cash. For a sourcing-margin workbook, keep the original sale and return separate from the subsequent recovery transaction.

## Compare three records for the same cohort

1. Returned units: track the original ASIN, SKU, return date and original refund.
2. Relisted units: record the disposition, condition, actual relisting date and the processing fee. Amazon's US value-recovery program now calls its two services Restore to New and Sell as Used. Participation or an eligible category does not establish that every returned unit can be relisted. The US help guidance indexed for this program describes a $1.50–$4.10 processing fee for successful relistings; it also identifies September 30, 2026 as the effective date for existing Restore to New participants. Verify your actual size/weight fee, enrollment and transaction in Seller Central before applying it.
3. Sold units: reconcile the later sale, selling/fulfillment fees, storage, later refunds and any disposition costs for unsuccessful units. A listing price is not realized proceeds.

Amazon's February 2026 announcement also describes automated used-price adjustments when new prices or discount settings change, with a manual used-price adjustment opting the item out of those updates. Keep the actual offer condition, timestamp and price source; do not use today's new price as historic used revenue. Amazon's published recovery percentages are gross, before applicable fees, rather than guaranteed net margins.

## Worked example — invented figures, USD

Twenty returned units originally sold at $30 each. Assume those original sales are fully refunded for this illustration; the following is only the incremental recovery ledger.

| Disposition | Relisted | Resold by cutoff | Resale proceeds | Relisting fees |
|---|---:|---:|---:|---:|
| Restored new | 8 | 4 | $120 | $16 |
| Graded used | 6 | 3 | $54 | $12 |
| Not relisted | 0 | 0 | $0 | $0 |
| Total | 14 | 7 | $174 | $28 |

The six failed-to-relist units go to another disposition; seven more units are still relisted but not sold. Assume $2 per successful relisting in this example only, $50 actual selling and fulfillment fees on the seven new sales, $4 incremental storage and $6 disposal costs, with no subsequent resale refunds at this cutoff.

- Relisted share: 14/20 = 70%.
- Sold share of returned units: 7/20 = 35%.
- Gross recovered against original sale value: $174/$600 = 29%.
- Net recovery after these incremental costs: $174 − $28 − $50 − $4 − $6 = $86, or about 14.3% of the original sale value.

The fee on successfully relisted units includes those that have not sold. Do not add projected revenue on these seven units to $86. Their future returns and expenses remain open. None of the above is a fee quote or final SKU profitability; the original product cost, original sale/refund ledger, taxes and other expenses remain separate.

## Public pricing versus private account evidence

The [TubeText Amazon Product API](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) exposes public product-level prices, list prices, ASINs and optional seller and product details. Use them to screen current new-price benchmarks with marketplace, currency and timestamp recorded. The published schema does not promise a complete used-condition offer ladder. It cannot see your return cohort, FBA disposition, fee postings, account eligibility, condition grading or realized recovery. Bring those from your own authorized Seller Central reports; never infer them from review counts, a buy-box price or a sales badge. This is static educational analysis, not a run or a seller-account change.

Sources checked 2026-12-30: [Amazon US value-recovery help](https://sellercentral.amazon.com/help/hub/reference/external/G201505310?local=en-US) (public search index; full account help may require sign-in), [Amazon program update](https://sell.amazon.com/blog/announcements/fba-sell-as-used-updates), [Amazon gross-recovery disclosure](https://sell.amazon.com/blog/announcements/fba-sell-as-used).
