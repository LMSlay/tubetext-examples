# Reconcile Amazon refund administration fees by refund line before ranking sourcing margin

A returned order does not necessarily reverse all of the original selling fees. Conversely, a refund administration fee is not a new charge equal to the full original referral fee. Distinguish money retained by Amazon from logistics, inventory recovery and any additional return-processing charge.

## Confirm the fee basis and category

The indexed US Seller Central [refund credits and administration fees](https://sellercentral.amazon.com/help/hub/reference/external/G21531?locale=en) and [refund administration fee reference](https://sellercentral.amazon.com/help/hub/reference/external/G200387220?locale=en-US) describe the ordinary full-refund non-media case as a referral-fee credit reduced by the smaller of $5 or 20% of the applicable fee. The cap is applied to a refund line, not automatically to the entire order. Multiple quantities of one line can differ from separate item lines. Media categories and partial refunds may follow different rules.

The public indexed excerpts are sufficient to illustrate the arithmetic below, but the full US help pages require a Seller Central session to verify all details. Before using a rule in bookkeeping, confirm the current marketplace, product category, refund transaction and applicable seller terms in your authorized account. Avoid extrapolating to multiple separate refund events, special fees, or tax credits.

## Hypothetical, full-refund examples in USD

For a non-media line where the original referral fee is known and fully eligible for credit:

```
retained administration fee = min(5, 0.20 × applicable referral fee)
referral-fee credit = applicable referral fee − retained administration fee
```

| Refunded order line(s) | Applicable original fee(s) | Modeled retained fee | Modeled credit |
| --- | ---: | ---: | ---: |
| One low-priced line | $1.50 | $0.30 | $1.20 |
| One high-priced line | $30 | $5.00 | $25.00 |
| Two separate lines, $30 fee each | $60 total | $10.00 | $50.00 |
| Two quantities of one line, $60 fee total, one refund | $60 | $5.00 | $55.00 |

Do not infer these fees from displayed price alone; the applicable referral amount may reflect the actual transaction and category. Do not count the original $30 fee and the $5 retained amount as two continuing costs on a fully refunded sale after a $25 fee credit has posted.

## Compare contribution by order outcome, not just sale price

Hypothetical screening: Candidate A has $2 net contribution on a kept sale with a final retained fee of $5 on one full refund; B has kept-sale contribution of $1.80 and retained fee of $0.30. Assume both have 10% full refunds, and each fully refunded order incurs $10 in **other** net losses after any actual salvage or inventory recovery (excluding the retained fee). These numbers are invented, not seller outcomes.

| Candidate | Kept-sale contribution | Fully refunded outcome | Expected contribution per original order |
| --- | ---: | ---: | ---: |
| A | $2.00 | -$15.00 | $0.30 |
| B | $1.80 | -$10.30 | $0.59 |

A leads on kept sales alone, but B leads under these specific return assumptions. A different actual return rate, disposition or cost structure could reverse the ranking again. If a returned item's condition and inventory recovery are unknown, keep the loss as an estimate or a range rather than treating the product as fully recovered.

## Reconcile from actual records

- Preserve original transaction, refunded item line, refund amount, referral fee and the fee credit actually posted; distinguish separate refund events. Avoid storing buyer identifiers in public research tables.
- Record refund value, net retained fee, fulfillment/return charges and any separately confirmed inventory reimbursement or recovery. A separate FBA returns-processing fee has its own rules and may not apply; verify individually. Do not double count a fee already netted in settlement.
- For a price search or sourcing shortlist, separate public price observations from private seller fees, defect rates, returned inventory status, and actual paid recoveries. Unknown fees and costs are not zero.

[TubeText Amazon Product Search](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) documents public ASIN, price, seller/detail options, reviews and public demand signals for screening. It cannot read private settlement records, establish the seller's applicable fee category, determine actual refund rates or confirm reimbursement. Use authorized seller statements to complete the unit-economics model.

All figures above are synthetic, with no seller account, actual orders or live Actor run.
