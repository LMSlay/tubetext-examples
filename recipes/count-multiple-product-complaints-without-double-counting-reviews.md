# Count multiple product complaints without double-counting reviews

A seller researching product improvements may want to know which problems appear together in reviews. A single review can describe several different concerns. Counting each concern is useful; counting the review itself several times is not.

This is a static analyst worksheet using fictional review records. It does not estimate product defect rates, investigate reviewers, advise review removal, or claim that a product actually failed.

## Start with a bounded review-text sample

Use review records that you are authorized to analyze. Keep the product and marketplace, the review's stable identity when available, its source, the variant if explicitly identified, its date, the collection window and the actual review text. Do not rely on reviewer names or collect unnecessary personal information.

[TubeText Amazon Product API & Scraper](https://apify.com/tubetext/amazon-product-search-scraper) can help find products and observe a limited set of reviews. Its [output schema](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) describes a number-of-ratings field and optional star distribution separately from the detail-page top review sample (approximately 8–13 shown reviews, with date, variant and other details when provided). It is not a complete historical review export or a representative sample by month or variant. It does not give the number of actual purchasers affected by a defect.

If a review identity is not provided, preserve its origin and mark uncertain duplicates rather than silently joining two similar texts. For a broader sample, use permitted seller data or other authorized evidence. Amazon's [Customer Review Insights](https://sell.amazon.com/blog/customer-review-insights) describes an independent seller tool that groups review themes; [Product Opportunity Explorer](https://sell.amazon.com/tools/product-opportunity-explorer/) can also provide seller-side purchase and return insights. Do not attribute these official features to TubeText.

## Example: choose one row per review, then add multiple labels

Fictional sample for the same marketplace and a verified product variant:

| Review | Review text (invented) | Concern labels | Include in complaint-text denominator? |
|---|---|---|---|
| R1 | The lid leaks and the hinge is hard to open. | Leak, hinge | Yes |
| R2 | It leaks around the rim. It leaked again the next morning. | Leak (once) | Yes |
| R3 | Easy to clean; the hinge was stiff, but otherwise good. | Hinge | Yes |
| R4 | Arrived promptly and works well. | No reported product issue | Yes |
| R5 | Rating only; no text available. | Unknown | No |
| R1 again | The same verified review ID reappears in another permitted export. | Duplicate of R1 | No |

This creates four eligible unique review texts, three with at least one concern. Leak occurs in two reviews (2/4 = 50%); hinge occurs in two (2/4 = 50%); both appear together in one (1/4 = 25%). Three of four reviews have any of the two concerns (75%), not four of four. Total review-label assignments = four. Repeating the word “leak” in R2 does not create another affected review, while the two different concerns in R1 are both retained.

The rating-only record is not evidence of a concern or evidence that no concern exists. The repeated copy is not a new review. Report six input observations, four eligible unique texts, one missing-text record and one verified duplicate. If identity is uncertain, report the unresolved duplication explicitly. These are shares within this invented sample, not defect incidence among orders.

## Convert signals into a decision-ready action list

| Concern | Sample evidence | Next verification |
|---|---|---|
| Leak | R1, R2 | Ask the authorized QA team to check seal and lid performance against the actual product and a documented test procedure. |
| Hinge | R1, R3 | Inspect hinge fit and opening feel across the applicable variants or batches. |
| Leak + hinge | R1 | Review this observation for a possible shared assembly issue; do not treat co-occurrence as a confirmed root cause. |

For each label, retain the supporting review reference, a short evidence excerpt if authorized, and the distinction between reported symptom, verified cause, and next action. Prefer a human check for mixed or ambiguous text. Do not label a positive statement about a feature as a complaint just because a keyword occurs.

For comparing products, use the same inclusion rules, label definitions, language handling and time range. Keep each confirmed variant and time period as a separate group, along with missing-variant records. Do not claim a balanced historical panel simply because a top-review field returns several dates. Compare authorized larger samples with compatible coverage, not only whichever reviews appeared at the top on a given day.

Use seller-authorized shipment, return and inspection records if you need actual incident rates. Public feedback is a way to find questions worth testing; it is not proof of engineering failure, a forecast of refunds, a review-policy violation, or a measured reduction in defects. Do not pressure reviewers or remove legitimate criticism.

This worksheet is a static example. No Actor run, product inspection, data export or customer outcome was verified. Check the current Actor pricing and applicable data-use terms before running it.

TubeText Labs · checked 2026-12-27.
