# Separate product reviews for the selected variant from listing-wide ratings

An accessory, empty box and complete item may be offered under the same marketplace listing. The overall star rating describes a different population from reviews that are explicitly linked to the item you intend to buy. A high parent-listing rating is not evidence that the selected variant has the same rating, or that an item is authentic.

## What the search result can establish

The [TubeText AliExpress Search API](https://apify.com/tubetext/aliexpress-search-scraper) documents listing-level data: product ID, title, price, rating and sales indicator. Its [output schema](https://apify.com/tubetext/aliexpress-search-scraper/output-schema) specifies that the price is the lowest variant price and the parsed sold count is a lower bound. Review bodies and review-to-variant identifiers are not in the documented output. Do not infer them from the title or create an implied variant-specific quality score.

Use listing snapshots only where you have permission. AliExpress's [Terms of Use, section 3.2](https://terms.alicdn.com/legal-agreement/terms/suit_bu1_aliexpress/suit_bu1_aliexpress202204182115_66077.html) restrict systematic collection and commercial exploitation of site content without permission. This example uses fictional review records, not data gathered from the marketplace. A review dataset would be a separate authorized source, not another field from the Actor.

## Match reviews to an exact selection

1. Record listing ID, target variant identifier, variant label/version, capture time and market. Explicit matching by stable variant ID is preferable to guessing from a product name.
2. In an independently authorized review export, retain the review identifier, source and snapshot time, raw rating, and variant evidence. Deduplicate identical records within the snapshot. If two rows with the same review ID disagree, resolve the version or set the review aside; do not choose the more favorable one.
3. Separate three populations: TARGET (explicit matching variant), OTHER (explicit different variant), and UNKNOWN (no reliable match). If labels such as "blue" are reused for a different listing or revision, don't merge them as a target.
4. Calculate counts and ratings within each group, giving the denominator of valid rated reviews. Report missing ratings separately, and do not coerce missing to zero.
5. Retain the displayed listing-wide rating as a distinct source field. Missing or partial exports are not full-listing data.

## Static example

A fictional listing L-001 offers a blue desk figure (target V-A) and an empty display box (V-B). The displayed listing-wide rating is 4.8; the listing card shows $3 as the minimum variant price. The figure's actual price is not supplied.

Suppose a permitted snapshot contains the following nine rows. For readability the example uses fabricated IDs rather than reviewer names.

| Review ID | Variant evidence | Stars | Group |
| --- | --- | ---: | --- |
| r01 | V-A | 5 | TARGET |
| r02 | V-A | 1 | TARGET |
| r03 | V-A | 2 | TARGET |
| r04 | V-B | 5 | OTHER |
| r05 | V-B | 5 | OTHER |
| r06 | V-B | 5 | OTHER |
| r07 | missing | 5 | UNKNOWN |
| r08 | V-A | missing | TARGET |
| r04 | V-B, identical repeat | 5 | OTHER (duplicate) |

After deduplication: eight unique rows. Four target rows, three with valid stars and one unrated. Three other rows, all rated. One unknown row, rated. The target mean is (5 + 1 + 2) / 3 = 2.67; the other mean is 5.00; the unknown mean is 5.00, based on one rating. Across all seven rated rows the sample mean is 4.00. The sample's all-rated mean is not the separately displayed listing-wide 4.8.

| Population | Unique reviews | Valid rated | Mean stars |
| --- | ---: | ---: | ---: |
| TARGET | 4 | 3 | 2.67 |
| OTHER | 3 | 3 | 5.00 |
| UNKNOWN | 1 | 1 | 5.00 |
| All captured | 8 | 7 | 4.00 |

The target rating is based on three records, not eight or the platform's unknown full population. Exact variant identification covers seven of eight records. There is no basis for determining the figure's real price, overall authenticity, review manipulation, defect rate or seller fraud from this sample.

## Decision record

- If the target subset is missing or insufficient for the question, mark its rating **unknown or insufficient evidence**, not the listing's rating.
- Verify the exact current variant and the order separately; reviews may refer to older versions.
- Authenticity requires independent item-specific evidence: for example, a brand's own documented verification process and authorized distribution information. [POP MART's official verification guidance](https://www.popmart.com/en-US/help/authenticity-check) is an example of such a separate process, not a verdict about a marketplace listing.
- A claimed return, partial refund or dispute outcome needs its own documentation; the review sample alone cannot establish it.

This static checklist was reviewed against the product's public documentation on December 27, 2026. No Actor, marketplace review collection, purchase or authenticity test was performed.
