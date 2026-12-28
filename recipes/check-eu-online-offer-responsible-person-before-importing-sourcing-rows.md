# Check EU online-offer evidence before turning supplier search rows into listings

A sourcing result is a candidate, not an EU-ready product offer. An image match, a nearby warehouse, or a seller's certification badge cannot supply missing manufacturer or responsible-person evidence.

## Keep two records

For authorized sourcing research, the [TubeText Alibaba and Yiwu image-search schema](https://apify.com/tubetext/alibaba-yiwu-image-search/output-schema) defines candidate `source`, `productId`, `url`, `image`, `shopName`, `moq`, `supplierCountry` and optional Alibaba `certifications`. The [AliExpress search schema](https://apify.com/tubetext/aliexpress-search-scraper/output-schema) includes `productId`, `url`, `title`, `price`, `shipFrom` and `shipTo`. These are observations, not verified product safety or legal identity records. A missing optional value is unknown. Record the source and retrieval time; use only permitted data and respect the source's terms.

For the proposed product, maintain a separate buyer-owned record keyed by the supplier's verified model/revision and your destination market. For goods in scope of the EU General Product Safety Regulation (GPSR), [Article 19 of Regulation (EU) 2023/988, consolidated text](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A02023R0988-20260529) describes information to display in distance-sales offers. [The Commission's business guidelines](https://eur-lex.europa.eu/eli/C/2025/6233/oj/eng) explain the requirements. Have your qualified reviewer confirm applicable rules for the product and destination, including sector-specific requirements and language.

| Review input | Evidence to collect for your own product and offer |
|---|---|
| Manufacturer | Identified manufacturer with verified postal and electronic contact details |
| EU responsible person | When the manufacturer is outside the EU, the relevant responsible person's identity and postal/electronic contact; verify their role covers the exact product. Article 16 also addresses the responsible economic operator for products in scope. |
| Product identification | Matching model or other identifier, type and image of the actual proposed product, not just a similarity result |
| Safety information | Applicable warnings/instructions checked for the destination language and actual revision; a qualified reviewer determines applicability |
| Visibility | Evidence that the intended customer-facing offer displays the applicable information clearly; a private supplier PDF alone does not establish this |

Do not copy another listing's contacts or warning text into your own offer. A shop or warehouse address is not necessarily the manufacturer or the responsible person's address. A certificate name in search results is not a verified report for your product. Keep private documents access-controlled rather than publishing them in your source dataset.

## Fictional import queue

All rows below are hypothetical; none describes an inspected product or a compliance decision.

| Candidate | Proposed proof | Workflow status |
|---|---|---|
| A: low-priced listing ships from an EU warehouse | Manufacturer identity and location unknown | HOLD: warehouse is not manufacturer proof |
| B: non-EU manufacturer verified | EU contact belongs to an unrelated product | HOLD: role coverage mismatch |
| C: non-EU manufacturer and matching EU contact confirmed | Model and applicable warning language not verified | HOLD: product/market evidence incomplete |
| D: same product photo as an existing offer | Its contact and warning text were copied from that other offer | HOLD: no independent product evidence |
| E: exact model, manufacturer, applicable contact, identifiers and destination documentation collected | Draft display verified, qualified reviewer decision pending | REVIEW-READY, not approved |

Four held rows, one ready for a qualified review. No automatic publication. When a supplier, product revision, intended destination, warning or contact changes, invalidate the affected evidence until reviewed again. The same picture or supplier name does not justify reusing a prior approval.

## What the Actors cannot do

TubeText helps shortlist permitted product observations. Neither of the linked Actors verifies manufacturer identity, a responsible-person mandate, technical records, required safety warnings, legal compliance, or visibility on your own proposed shop. Do not advertise clearance or product safety from search output. Check the current pricing pages before a run; charges may apply. No Actor, external product, buyer account or actual legal review was run for this static checklist.
