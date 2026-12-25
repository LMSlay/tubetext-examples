# Amazon listing comparison: shared offers, generic listings, and copied-content candidates

A seller comparing two product pages needs to distinguish an offer on a shared page from a separate listing that appears to reuse content. A separate ASIN, a higher price, or a similar image alone is not a finding of infringement.

## Keep the cases separate

- **Shared product page:** Amazon describes matching eligible offers to existing product detail pages; different sellers' prices can appear on the same page. Brand/category permission can matter.
- **Generic product exception:** Amazon's generic-product policy requires other sellers to use their own listings and does not allow converting an existing generic listing to branded simply by changing the brand field. A separate generic ASIN is therefore not inherently suspicious.
- **Different ASIN, similar content:** record the comparison as a candidate, not a counterfeit, ownership or policy verdict. Compare the exact marketplace, ASIN, observed time and which assets are similar. Missing details mean unknown.
- **Rights question:** keep the owner's original photographs, drafts, publication timestamps and permission records separately. A URL or matching file hash identifies a reference or identical bytes, not the owner, license, or whether copying was unauthorized. Different hashes do not rule out a cropped or recompressed image.

## Static comparison

These fictional labels are not live ASINs or scraped records.

| Marketplace | Listing | Brand status | Offer shown | Asset observation | Status |
|---|---|---|---|---|---|
| US | Record A | branded | Seller X, $20 | own reference | baseline |
| US | Record A | branded | Seller Y, $24 | same detail page | shared-page offer observation |
| US | Record B | generic | Seller Z, $25 | same-looking title and photograph | candidate; rights unknown |
| US | Record C | generic | Seller W, $24 | no detail data | insufficient evidence |
| UK | Record A | unknown | not captured | same identifier text | separate marketplace observation |

That is five observations, four marketplace/listing keys and no established rights violations. Do not sum observations as five distinct products or merge the US and UK records solely on the identifier. If the original is genuinely generic, a second seller normally needs a separate listing; content rights still need their own assessment.

## Where TubeText fits

The [Amazon Product API output schema](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) documents ASIN, product title, price, and optional details such as brand, bullets, description, image references, and seller. These can help organize authorized product snapshots. It does not document ownership verification, complete competing-offer history, reverse-image matching, inventory authenticity checks, or infringement adjudication. Optional detail fields can be absent. Product, detail and Actor Start fees may apply; check [current pricing](https://apify.com/tubetext/amazon-product-search-scraper/pricing). This is a static workflow, not an executed Actor run.

Use records you are authorized to access and process under applicable Amazon terms. Do not download or republish other sellers' copyrighted assets for a public example, submit automated complaints, or infer that a similar product is counterfeit. If a rights owner needs to take action, Amazon provides different reporting routes depending on Brand Registry enrollment; review the current requirements and evidence first. The platform decides the outcome. This checklist is not legal advice.

## Official reading

- [Creating or matching product listings](https://sell.amazon.com/blog/amazon-product-listings)
- [Generic product policy and brand changes](https://sell.amazon.com/blog/sell-generic-products)
- [Reporting suspected rights violations](https://sell.amazon.com/blog/report-a-violation-to-amazon?mons_sel_locale=en_US)

Source pages checked December 25, 2026.
