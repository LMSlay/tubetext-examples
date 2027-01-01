# Compare Google Ads “One” and “Every” conversions with deduplicated orders

A lower reported cost per conversion is not always a lower cost per purchase or customer. A purchase can be reported more than once by a tag, and a buyer can legitimately place several orders. The counting setting and a transaction identifier address different problems.

This is an educational, synthetic example, not live campaign data. No Ads account, customer record, tag or campaign was accessed or modified.

## Know the unit of measurement

- **One:** one counted conversion for a given action after an eligible interaction. This is not a unique-person count across interactions.
- **Every:** counts each eligible conversion for that action. A purchase confirmation reloaded twice should not become additional orders.
- **Transaction ID:** a distinct, non-personal identifier for each actual order. Google documents deduplication within the same conversion action when the same transaction ID is received. Reusing one constant ID across real orders can suppress valid conversions. Do not put personal information in the ID.
- **Unique paying customer:** a separate, permissioned business metric, deduplicated across orders and interactions. Neither Google counting mode alone establishes it.

Sources: [Google Ads counting options](https://support.google.com/google-ads/answer/3438531?hl=en), [transaction ID guidance](https://support.google.com/google-ads/answer/6386790?hl=en). Counting-setting edits apply to future reporting, not historical figures. Google also notes that the repeat-rate diagnostic can be elevated for YouTube, Demand Gen or wbraid traffic; do not use it as a universal multiplier to reconstruct historical purchases.

## Synthetic event ledger

Assume single-credit click attribution, one purchase conversion action, all events eligible, a mature matching cohort, no other conversion events, and $100 advertising spend per creative. IDs here are fictional; a repeated ID in the last column is a repeated tag event for the same purchase, not another sale.

| Creative | Click | Fictional customer | Purchase ID events |
| --- | --- | --- | --- |
| A | c1 | p1 | a1, a1, a1 |
| A | c2 | p1 | a2, a2 |
| A | c3 | p2 | a3 |
| B | c4 | p3 | b1, b2, b3 |
| B | c5 | p4 | b4, b5 |

| Metric | A | B |
| --- | ---: | ---: |
| Raw purchase-event observations | 6 | 5 |
| Deduplicated actual orders | 3 | 5 |
| Clicks with at least one eligible purchase | 3 | 2 |
| Illustrative One count after deduplication | 3 | 2 |
| Illustrative Every count after deduplication | 3 | 5 |
| Unique paying customers in this complete ledger | 2 | 2 |
| Cost per raw observed event (not purchase CPA) | $16.67 | $20.00 |
| Cost per One count | $33.33 | $50.00 |
| Cost per deduplicated order | $33.33 | $20.00 |
| Cost per paying customer | $50.00 | $50.00 |

A appears cheaper if you use the raw event count or One count. B is cheaper per distinct order, and both tie per customer. The difference between A's six raw observations and three orders is duplication; the difference between B's two purchasing clicks and five orders is legitimate repeat buying. Neither can be interpreted as net profit. Actual revenue, refunds, fulfillment, payment fees and other costs are absent.

For leads, define qualification and closing stages in your own business system. A booked consultation might be the chosen converted-lead action even if payment has not happened. [Google's qualified/converted lead documentation](https://support.google.com/google-ads/answer/11459091?hl=en) describes that business-defined step. Do not add form submissions, qualified leads and closed leads together and call that sum unique customers.

## Make the creative comparison reproducible

1. Save each authorized creative version and the hook, offer and call to action. [TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer/output-schema) documents structured AI analysis for supplied material; those outputs describe creative, not private conversion or purchase evidence.
2. Keep the conversion action, count setting, attribution rules, report date basis, currency and cohort maturation window aligned. Do not compare an old One period with a new Every period as if their denominators were identical.
3. Reconcile duplicate order events against permitted order records using a stable transaction identifier. A missing ID is an unresolved measurement issue, not proof of a new order or a duplicate. Do not expose IDs or customer records in a public report.
4. Report order CPA and customer acquisition cost separately. If a complete cohort has zero orders, order CPA is undefined; if reconciliation is unavailable, it is unknown. Use actual collected revenue and the relevant costs before claiming profit.
5. Treat creative-level differences as hypotheses; a small, fictional sample cannot prove causality or statistical significance.

No live Actor, conversion integration or Google Ads configuration was tested. The example is solely a guide to comparing consistent measurement units.
