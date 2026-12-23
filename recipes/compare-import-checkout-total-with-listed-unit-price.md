# Compare an import checkout total with the listed unit price

A sourcing shortlist can have a low displayed product price and still be more expensive after destination-specific shipping, duties, taxes and handling charges. Keep a preliminary listing observation separate from the amount confirmed for the actual basket.

## What the product search provides

[TubeText AliExpress Search](https://apify.com/tubetext/aliexpress-search-scraper) describes keyword-based product discovery. The [public output schema](https://apify.com/tubetext/aliexpress-search-scraper/output-schema) includes the displayed price/currency, destination and origin information, and offer flags where available. It does not describe an authoritative customs classification or a final checkout/landed-cost field.

Preserve the exact destination, currency, listing, variant, quantity, timestamp and promotional eligibility. Do not infer applicable import charges from a country flag, a marketplace product category, a free-shipping badge or a price-only row.

## Why a customs item can differ from a listing unit

The EU Council's [small-parcel policy overview](https://www.consilium.europa.eu/en/policies/eu-action-influx-of-small-parcels/) describes the transitional €3 duty from July 1, 2026, and the €2 Union handling fee introduced November 1, 2026. Their applicability is subject to the relevant customs rules. The European Commission's [October 5, 2026 guidance, section 5.2](https://taxation-customs.ec.europa.eu/document/download/053e5b4e-f0be-4f20-9a23-3e3b659a6676_en?filename=Guidance_5_October_2026.pdf#page=14) explains the customs meaning of an item, which depends on actual consignment and classification information. Several commercial units can form one customs item under the rules. Marketplace categories do not establish that classification. The official guidance is explanatory; applicable legal instruments and customs determinations take precedence.

For a cost comparison, use the actual charges stated by the seller or authorized customs/carrier documentation. Do not add a uniform €5 to every search-result row or assume that selecting a bundle removes any lawful charge. Actual VAT, fees and tax-inclusive prices must be checked for the specific transaction.

## Fictional comparison: six identical usable units

These figures are invented, not live prices or a tariff calculation. Each checkout amount is for six units, with all mandatory charges accounted for in the hypothetical confirmed breakdown.

| Offer | Listed unit price | Product subtotal | Shipping | Additional import charges and taxes shown | Confirmed payable total | Cost per unit |
|---|---:|---:|---:|---:|---:|---:|
| A | €3.00 | €18.00 | €2.00 | €12.00 | €32.00 | €5.33 |
| B | €4.20 | €25.20 | €0.00 | €0.00 (confirmed included) | €25.20 | €4.20 |
| C | €2.60 | €15.60 | €3.00 | Unknown | Unknown | Unknown |

A's displayed product subtotal is lower than B's, but the confirmed total is €6.80 higher. C looks cheaper in search results; it cannot be ranked by landed cost without the missing charges. No row here proves customs classification or the amount that a real buyer would owe.

For each real option:

1. Verify the selected variant, quantity and any coupon conditions against the actual basket.
2. Capture what the product and shipping totals already include. Keep mandatory charges still due separate to avoid double-counting VAT or duties.
3. If a carrier charge or import liability is not yet confirmed, label the total incomplete. Ask the relevant seller or customs professional if necessary.
4. Compare the same units and the same destination. Keep receipts and confirmed charges apart from estimates; do not change declarations or shipment arrangements to circumvent required charges.

This is a static arithmetic and evidence example, not customs advice, a fee estimator or a purchase. No Actor, checkout, customs declaration or payment was executed.
