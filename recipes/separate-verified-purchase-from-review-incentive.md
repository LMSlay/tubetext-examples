# Separate verified purchases from review incentives before scoring products

A product researcher might want to compare reviews written by verified buyers with reviews obtained through rewards. These are not opposite categories. A purchaser can also receive a reward, and an absent badge does not establish either fact.

## Keep the evidence as separate columns

Google's [product review feed schema](https://developers.google.com/product-review-feeds/schema/) has distinct optional fields for purchase verification, incentive disclosure, collection method and transaction linkage. A post-fulfillment invitation and an unsolicited review are collection methods, not incentive flags. The [Merchant API release history](https://developers.google.com/merchant/api/release-notes/rest/reviews) dates the addition of the two separate boolean fields to July 2025.

For internal analysis, use three states for each boolean: Yes, No and Unknown (not supplied/not established). Keep the review's original platform, product reference, observation date, rating, and evidence for each flag. A bare absence of an incentive label is not evidence that a review was organic. Do not infer a purchase from the wording, a star rating or an invitation alone.

## Worked worksheet (fictional, not scraped)

| Review | Verified purchase | Disclosed incentive | Collection method | Stars |
| --- | --- | --- | --- | --- |
| A | Yes | Yes | Post-fulfillment | 5 |
| B | Yes | No | Unsolicited | 3 |
| C | Yes | Unknown | Unknown | 4 |
| D | No | Yes | Unknown | 2 |
| E | Unknown | No | Unknown | 4 |
| F | Unknown | Unknown | Unknown | 1 |

- Verified purchases: 3 Yes, 1 No, 2 Unknown. The average of the three Yes rows is 4.0 stars.
- Incentives: 2 Yes, 2 No, 2 Unknown. The averages of the two known groups are 3.5 stars each.
- Verified and explicitly non-incentivized: B only; 3 stars. Excluding unknowns from the subset does not establish that the remaining reviews are representative.
- The six-row average (19 / 6 = 3.17) describes only this synthetic worksheet. It does not demonstrate that incentives do or do not change ratings.

For each product show the observed sample count, number of missing flags, and the denominator for each group. Keep mixed and unknown records in the underlying ledger. Do not label a seller suspicious or a review fake based on the incentive flag alone.

## Where TubeText fits

The [Amazon product search Actor output schema](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) documents `topReviews` with `includeDetails`: a limited sample of the reviews presented on a public product page, including `verifiedPurchase` and other review fields when available. It does not document a dedicated incentive disclosure, invitation method, or transaction ID. Retain that limitation; use Unknown unless you have separately established evidence from an authorized source. Some product pages may omit the sample itself. Do not use the total rating count as the size of this sample.

Check the Actor's current Pricing tab before any run. This worksheet does not run it, fetch new reviews, or test its runtime behavior.

## Internal analysis is not a merchant feed

Do not submit competitors' public reviews as your own. Google's [Product Ratings policies](https://support.google.com/merchants/answer/6098512?hl=en) require disclosure of incentives for applicable product reviews, prohibit making the reward contingent on whether the review is positive or negative, and restrict duplicated and syndicated content. Its [merchant-review partner requirements](https://support.google.com/merchants/answer/14337038?hl=en) govern reviews of the merchant itself separately. Consult the actual program's policy; the product review schema is not permission to incentivize reviews in every context.

Use genuine first-party, authorized records for an eligible merchant feed. Never invent reviewer data, reward flags, purchase status or transaction identifiers to make an export pass validation. The internal worksheet above is not a feed generator.
