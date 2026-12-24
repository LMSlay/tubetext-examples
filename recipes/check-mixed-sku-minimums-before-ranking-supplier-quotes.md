# Check mixed-SKU minimums before ranking supplier quotes

When sourcing a product with several colors or sizes, the lowest listing price and a single MOQ (minimum order quantity) are useful for finding candidates, not sufficient for determining whether the planned order can be manufactured.

A [November 2026 Amazon FBA discussion](https://www.reddit.com/r/AmazonFBA/comments/1xtcypb/has_anyone_negotiated_moqs_down_with_chinese/) describes a factory minimum of 5,000 units versus the buyer's intended test of 500–1,000. A different participant described an initial concession followed by a higher reorder minimum. These are self-reports, not invoices or general supplier rules. Alibaba.com's [December 16 seller guidance](https://seller.alibaba.com/in/blogs/mixed-sku-order-moq-quotation) explains why multiple variants may not qualify for a shared minimum; an agreement on the exact assortment matters.

## Candidate data vs confirmed quote

[TubeText Alibaba & Yiwu Supplier Finder by Image](https://apify.com/tubetext/alibaba-yiwu-image-search) can shortlist visually similar supplier listings using a product photo you have permission to use. Its [output schema](https://apify.com/tubetext/alibaba-yiwu-image-search/output-schema) includes candidate identifiers, supplier information, MOQ text/unit, pricing ranges and similarity. Do not infer that a similar product has the required specifications or that the low end of its price range applies at your quantity. The published output does not establish an authorized quote for a mixed assortment or reorder.

Bring your own authorized supplier quotes into a separate table:

- Quote ID, issue date, expiry, currency, Incoterm and destination where applicable.
- Supplier's explicit approved assortment: the requested SKU IDs/specifications and counts; order-level minimum, minimum for each line, and whether the supplier accepts pooled quantities.
- Quantity basis for each price tier (total order or individual SKU); unit rates for each approved line.
- Separate purchased input amounts: customized packaging, decoration and materials; setup fee and unused-input ownership/charge.
- First-order versus reorder terms, quote version and what changes need reapproval.

A missing minimum is **unknown**, not zero. A listing saying "MOQ 100" is not a commitment to fulfill any combination of 100 units. Keep the listing ID and the actual quote ID distinct.

## Fictional comparison: two pouch colors, 180 units

Buyer wants 110 blue and 70 green pouches. Figures below are invented, in USD and exclude freight, taxes, payment fees and any other unquoted costs. Only compare offers covering the same specifications, delivery terms and quote dates.

| Supplier quote | Conditions | Result |
|---|---|---|
| A | 150 overall; 60 each; exact assortment approved; blue $2.10, green $2.40; $18 setup | 110 × 2.10 + 70 × 2.40 + 18 = $417; $2.3167/finished unit before other costs |
| B | 150 overall; 100 per color; listed $1.80 | Cannot satisfy the requested 70 green units. Do not rank at $324. |
| C | 150 overall; 50 each; exact assortment approved; blue $2.00, green $2.20; 100 custom green sleeves at $0.50, separately charged; $12 setup | $436 total including all 100 sleeves; 30 sleeves surplus, not 30 additional pouches; $2.4222/finished unit before other costs |
| D | 150 overall; unknown color minimum; $1.60 low listing price | Pending verification, not feasible by assumption. |
| E | 150 overall; 60 each; supplier approved initial 110/70 at stated price, but next order terms absent | First-order quote only; no reorder estimate without confirmation. |

For C, no sleeve cost is already included in the stated unit price. If a real quote includes packaging in its unit price, do not charge it twice. Do not credit unused sleeves as savings unless their future ownership and use are agreed.

If only a single listing is available, retain contact/quote status as unverified instead of guessing. For an order change, recheck the exact approved mix, tiers and fees. When comparing suppliers, exclude unavailable or unconfirmed quotes from the price ranking; they can remain candidates with the reason shown.

## Acceptance checks

- Total and every applicable per-SKU floor are satisfied.
- The precise quoted quantities have the supplier's approval.
- Quantities are in comparable units, price tiers apply to the correct basis and currency is explicit.
- Separate input minimums and setup charges are accounted for once.
- A first-run concession is not silently carried into later purchase orders.
- Unknown landed-cost components are not zero-filled.

This is a static educational example. It does not negotiate or order goods, run an Actor, guarantee a supplier, or establish actual production capacity. Use lawful, authorized materials and confirm terms before purchasing. [Current Actor pricing](https://apify.com/tubetext/alibaba-yiwu-image-search/pricing).
