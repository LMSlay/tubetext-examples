# Separate TikTok Shop item-level refund decisions from order-level refund amounts

An order with three units of the same listing is not necessarily refunded as one unit, or at today's public listing price. Track the original sale, each returned unit, and the final settlement independently.

## What changed in the US seller guidance

TikTok Shop's [Item-Level Refund Decisions Guide](https://seller-us.tiktok.com/university/essay?knowledge_id=5197814797403905), updated December 28, 2026, describes unit-specific accept/reject decisions at the post-return inspection step for US L2L and POP sellers. The feature is available on the web and via a supported returns API, not in the Seller Center app. A mixed result creates separate approved/rejected cases; a buyer may dispute a rejection. The review deadline remains applicable. A partial refund of one item is a different operation from refunding an entire eligible unit and rejecting a different unit.

For comparisons, keep the parent return and individual line identifiers. List-price snapshots cannot identify which physical units arrived, were eligible, or received a refund. Discounts and promotions can change the paid amount attributable to a returned item. The seller's displayed estimate and final result may also diverge because of other charges.

## Fictional reconciliation (USD)

The seller has an authorized order record for three identical units and each unit has a separately recorded $24.00 paid item amount after discounts. Today's public product price is $30.00. At second review, two units receive approval and one receives a documented rejection under the applicable rules.

| Unit record | Originally paid item amount | Inspection decision | Estimated item refund |
|---|---:|---|---:|
| U1 | 24.00 | Approved | 24.00 |
| U2 | 24.00 | Approved | 24.00 |
| U3 | 24.00 | Rejected | 0.00 |

- Original item amount: $72.00.
- Approved item refund estimate: $48.00, not $60.00 (two units at today's price) or $72.00 (all three).
- An approved unit share of 2/3 is a quantity statistic, not the realized seller's loss.
- If the final authorized refund record hypothetically adds $4.00 of other refundable charges, the buyer refund becomes $52.00. The seller's actual net debit is still unknown until fee adjustments, reimbursements, and the settlement entries are reconciled.
- If a later appeal changes the decision on U3, reconcile the new event against the original unit rather than adding a second copy of the original refund. A newly approved $24.00 item amount in this fixture takes the cumulative item-refund estimate to $72.00.

The $4 adjustment and appeal outcome are invented to demonstrate the ledger structure, not a prediction of program fees or a rule that shipping or taxes always get refunded.

## Practical checks

1. Match the parent return to the original paid order and unit-level identifiers, not just a current product SKU.
2. Record actual returned quantities, supporting inspection evidence and review status. Follow the official deadlines and requirements; do not assume a defect automatically justifies rejecting a return.
3. Compare the approved quantities and original paid item amounts with the refund estimate. Keep any pending case or dispute separate from a finalized record.
4. Reconcile actual buyer refund and seller settlement entries, including applicable fees and reimbursements, without double-counting updates. Record unknown adjustments explicitly.

The [TubeText TikTok Shop Product Scraper output schema](https://apify.com/tubetext/tiktok-shop-product-scraper/output-schema) documents public product and variant identifiers, prices, sold counters and SKU stock. It does not document private return-line decisions, inspection evidence, original paid order amounts or seller settlement records. Public product snapshots can help compare the catalog context, not calculate a merchant's refund liability. No Actor, seller account or return API was run for this static example.
