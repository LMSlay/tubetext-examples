# Compare Google Shopping prices when the volume bases differ

When offers display prices per different volumes, compare them only after defining one common base. A lower bottle price, or a lower displayed number per unit, isn't necessarily a lower price for the same amount.

[Google Merchant Center's unit-pricing base documentation](https://support.google.com/merchants/answer/6324490?hl=en) explains the denominator and notes that the page can show a different base than the merchant submitted. Capture the actual denominator of each displayed unit price; don't assume it matches the feed or the denominator from another retailer.

## Fictional worksheet: same product, two bottle sizes

| Offer | Bottle price | Bottle size | Normalized price |
| --- | ---: | ---: | ---: |
| A | $9.00 | 750 mL | $1.20 per 100 mL |
| B | $7.00 | 0.5 L (500 mL) | $1.40 per 100 mL |

Normalize with `product price / volume in mL × 100`. Offer B costs less at checkout before shipping or tax; offer A costs less per 100 mL. Keep both numbers and distinguish the two questions in your comparison.

Recompute with unrounded price and size when possible. If your only evidence is a rounded unit price, keep its original precision. If the listing doesn't say how much liquid the buyer gets, leave the normalized price unknown, not zero. Don't convert grams to milliliters without a defensible conversion for that specific product. Compare the same formulation, market and currency; keep destination-specific delivery costs separate unless the task asks for delivered unit cost.

See [pack price versus per-item price](google-merchant-multipack-vs-unit-price.md) for count-based multipacks, and [checking a price change against a sale window](google-merchant-sale-window-timezone.md) before comparing snapshots taken at different times. Synthetic prices only; no live feed, checkout, or Actor run.
