# Compare sourcing prices at the minimum order quantity

A ¥8 listing can require ¥96 to place an order. A ¥10 listing sold individually may be the cheaper trial purchase. Keep unit cost and minimum order spend in separate columns.

This is a static worksheet for reviewing sourcing exports, not a live marketplace checkout or an Actor output schema. Numbers below are invented.

| Offer for the same item and variant | Verified price basis | Smallest order | Physical units in that order | Item subtotal | Cost per unit |
| --- | --- | ---: | ---: | ---: | ---: |
| A | ¥8 per unit | 12 units | 12 | ¥96 | ¥8 |
| B | ¥10 per unit | 1 unit | 1 | ¥10 | ¥10 |
| C | ¥54 per case of 6 | 2 cases | 12 | ¥108 | ¥9 |
| D | ¥4.50 displayed; variant and sales unit unknown | Unknown | Unknown | Do not rank | Do not rank |

1. **Confirm the exact SKU.** Record variant, currency, seller/source link and capture time. A listing-wide starting price may refer to another SKU.
2. **Verify the thing being priced.** Record the smallest allowed purchase in the seller's sales units, whether pieces, cases or packs, and how many physical units each contains. If the supplier has price breaks, use the price actually available at the intended quantity.
3. **Compute the item subtotal first.** Multiply price per sales unit by sales units ordered. For C, that is 54 × 2 = 108, not 54 × 12. Divide the subtotal by physical units only for a unit-cost comparison.
4. **Compare offers at the quantity you need.** B has the lowest entry subtotal, but at 12 units (if its price stays ¥10), its subtotal rises to ¥120. A then wins on item subtotal. Check shipping, taxes and any actually eligible discount separately before calling anything the lowest landed cost.

Leave unknowns blank rather than treating them as one unit or zero shipping. A low displayed price alone does not establish an orderable offer.

Source for the field distinction: [Google Merchant Center price specification](https://support.google.com/merchants/answer/6324371) documents its own minimum-quantity price requirement. The worksheet above is for internal sourcing comparison, not instructions to submit a product feed.
