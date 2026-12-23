# Count complete packed units, not only components, in a supplier inspection

A sourcing team can receive the correct number of pieces and still receive inventory it cannot sell without repacking. Before accepting a quotation, specify what one finished retail unit contains and how each production lot will be checked. This is especially useful when air and ocean shipments leave at different times.

## 1. Start with supplier candidates, then confirm the specification

[TubeText Alibaba & Yiwu Supplier Finder by Image](https://apify.com/tubetext/alibaba-yiwu-image-search) helps shortlist similar listings for a product photo. The [documented output](https://apify.com/tubetext/alibaba-yiwu-image-search/output-schema) includes fields such as `source`, `productId`, `url`, `shopName`, `moq`, `moqUnit`, `price`, `currency` and `matchConfidence`. Retain the original listing URL and observation time. Image similarity, listing price and quantity do not establish the exact assembly, confirmed terms or actual contents of the cartons.

Make a separate buyer-owned specification for the quote:

| Field | Example (fictional) |
|---|---|
| Retail unit | One sealed mounting kit |
| Revision | R2 |
| Parts per retail unit | 1 bracket, 4 screws, 1 instruction leaflet, 1 retail box |
| Shipment plan | Lot AIR: 120 units; lot SEA: 380 units |
| Packing requirement | All components inside each retail box, correct revision |
| Acceptance | Agreed inspection/sample criteria and release authority, recorded separately for each lot |

Ask the supplier and any authorized inspection provider to agree the packaging/checklist, lot identifiers, inspection location and cost responsibilities. A signed purchase order and specification are stronger evidence of agreed terms than a product title or photograph. [Alibaba.com's December 2026 pre-shipment inspection guidance](https://seller.alibaba.com/in/blogs/india-export-quote-buyer-pre-shipment-inspection-terms) distinguishes inspection of defined goods at a particular stage or location from a guarantee about the entire order.

## 2. Separate component potential from packed-unit evidence

For a fully counted lot, the number that could be assembled is bounded by the smallest component quantity divided by its required per-unit quantity, rounded down and capped at the ordered quantity. This is not the number already correctly packed:

`component_capacity = min(ordered_units, floor(brackets/1), floor(screws/4), floor(leaflets/1), floor(boxes/1))`

Record `verified_complete_packed` only for units individually checked against the agreed contents and revision. For a sampled inspection, keep the sampled count and pass count separate; do not extrapolate an exact complete-unit count to uninspected boxes.

| Fictional lot | Ordered retail units | Components counted (brackets/screws/leaflets/boxes) | Component capacity | Individually checked complete packed |
|---|---:|---|---:|---:|
| A | 120 | 120 / 480 / 120 / 120 | 120 | 0 (all separately packed) |
| B | 120 | 120 / 440 / 120 / 120 | 110 | 110 (all checked; 10 missing screw sets) |
| C | 380 | 380 / 1520 / 380 / 380 | 380 | Unknown (30 sampled; 29 passed) |
| D | 380 | 380 / unknown / 380 / 380 | Unknown | Unknown (not inspected) |
| E | 120 | 120 / 480 / 120 / 120 | 120 | 120 (all checked) |

A and E look identical in an aggregate inventory export but require different actions. A needs documented rework and verification; E may proceed to the agreed acceptance decision. B has a shortage, C is a sample finding that needs the agreed sampling decision, and D has missing evidence. Keep all lot/revision boundaries: one lot's extra pieces do not retroactively complete another shipment.

If a hypothetical rework operator can assemble and check 30 units per hour at an all-inclusive labor rate of USD 40/hour, completing 120 verified unpacked kits costs an estimated USD 160 in labor before materials, handling or other fees. The actual labor cost needs an authorized work order and actual hours. Do not count a projected repair as recovered stock.

## 3. Keep an inspection and handover ledger

Suggested columns: local quote/PO reference, supplier listing URL, product and packaging revision, lot ID, planned retail units, expected component quantities, actual count or unknown, scope of inspection, verified complete units, sample size/pass count, discrepancy, evidence reference, proposed corrective action, agreement for reinspection costs, and release decision. These are suggested buyer-side ledger columns, **not native Actor output**. Preserve the supplier's quotation, packing list and any authorized inspection report separately. A photo of a pre-production sample or a checklist with no lot ID does not establish what shipped.

This is a static educational example. No supplier contact, quote submission, inspection, order or Actor execution has taken place. Use licensed or authorized inputs and check [current Actor pricing](https://apify.com/tubetext/alibaba-yiwu-image-search/pricing) before any live run.
