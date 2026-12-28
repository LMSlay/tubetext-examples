# Recheck a sourcing shortlist after a product recall expands

A price-monitoring workflow can retain product rows for weeks. A recall review tied to an old snapshot should not remain final when the authority announces additional products, batches, or distribution channels. Recheck previously screened records, not only newly discovered products.

## Two reasons to revisit the old list

- On December 3, 2026, the US Consumer Product Safety Commission [announced an expanded Harppa high chair recall](https://www.cpsc.gov/Recalls/2027/Harppa-Expands-Recall-of-Convertible-High-Chairs-Due-to-Risk-of-Serious-Injury-or-Death-from-Fall-and-Entrapment-Hazards-Violate-Mandatory-Standard-for-High-Chairs). The newer announcement identifies 4-in-1 model BHC001 chairs, while referencing an earlier 5-in-1 recall. Review both notices and the actual product evidence; the newer URL's fiscal-year path is not its calendar publication date.
- On August 27, 2026, [CPSC reannounced a Mainstays dresser recall](https://www.cpsc.gov/Recalls/2026/Walmart-Reannounces-Recall-of-Mainstays-Nine-Drawer-Fabric-Dressers-Due-to-Risk-of-Serious-Injury-or-Death-from-Tip-Over-and-Entrapment-Hazards-Walmart-Distributed-Recalled-Dressers-Post-Recall-Sold-to-Consumers-Through-Liquidators), including purchases through liquidators after the original recall. Its approximately 165,250 units include approximately 165,000 from the earlier action. Do not sum the two announcements or assume later purchase dates exclude affected items.

Follow the current official notice and remedy for an affected product. Never use a public marketplace listing as permission to sell a recalled product.

## Record the notice separately from the listing

The [CPSC recall data documentation](https://www.cpsc.gov/Recalls/CPSC-Recalls-Application-Program-Interface-API-Information) describes machine-readable recall data. Preserve the notice ID, official URL, announcement date, retrieval time, affected scope, and any link to an earlier recall. Read the official notice itself for conditions; a model field alone may not represent every affected unit.

Keep a distinct identity for each proposed product or inventory lot: marketplace, listing ID, manufacturer, exact model, verified production code, and source of the physical-unit or authorized supplier evidence. Record the notice version evaluated for each candidate. When a notice expands, reopen the related records even if their price, seller or ASIN has not changed.

## Synthetic review queue

Suppose fictional notice V1 covers model M, batches 01 and 02. A related notice V2 expands the same action to batch 03. These identifiers and decisions are invented; they are not actual product recommendations.

| Candidate | Model and batch evidence | V1 | Recheck with V2 |
| --- | --- | --- | --- |
| A | M / 01, verified | Affected | Affected |
| B | M / 03, verified | Does not match V1 scope | Affected |
| C | M / unknown, listing only | Hold | Hold |
| D | N / 01, verified | Does not match V1 scope | Does not match V2 scope |
| E | Unknown / 03, visual similarity only | Hold | Hold |

V1 has one affected record and two held for missing evidence; V2 has two affected records and two still held. B is the newly affected record. There are still five candidates, not ten. A non-match refers only to the checked notice; it is not a safety clearance. If the official source cannot be retrieved, leave the prior result and its age visible but hold new sourcing decisions pending review.

## Where TubeText fits

The [TubeText Amazon Product API & Scraper schema](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) includes public ASIN, product title, marketplace and price, with optional detail information such as brand and the specification table. These fields can help organize a recurring shortlist; they do not establish the production code of physical stock, a supplier's authorized documentation, or remedy completion.

Check the regulator for the actual market and use qualified review where needed. The Actor is not an official recall database, safety certification tool or automatic listing clearance service. Do not rely on no search hits, photos or low prices to approve products. No actual inventory, product safety inspection, recall feed automation, purchase or Actor run was performed in this static worksheet; consult current Actor pricing before any live use.
