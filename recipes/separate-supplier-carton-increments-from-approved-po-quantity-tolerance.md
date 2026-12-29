# Separate supplier carton increments from approved purchase-order quantities

A supplier's listing can indicate a minimum order and price range. Neither establishes the quantity that the buyer has actually authorized for dispatch. Even a perfectly packable quantity can be an unauthorized shortfall or excess.

[Alibaba's wholesale PO quantity guidance](https://seller.alibaba.com/us/blogs/export-wholesale-po-quantity-tolerance-before-acceptance?tagId=c76a28c4253e437ca19615f850f9bc7d) discusses explicit agreement on allowable quantities, pricing and approval. Use this distinction when comparing sourcing candidates; do not assume a default permitted variance.

## Keep three quantities separate

- Listing minimum and order increment: the supplier's stated commercial constraint, including the unit of measure.
- Accepted purchase quantity/alternatives: the quantities the buyer and supplier actually agreed to, including any final confirmation condition.
- Packed and shipped quantity: the actual count, recorded against the correct order version.

For a quote, also capture tier basis, currency, sale units per sealed carton, freight and payment terms, and whether an allowed short delivery completes the order or leaves an outstanding balance. If approval or a price is missing, mark it unknown.

## Fictional example: finished units packed 24 per carton

Buyer initially requests 288 units. Assume MOQ 240, cartons must remain sealed, and the supplier offers $4.00 per unit below 300 and $3.70 per unit at 300 or above. The buyer will consider one extra carton, but permits no shortage. The extra requires written confirmation before dispatch. Assume prices shown apply to these exact alternatives if agreed; freight, tax and other charges are not included.

| Cartons | Finished units | Goods subtotal | Decision |
|---:|---:|---:|---|
| 11 | 264 | $1,056.00 | Above MOQ, but not approved; shortage of 24 |
| 12 | 288 | $1,152.00 | Firm requested quantity |
| 13 | 312 | $1,154.40 | Within proposed alternative, hold until approved |
| 14 | 336 | $1,243.20 | Outside proposed alternatives |

The extra carton increases the modeled goods subtotal by just $2.40 because of the tier change. That is not the full incremental landed cost. An extra carton still requires the buyer's consent under this fictional arrangement. A 264-unit packing count is not permission to invoice 288 or to silently close the order. If the buyer agrees to a partial delivery instead, track the agreed outstanding 24 separately. Confirm the actual quantity and approved pricing before aligning the invoice and packing list.

The [US International Trade Administration's export document guidance](https://www.trade.gov/common-export-documents) distinguishes the commercial invoice and packing list; reconcile these with actual goods and applicable transaction requirements. This example is not legal, customs or contract advice.

## Use a sourcing shortlist appropriately

[TubeText Alibaba & Yiwu Supplier Finder by Image](https://apify.com/tubetext/alibaba-yiwu-image-search/output-schema) documents candidate product identity, supplier information, MOQ and price-range data. These discovery fields cannot establish carton configuration, the controlling PO version, buyer approval, exact quantity-tier prices, stock or shipment evidence. Obtain permitted quote and order records separately, and only compare confirmed alternatives covering the same specifications and applicable trade terms.

Static educational example only. No supplier contacted, goods ordered, Actor run or actual quote verified. Related: [mixed-SKU minimums](check-mixed-sku-minimums-before-ranking-supplier-quotes.md), [supplier quote revisions](reconcile-supplier-quote-revisions-and-shipment-validity.md), and [current Actor pricing](https://apify.com/tubetext/alibaba-yiwu-image-search/pricing).
