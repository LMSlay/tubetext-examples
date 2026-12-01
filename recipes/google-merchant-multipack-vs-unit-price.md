# Google Merchant Center: pack price versus price per item

Check what the buyer can actually order before copying any number into a product feed. A unit price can be right for comparison and wrong as the price of the listing.

**Fictional offer:** the retailer sells three identical factory packs together. Each factory pack contains 20 pens. The group costs $30, and delivery to the example destination costs $6.

| Value | Example | What it means |
| --- | ---: | --- |
| Product price | $30 | The buyer must buy the whole group. This is the product price to reconcile with the landing page and checkout. |
| Retailer multipack | 3 | The retailer grouped three sale units. Each unit happens to contain 20 pens. |
| Quantity for comparison | 60 pens | Count the contents of the group separately. |
| Item price before shipping | $0.50 per pen | $30 / 60. This is not a $0.50 listing price. |
| Delivered cost before tax | $36, or $0.60 per pen | Incorporates the hypothetical $6 shipping for this destination only. |

- [Google's price rules](https://support.google.com/merchants/answer/6324371) distinguish the product price from a per-piece quote and require it to agree with what the customer can buy. A buyer who needs 40 pens cannot order exactly 40 from this offer; they can buy one 60-pen group if the surplus is acceptable.
- [Google's multipack rule](https://support.google.com/merchants/answer/6324488) counts the identical manufacturer-defined sale units the retailer grouped. If the listing is one factory 20-pack, omit the retailer multipack attribute even though there are 20 pens inside.
- [Unit pricing measure](https://support.google.com/merchants/answer/6324455) describes the total quantity, and [base measure](https://support.google.com/merchants/answer/6324490) describes the denominator. Where appropriate, represent 60 items against a base of one, rather than entering the derived per-item price as the offer price.
- [Minimum order value](https://support.google.com/merchants/answer/16989009) is a separate basket-spend rule. A $50 basket minimum would not change this $30 group's own price. Check the applicable shipping settings and destination before treating a pack as purchasable on its own.

For supplier research, [TubeText's Alibaba and Yiwu image search](https://apify.com/tubetext/alibaba-yiwu-image-search) can help shortlist advertised listings and MOQ. Verify the quoted quantity, currency, market and checkout terms from the supplier before using them. Third-party data are not evidence of your own sellable inventory, feed eligibility, or delivered price. See [the supplier quote checklist](supplier-photo-compare-moq-unit-price.md) for the sourcing side.

TubeText Labs maintains the linked Actor. This is a synthetic worksheet example, not a submitted product feed, verified checkout, or live Actor run.
