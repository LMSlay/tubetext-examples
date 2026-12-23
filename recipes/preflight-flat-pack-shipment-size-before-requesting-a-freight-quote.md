# Preflight flat-pack shipment size before requesting a freight quote

A furniture listing can show a good price, but that price does not establish whether the boxed item can travel via the intended international route. Check shipment eligibility before comparing freight quotes.

## Build a carton manifest

From the supplier's authorized quote or a warehouse measurement, collect:

- Exact selected product and variant, quantity and packaging revision.
- Number of cartons; each carton's outside dimensions, including protective packing, and its packed gross weight.
- Route, destination, effective date of the carrier's limits and service restrictions.
- Whether oversize fees apply or the dimensions make the service ineligible instead.

Do not substitute the assembled dresser dimensions for the packaging dimensions. Do not assume that flat-pack packaging is always available. If the warehouse repacks an order, recalculate each carton using the new measurements.

The [Taobao/Tmall product output schema](https://apify.com/tubetext/taobao-tmall-scraper/output-schema) describes listing and optional product/seller details. It does not establish per-carton measurements or international carrier acceptance. Only use supplier data you are allowed to obtain and process; do not treat a price-discovery export as a shipping manifest.

## Check dimensions before calculating rates

For a rectangular box, order the axes longest to shortest as L, W and H. A carrier may limit both length and combined length plus girth: `L + 2W + 2H`. This is different from volume (`L × W × H`), and also different from dimensional weight. The [UPS measurement guide](https://www.ups.com/us/en/support/shipping-support/shipping-dimensions-weight) explains these concepts and service-specific limits. Use the actual route's units, rounding, restrictions, and divisor rather than copying UPS rate factors to a different company.

### Fictional example

Assume an imaginary parcel service accepts a maximum 180 cm longest side, 330 cm combined length and girth, and 60 kg gross weight per carton. **These values are examples, not real Cainiao, UPS, or any other carrier limits.**

| Alternative | Carton | Outside dimensions (cm) | Gross weight | L + 2W + 2H | Result under fictional limits |
| --- | --- | --- | ---: | ---: | --- |
| A | One assembled carton | 160 × 80 × 50 | 55 kg | 420 cm | Exceeds size limit |
| B | Flat-pack carton 1 | 160 × 40 × 30 | 30 kg | 300 cm | Meets illustrative numeric limits |
| B | Flat-pack carton 2 | 160 × 40 × 20 | 25 kg | 280 cm | Meets illustrative numeric limits |
| C | Unconfirmed carton | 160 × unknown × 25 | 40 kg | Unknown | Obtain missing measurement |
| D | One carton | 140 × 35 × 25 | 65 kg | 260 cm | Exceeds weight limit |

An alternative fails the size preflight when any required carton violates a known hard limit. Even alternative B still needs route acceptance for the contents, packaging, destination and date. A dimensional-weight estimate of a rejected or incomplete option is not a valid shipping quote.

For accepted alternatives, request a full quote that includes applicable minimum billable weight, rounding, carton-level surcharges, any shipment-level charges, delivery and import costs. Use the same quantity and currency across quotes. Keep possible repacking or assembly costs separate.

This is a static example; no supplier, carrier account, live quote, product purchase, or Actor run was used.
