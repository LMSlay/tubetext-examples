# Separate sourcing candidates from customs evidence

A low displayed price or a nearby shipping warehouse can make a product worth investigating. Neither establishes its customs classification, manufacturing origin, or landed cost.

## 1. Keep discovery and evidence in separate tables

For authorized product research, the [TubeText AliExpress search output schema](https://apify.com/tubetext/aliexpress-search-scraper/output-schema) defines `productId`, `url`, `title`, `price`, `currency`, and `shipFrom`. The price can refer to the lowest variant. The [Alibaba & Yiwu image search output schema](https://apify.com/tubetext/alibaba-yiwu-image-search/output-schema) includes candidate listing identifiers, displayed prices, MOQ and, for Alibaba, `supplierCountry`. Image similarity is not a specification match.

Keep the source, timestamp, product ID, variant if established, observed price and its currency, seller location, and shipping location as **observations**. Preserve missing values. Use permitted data and respect source terms. Do not copy a listing category into a commodity code field or a shipping/supplier country into a manufacturing-origin field.

Maintain a separate buyer-owned evidence table, keyed by candidate ID and exact product revision, with:

- verified material, construction, intended use, packaging and quantities;
- independently documented manufacturing information;
- destination and relevant date;
- qualified customs review reference, scope and date;
- unresolved discrepancies and the next evidence owner.

These are proposed workflow columns, not fields supplied or verified by the Actors.

## 2. Example: four similarly pictured desk organizers

Fictional values, not live listings or actual import advice. The documents below are imaginary placeholders. “Review-ready” means only that this illustrative project has enough evidence to hand to its reviewers, not that goods are legally compliant or approved to import.

| Candidate | Listing observation | Buyer evidence | Handoff |
|---|---|---|---|
| A | ships from GB, displayed GBP 12 | no manufacturing information or material record | HOLD |
| B | supplier country CN, displayed USD 3 | material, use, packaging and manufacturing records match revision R2; destination and review date recorded | REVIEW-READY |
| C | same image as B, displayed USD 2 | material record refers to R1 rather than R2 | HOLD |
| D | supplier country CN, displayed USD 4 | specification matched; manufacturing record missing | HOLD |

Four candidates, one ready for human review, three held. Even B does not establish a commodity code, preferential treatment, total duties, final price, or authorization to import. No candidate is a purchase recommendation.

## 3. Review gate

UK example: the official [Trade Tariff](https://www.gov.uk/trade-tariff) explains which product details can be needed for classification. [HMRC's rules-of-origin guidance](https://www.gov.uk/guidance/check-your-goods-meet-the-rules-of-origin) distinguishes where goods originate from where they are bought or dispatched. Consult the relevant official sources and qualified customs professionals for the exact goods and jurisdiction. A review for another product revision, destination or date is not automatically valid for this one.

When a price or listing changes, keep the original observation and review whether the evidence still matches. Do not infer or guess codes, origin, tax relief or declarations in bulk.

This is a static handoff checklist, not a customs classifier or live test. No Actor was run. TubeText provides candidate-discovery data; product verification and compliance decisions remain separate.
