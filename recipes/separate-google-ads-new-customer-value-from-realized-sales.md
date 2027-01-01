# Separate Google Ads new-customer value from realized sales

A creative test can show higher reported conversion value while producing fewer dollars of present sales. That can be intentional when a campaign assigns extra value to acquiring new customers. Preserve the distinction before declaring a campaign profitable.

## Two independent questions

[Configure customer lifecycle goals](https://support.google.com/google-ads/answer/16090064?hl=en) explains that the value assigned to a customer segment is added to conversion value for reporting and bidding. For acquisition campaigns the adjustment is an estimate or bidding preference, not an additional payment from the buyer. [Measure lifecycle campaigns](https://support.google.com/google-ads/answer/15597581?hl=en-gb) describes the first-purchase value adjustment, the distinct new-customer count, and the new-versus-returning segment. With every-conversion counting, repeat purchases from newly acquired people inside the window can also appear in the new segment; don't confuse those conversion rows with unique acquisitions.

The actual transaction values, refunds, fulfillment costs, payment fees and actual later repeat purchase results should remain separately reconcilable in your own authorized ledger.

## Example: campaign comparison, not real ad data

Assume both campaigns use compatible purchase goals, currency USD, the same fully observed reporting window, one $100 configured adjustment per distinct first purchase, no other value adjustments or refunds, and all acquisition classifications in the example are known. Both have $500 total spend.

| Metric | A: discovery-oriented creative | B: product-demo creative |
|---|---:|---:|
| Recorded purchase value before adjustment | $800 | $1,000 |
| Distinct new customers | 10 | 4 |
| Purchases categorized new with Every counting | 15 | 6 |
| Assigned first-purchase adjustment | $1,000 | $400 |
| Reporting conversion value | $1,800 | $1,400 |
| Reported value / total spend | 3.60 | 2.80 |
| Unadjusted purchase value / total spend | 1.60 | 2.00 |
| Blended total spend / unique new customers | $50 | $125 |
| Wrong spend / new-classified purchase count | $33.33 | $83.33 |

A appears best by the adjusted bidding measure. B has more immediate purchase value per total dollar spent. Neither result proves which is more profitable: repeat value, costs, refunds and other differences are missing. The blended calculation in this table is not necessarily Google's CAC column, which uses the spend assigned to new customers. Never remove value adjustments by subtracting all repeat orders.

## Checklist for comparing creative cohorts

1. Capture campaign goal settings and effective dates before aggregating performance.
2. Use identical purchase-event definitions and comparable attribution models, currency and reporting windows.
3. Record the configured acquisition-value adjustment and whether multiple lifecycle segments apply.
4. Export the new customer value column separately from total conversion value.
5. Keep transaction value from your own ledger separate from modeled or enhanced conversion value.
6. Confirm which customers are known new vs returning in your own authorized CRM; do not upload customer records just to reconcile a spreadsheet.
7. Preserve unknown classifications and their counts rather than treating them as existing or new automatically.
8. Use distinct customers for acquisition counts rather than all purchase conversions.
9. Audit the conversion count setting, including first and repeated purchase behavior.
10. If using Google's CAC, retain the exact spend basis; label total-spend-per-acquired-customer as a blended ratio.
11. Match campaign or creative IDs from authorized account exports; public ad library IDs alone may not map to private reports.
12. Record observed repeat purchases separately and use matching maturation windows.
13. Subtract actual applicable costs, refunds and payment fees when calculating profit; a bidding bonus is not revenue.
14. Treat the creative comparison as descriptive; audience, campaign goal and allocation changes can confound it. Use a controlled test where appropriate.

## Where TubeText fits

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) can describe the hook, persuasion angle, offer, CTA and structure of authorized video ads. Keep these descriptions as a creative-tagging input, and join outcomes only from the advertiser's authorized account/transaction data. It does not provide actual competitor spend, conversion counts, CAC, lifetime value or profit. Check the current product schema and fees before running an Actor. No account, CRM, paid run or actual campaign was accessed for this static example.
