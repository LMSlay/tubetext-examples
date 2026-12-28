# Compare CPT and CIP supplier quotes with matched cargo insurance

**Scenario:** two supplier quotations show the same shipment of 1,000 units to the same cargo terminal, but one includes insurance and one does not. A cheaper line item does not always mean a cheaper insured shipment.

This is a fictional procurement worksheet. It is not a carrier quote, insurance recommendation, legal advice, or evidence of any supplier's performance.

## 1. Record cost, risk and coverage as different fields

For contracts using Incoterms® 2020, the [ICC Academy explanation of CPT and CIP](https://academy.iccwbo.org/incoterms/article/incoterms-2020-cpt-or-cip/) describes the difference between the point where goods are handed to the contracted carrier and the named destination for which carriage is paid. Both CPT and CIP have early risk transfer at the agreed delivery point; paying freight to a particular destination is not evidence that the seller retains the transit risk until arrival.

CPT does not oblige the seller to arrange insurance. CIP generally requires seller-arranged cargo cover meeting Institute Cargo Clauses (A) or equivalent for at least 110% of the contract value unless the parties agree otherwise. The policy needs to cover the relevant journey to the agreed destination and permit the buyer or another entitled party to make a claim. A high insured amount does not mean all loss will be paid: check terms, deductible, exclusions, currency, journey and entitlement.

Record the exact term/version, both delivery and destination points, meaning of "per unit", actual order quantity, currency, cargo description, quote revision/validity and included freight/insurance scope. Confirm the separate sale provisions for payment, title, obligations and dispute handling; [ICC Academy's contract-of-sale explainer](https://academy.iccwbo.org/incoterms/article/incoterms-and-contract-of-sale/) explains why a trade rule alone is not the whole contract. Consult qualified trade/insurance professionals for a real shipment.

## 2. Walk through one normalized fictional quote

All values below are invented US dollar amounts. Assume both quotes cover the same quantity/specification/packing, destination terminal, transport scope and validity; the buyer's insurer quotes genuinely equivalent cover for the CPT case. The import/local costs are supplied as equal estimates solely for this illustration, not default amounts or actual customs assessments.

| Item | Supplier A (CPT) | Supplier B (CIP) |
| --- | ---: | ---: |
| Contract amount, including named-terminal carriage | 1,000 × $4.70 = $4,700 | 1,000 × $4.82 = $4,820 |
| Additional insurance needed to match scope | $180 | $0 (verified included) |
| Estimated import/handling costs outside quote | $400 | $400 |
| Estimated onward delivery beyond terminal | $250 | $250 |
| Modeled insured shipment total | $5,530 | $5,470 |
| Modeled cost per ordered unit | $5.53 | $5.47 |

In this scenario B is $60 lower after matching insurance, even though its initial contract is $120 higher. Its contract price is $4,820, so a 110% insured amount would be $5,302 if the standard minimum applies. A's separately quoted insurance matches that target amount and the relevant terms in this example. $5,302 is the assumed insured limit, **not** an insurance premium, an amount paid to the supplier or an automatic claim settlement.

The $180 extra premium is the assumption that reverses the order. Equal extra premium of $120 creates a modeled tie; if A's equivalent policy costs $80, A's modeled total is $5,430, $40 below B. Not all charges are equal in real shipments. Confirm currency, import assessment and handling with appropriate sources, avoid double-counting included freight, and rerun on the actual evidence.

## 3. Do not rank an unknown policy as included cover

If B shows "CIP" on a listing but you cannot verify the terms in the actual quote or obtain the required insurance evidence, mark "insurance unverified". A provisional price range can be recorded, but the quote cannot pass an equal-coverage comparison until the missing evidence is resolved.

For example, a $5,000 policy limit against that fictional $4,820 contract would fall $302 short of the stated standard 110% target if applicable. Another policy may use different exclusions or deductibles despite matching the numeric amount. If the named destination or order unit differs between sellers, stop the like-for-like comparison as well.

Use a worksheet with the original supplier listing price, quotation ID/revision, quantities and units, delivery point, destination, included carriage scope, insurance obligor, policy reference/status, insured value and currency, coverage/deductible/exclusions, outside costs and evidence date. For actual purchase decisions retain original authorized documentation privately. A public product image, familiar supplier name or storefront badge does not validate an insurance certificate or a specific freight contract.

## 4. Where TubeText fits

[TubeText Alibaba & Yiwu Supplier Finder by Image](https://apify.com/tubetext/alibaba-yiwu-image-search) documents image-based candidate discovery; the [output schema](https://apify.com/tubetext/alibaba-yiwu-image-search/output-schema) lists public price, MOQ, supplier and source URLs where available. Use those as first-pass candidates and keep currencies/units unchanged. The actor cannot verify agreed trade terms, actual freight or cargo insurance, binding supplier quotes, import liabilities or claims settlement. Reconcile the missing contract information through legitimate authorized quotes and qualified professionals, not guessed defaults.

References checked December 28, 2026: [ICC Academy CPT vs CIP](https://academy.iccwbo.org/incoterms/article/incoterms-2020-cpt-or-cip/), [scope of Incoterms and contract terms](https://academy.iccwbo.org/incoterms/article/incoterms-and-contract-of-sale/), [TubeText public output schema](https://apify.com/tubetext/alibaba-yiwu-image-search/output-schema). No purchase, live Actor execution or private data was used.
