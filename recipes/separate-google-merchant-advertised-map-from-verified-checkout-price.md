# Separate Google Merchant advertised MAP from verified checkout price

A price-monitoring team may observe a product advertised at one price while a permitted checkout quote for the exact same offer is lower. Preserve the difference instead of treating every mismatch as a discount event or a broken data source.

Google's [Price attribute guidance](https://support.google.com/merchants/answer/6324371) and [checkout requirements](https://support.google.com/merchants/answer/9158778) describe a specific exception for products governed by minimum advertised pricing (MAP) agreements: if the seller charges less than the applicable advertised minimum, the price field, landing-page display and any price microdata use the MAP value. A clear indication that a lower checkout price is available can accompany it. This is a platform-specific case, not a general exemption from price consistency or a conclusion about the legal validity of a particular agreement. Do not infer a MAP agreement from a difference in prices alone.

The [automated minimum price attribute](https://support.google.com/merchants/answer/10071801) describes a separate input used for automated discounts and related pricing features. Seeing a floor does not establish any actual checkout price, and a floor configured for one product does not certify what a competing merchant charges.

## Synthetic example: one product, two sellers

The rows are imaginary and assume a single unit, the same exact model and condition, one destination, USD, no membership requirement, and a consistent tax-exclusive basis. A has a documented MAP agreement and an independently observed permitted checkout amount. B has an ordinary offer.

| Field | A | B |
|---|---:|---:|
| Advertised item price | $120 | $110 |
| Product-page price | $120 | $110 |
| Checkout item price | $100 | $110 |
| Shipping charge | $0 | $4 |
| Advertised-price-plus-shipping comparison | $120 | $114 |
| Confirmed checkout subtotal plus shipping | $100 | $114 |

Advertised-price ranking favors B by $6. Verified checkout comparison favors A by $14. A's item-only checkout reduction is $20, or 16.67% of the displayed item price. The displayed price history remains $120; do not overwrite it with $100 or manufacture a $20 public price-drop event.

If A displays a documented lower-price indication but the checkout quote has not been retrieved, the checkout item price and delivered total remain **unknown**. B's observed $114 may be compared with A's advertised $120 on an advertised basis, but the cheapest actual checkout cannot be claimed. A separate hypothetical floor of $90 is not a quote: using it would falsely report a $24 saving against B's $114 instead of the verified $14. Where taxes or fees apply, recompute on a consistent all-in basis before comparing actual payment.

## Suggested record columns

`observed_at, market, exact_variant, condition, seller, quantity, currency, displayed_item_price, displayed_shipping, advertised_price_status, map_evidence, verified_checkout_item_price, verified_checkout_shipping, tax_basis, quote_evidence, eligibility, quote_expiry`

Preserve nulls in fields that were not observable; timestamp observations independently. MAP evidence should be documented by a permitted source, not inferred from an add-to-cart prompt. Keep any merchant-authorized pricing settings in a separate table rather than collecting nonpublic agreements or accessing restricted quotes.

## Audit checklist

- [ ] Match the exact variant, condition, seller, quantity and destination.
- [ ] Preserve public advertised price as its own observed value.
- [ ] Preserve structured-price and landing-page evidence separately if available.
- [ ] Do not infer MAP applicability solely from a checkout mismatch.
- [ ] Distinguish an explicitly indicated lower checkout from an unknown value.
- [ ] Require authorized evidence for the actual checkout amount.
- [ ] Keep a configured pricing floor separate from a customer quote.
- [ ] Include permitted shipping, fees and the same tax basis.
- [ ] Record membership, account or coupon restrictions when present.
- [ ] Never assume a single member-only quote applies to other shoppers.
- [ ] Keep advertised price history and verified checkout history separate.
- [ ] Report a ranking change only when both comparisons have adequate evidence.
- [ ] Don't call a quote a completed purchase or a profit figure.

[TubeText idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper/output-schema) provides public offer snapshots, including displayed price and shipping where available in supported markets. It is not a Google Merchant Center account reader and cannot establish a merchant's private MAP agreement, automated discount setting, hidden checkout price or purchase. Use its public snapshots as discovery evidence and reconcile separately with permitted merchant evidence.

This is a static calculation and reporting example. No cart, live Actor, purchase, private merchant-data request, or pricing change was run.
