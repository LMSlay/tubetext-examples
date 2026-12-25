# Reconcile apparel size labels to selected marketplace variants

A marketplace filter such as Medium, UK 8 or US 10 helps discover products. It does not establish the manufacturer's original tag, the measurements of the selected unit, or whether two sizes in different shops are physically equivalent. For cross-border sourcing, make those different types of evidence explicit before comparing offers.

## Evidence from marketplace operations

[eBay's listing-size guidance](https://pages.ebay.com/listing-sizes/) separates standardized discovery sizes from brand or manufacturer tags. Accepted filter sizes depend on marketplace, category and sometimes size type. Extra tag and measurement details can be provided separately. For API listing work, eBay's taxonomy rules specify acceptable size and size-type combinations; a seemingly free-text field is not permission to invent a size.

[Zalando's size-chart submission guidance](https://partner.zalando.com/university/article/how-to-fill-in-the-size-chart-template-cr) requires evidence of regional size mappings for a brand's own size scheme when submitting a chart; label photos are preferred and packaging labels are an alternative. It separates charts by category and gender. This is evidence that size mapping matters to catalogue onboarding, not a universally valid conversion chart.

A [December 2026 Taobao discussion](https://www.reddit.com/r/taobao/comments/1y6x20c/is_there_a_way_to_exchange_a_product_for_a/) includes a self-reported workflow of requesting specific warehouse measurements for clothing before onward shipment. [Superbuy's published fee example](https://www.superbuy.com/en/page/guide/feecomposition/?hl=uk-UA) illustrates an optional CNY 3 detailed-photo service on a CNY 100 item with CNY 10 domestic shipping, for CNY 113 before international shipping. That is a service quotation example, not an invoice for the discussion participant or an assurance that a return is possible.

## Capture the product candidate, not an invented fit guarantee

Use authorized source material and the existing product discovery workflows:

- [TubeText Amazon Product Search](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) exposes ASIN, title, marketplace, brand and optional detail specifications. Its optional top-review sample can contain a variant description and fit comments. It is not an exhaustive child-ASIN size chart or a physical measurement.
- [TubeText AliExpress Search](https://apify.com/tubetext/aliexpress-search-scraper/output-schema) identifies listing candidates and displayed prices. A lowest-variant listing price is not the price of a specified size; the public schema does not establish the selected SKU or its actual garment measurements. Use this only where the source terms or your permission allow the data use.
- If you have permission to examine the chosen item's retailer chart, supplier specification, actual tag or warehouse measurement, attach that evidence separately. Do not substitute a public review, generic size conversion site or model's guessed size for proof of the selected variant.

Review each Actor's current input/output and pricing before any run. This article is a static example, not a tested Actor integration or a personal fit recommendation.

## Evidence record per variant

Maintain distinct columns, not a single normalized size:

| Field | Purpose |
|---|---|
| marketplace, product ID, selected variant or merchant SKU | Identify precisely what is being compared, including color and cut if relevant |
| marketplace filter size, size type and site | Discovery metadata |
| brand and original tagged size | Manufacturer's own label, including region and category |
| regional mapping and source | A documented brand conversion associated with this item, not a generic assumption |
| measurement target | Body chest/waist, flat garment width, garment circumference, foot length or insole length |
| measurement method, numeric value, unit, tolerance | Compare the same physical quantity under the same method |
| source kind, observed date, item/batch reference | Keep seller chart, tag, warehouse-sample photograph and review evidence separate |
| verification state | Matched identity, mapping unresolved, measurement unresolved or discrepancy |

For footwear, retain the full size-system label and width designation rather than the numeric part alone. The [Brannock fitting guidance](https://brannock.com/pages/instructions-fitting-tips) is a useful reminder that width labels are not necessarily equivalent across manufacturers. Do not treat foot length and insole length as the same measurement.

## Synthetic preflight: six variants

These are invented records, not products or live measurements. Assume the buyer's order specifies the variant and a garment flat chest width of 46 cm, with a *fixture-only* tolerance of ±1 cm.

| ID | Filter | Tag / chart / observed item | Decision |
|---|---|---|---|
| A | M | Brand X variant A; tag EU 38; authorized brand mapping EU 38 → M; flat chest 18 in on matching sample | Mapping documented; 45.72 cm within fixture tolerance |
| B | M | Brand Y tag M; chart lists body chest 92 cm, actual garment width missing | Measurement unresolved; body target and garment width differ |
| C | M | Variant C chart claims 46 cm flat; tag on sample belongs to variant D | Identity mismatch; do not accept sample for C |
| D | M | Variant D chart and selected sample identity match; flat width 42 cm | Measurement discrepancy, 4 cm below requested 46 cm |
| E | US 8 | Shoe variant E tag EU 39; no brand mapping or width evidence | Mapping unresolved; not comparable to a US 8 wide shoe |
| F | US 8 wide | Foot-length chart 25 cm; warehouse insole measurement 25 cm | Different measurement targets; not equivalent evidence |

In A, 18 × 2.54 = 45.72 cm; the original measurement and unit remain recorded. A flat-to-circumference conversion is appropriate only if the garment measurement definition and method explicitly support it. Even A does not prove personal fit, stretch, comfort, or that every production unit matches the sample.

## Resolve discrepancies before committing to the selected SKU

If a mapping or measurement is absent, return an exception rather than silently choosing the closest variant. Request supplier- or warehouse-provided evidence through authorized channels. Tie a confirmed record to the particular selected variant, not every item sharing a parent listing or label.

The output is a traceable comparison and a shortlist requiring verification, not automatic size selection. Public comments are useful as warnings, but do not establish physical fit, size-specific purchase prices, actual returns, or the return policy for a particular transaction.
