# Check 2027 AWD reserved volume before estimating inventory cost

A low unit price from a supplier does not establish a low inventory carrying cost. In Amazon Warehousing and Distribution (AWD), a reserved capacity commitment is different from ordinary allocated space, and both are distinct from an FBA Capacity Manager reservation.

## Identify the inventory pool, facility and billing date

Amazon's US [AWD capacity management guidance](https://sellercentral.amazon.com/help/hub/reference/external/GUMBM5RYMJLCW4LE?mons_sel_locale=en_US) describes separate base allocations for standard and palletizable facilities. Maximum capacity enforcement begins January 7, 2027; open shipments as well as inventory on hand use capacity. A reservation adds a fixed capacity increment at the specified distribution center; it does not reserve the same headroom at every location.

Through January 2027, Amazon says reservation billing is based on the space used. From **February 1, 2027**, the commitment itself becomes billable, even for reservations created in 2026 that extend into the new billing period. The US [storage reservation fee guidance](https://sellercentral.amazon.com/help/hub/reference/external/GHGQ5Z53Y5HKQKX9?locale=de-DE%3Fref_%3Dsdde_soa_gs_faq_pcp) specifies a facility-level premium of 5% over the applicable base AWD storage rate, with a minimum commitment of 1,000 cubic feet and four weeks. Actual rates vary by region. Requests require at least three weeks' lead time and may span 4–26 weeks; cancellation has a three-week lock-in rule. Verify dates and contract-specific amounts; do not assume cancelling today instantly ends payment.

Ordinary unused base capacity is not a reservation charge. Do not confuse the volume used to check shipment headroom (including open shipments) with chargeable inventory on hand or the committed reserved volume.

## Invented February monthly example

Assume one active facility reservation remains in force for the whole billing month, with no other charges in this calculation. The $0.45 base monthly rate below is a fictional input, not a current region fee quote.

| Item | Value |
|---|---:|
| Reserved volume | 1,000 ft³ |
| Average volume actually used in reserved space | 600 ft³ |
| Illustrative base rate | $0.45/ft³-month |
| Reservation premium | 5% |
| Illustrative reservation rate | $0.4725/ft³-month |

The modeled fee is 1,000 × $0.4725 = $472.50, not 600 × $0.4725 = $283.50. The unused share is 40%, leaving $189 in modeled committed cost on that space. Dividing the entire reservation cost by occupied volume gives an effective $0.7875 per utilized cubic foot in this example.

For contrast, if ordinary base capacity were actually available for the same 600 cubic feet at the hypothetical base rate, its occupied-volume storage would cost $270. The difference from the committed reservation scenario would be $202.50 ($189 unused reservation and $13.50 premium on occupied volume). This comparison is not evidence that you have enough available base capacity or that Amazon would grant a different facility. If the reservation were empty, its modeled fee would still be $472.50 while ordinary unused base capacity would have no corresponding occupied-volume fee.

## Reconcile with the sourcing and fulfillment plan

- Use the seller's current AWD facility/pool allocation, reservation approval, effective date, cancellation window, packaging volume and actual occupancy. Include open shipments in capacity planning, even when they are not yet on-hand storage.
- Keep the old and new billing periods separate for a reservation spanning January/February. Check actual posted lines rather than assuming the new fee applies retroactively or estimating proration for partial months without authoritative data.
- Compare aggregate reservation/storage costs for the intended shipment plan. Do not add a second modeled storage charge on already covered reserved volume without reconciling how actual billing allocates it. Keep transport, processing, FBA fulfillment/storage, returns and disposition costs separate. Do not import the FBA reservation performance-credit calculation into AWD.
- A lower supplier unit quote can be offset by idle storage or extra inventory risk. Calculate contribution from verified units sold and all costs; a purchase signal on a product page does not establish your own sell-through.

[TubeText Amazon Product API](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) documents public ASIN, price, currency and optional product details. Use these fields to make a dated shortlist, not to infer your private AWD capacity, exact packed dimensions, reservations, rates, sales or fee invoices. Obtain these from authorized seller records and the supplier's verified packaging specification.

This is a static scenario with invented amounts; no Actor run, storage reservation, shipment or account change was performed. Sources checked 2026-12-31: [US AWD capacity management](https://sellercentral.amazon.com/help/hub/reference/external/GUMBM5RYMJLCW4LE?mons_sel_locale=en_US) and [US AWD reservation fee guidance](https://sellercentral.amazon.com/help/hub/reference/external/GHGQ5Z53Y5HKQKX9?locale=de-DE%3Fref_%3Dsdde_soa_gs_faq_pcp) (indexed help pages may require Seller Central sign-in).
