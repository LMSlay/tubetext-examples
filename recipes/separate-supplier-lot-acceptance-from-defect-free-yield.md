# Separate supplier lot acceptance from defect-free yield

A visually similar supplier listing can help you decide whom to ask for a quote. A passed sample inspection is a separate procurement decision, and it is not proof that every delivered unit is saleable.

[NIST's Engineering Statistics Handbook, acceptance sampling](https://www.itl.nist.gov/div898/handbook/pmc/section2/pmc21.htm) explains that sampling is primarily a way to decide the disposition of an immediate lot, rather than to estimate its quality. Its [sampling-plan discussion](https://www.itl.nist.gov/div898/handbook/pmc/section2/pmc22.htm) distinguishes acceptance and rejection criteria, and producer and consumer risks. An actual inspection plan must be agreed for the relevant product, lot, defect classifications, inspection method and risk. The example below is invented; it is **not** an AQL standard table or a recommendation that this acceptance number is appropriate for a real product.

## Fictional single-sample comparison

Suppose each shipment has 1,000 units, the agreed toy plan samples 80 units uniformly at random without replacement and accepts if at most two sampled units are defective. The count is defective **units**, not a count of individual defects. Missing sample results are not zero defects.

| Lot | Sample actually inspected | Sampled defective units | Observed sample proportion | Toy decision | Unsampled units |
|---|---:|---:|---:|---|---:|
| A | 80 | 2 | 2.50% | Accept | 920 |
| B | 80 | 3 | 3.75% | Reject | 920 |
| C | 50 | 0 | 0% | Incomplete | 950 |

Accepting A under the stipulated rule does not mean 998 of the 1,000 units are good. Rejecting B does not mean all 1,000 units are defective. C is incomplete and should not be marked as passing because 30 of its planned sample units have not been checked.

A simple probability illustration shows why: if the fixed 1,000-unit lot *hypothetically* contains exactly 20 defective units, sampling 80 without replacement has about an 18.56% chance to observe zero defectives, and about a 78.92% chance to observe two or fewer. If the lot hypothetically contains 50 defective units, the chance to observe two or fewer is about 21.86%. These are **conditional** hypergeometric calculations for specified lot compositions, not estimates of the actual defect rate, a warranty of quality, or evidence about any supplier.

## Keep the sourcing worksheet stages separate

1. **Discovery:** Keep source, date, supplier/listing identifier, exact photo, listed MOQ, price currency and applicable quantity. Exact product fit remains unverified until the specifications are checked.
2. **Quotation:** Compare matching variant/packaging/specification, quantity, payment, freight terms and quote validity. Save the agreed criteria and responsible party before samples or production.
3. **Inspection:** Maintain lot/batch and revision ID, sample plan version, actual inspected count, sampled defective-units count, defect class, evidence, and disposition. Incomplete sampling stays incomplete.
4. **Receipt and cost:** Track actual received quantity, rejected/reworked units, shortages and customer returns separately. Calculate verified saleable-unit cost only from reconciled records; don't divide by an assumed 100% yield or label an accepted lot defect-free. Safety-critical product requirements require the appropriate qualified inspection, testing and applicable compliance checks, not this toy rule.

[TubeText Alibaba & Yiwu Supplier Finder by Image](https://apify.com/tubetext/alibaba-yiwu-image-search) and its [output schema](https://apify.com/tubetext/alibaba-yiwu-image-search/output-schema) document candidate listings, prices, MOQ, supplier attributes and source-specific match fields. This can support the initial comparison of authorized product images. It does not establish verified factory quality, an agreed inspection plan, lot contents, a sampling outcome, a contractual refund right, or final landed costs. Keep actual inspection records from your authorized buyer/inspector workflow separate.

**Scope:** Static educational fixture, no real supplier or order, no purchase recommendation or certification. Twelve arithmetic and logical assertions checked the counts, toy decision boundaries and conditional sampling probabilities. No Actor run, inspection, external contact, purchase or fee.
