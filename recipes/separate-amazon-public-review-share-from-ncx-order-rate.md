# Separate Amazon public review share from NCX order rate

You can use public product reviews to identify possible listing or product issues. The share of negative reviews in a visible sample is not the seller's order-level Negative Customer Experience (NCX) metric.

## Match the numerator and denominator

Amazon's [Voice of the Customer seller guide](https://sellercentral.amazon.com/seller-forums/discussions/t/ec4b0f7a-8a96-49f6-ad94-660aa0f84012), published by an Amazon representative, distinguishes NCX Return Rate and NCX Review Rate. The former uses orders returned because of product/listing problems; the latter uses relevant one- or two-star reviews. Both use total orders as their denominator, not the number of visible reviews.

An [Amazon representative's NCX explanation](https://sellercentral.amazon.com/seller-forums/discussions/t/afd0cac0-ebfd-43e3-b390-68e50d2c159e) also specifies that multiple reports can relate to one order and ASIN: returns, contact, refund or review do not automatically count as separate overall NCX orders. Keep the overall rate distinct from the component rates. Check the actual seller dashboard for its applicable reporting scope, rather than attempting to reconstruct its benchmark from public data.

## Worked example (all numbers fictional)

Suppose one public product page exposes a fixed sample of ten written reviews. Four are one or two stars; three of those describe relevant product/listing issues. This is a **40% low-star share** and a **30% issue-bearing low-star share within this selected sample**. Neither figure is calculated from the order population.

Independently, assume an authorized seller export for one matching ASIN/offer and one reporting window contains 200 orders. The deliberately simplified toy record has these qualifying issue events:

| Order | Return issue | Relevant low-star review | Support contact issue |
| --- | --- | --- | --- |
| A | yes | yes | no |
| B | yes | no | no |
| C | no | yes | yes |
| D | no | no | yes |

The other 196 orders have no qualifying issue in the hypothetical complete export. There are six event flags but only four distinct affected orders. The illustrative overall NCX order rate is 4/200 = 2%; return component = 2/200 = 1%; review component = 2/200 = 1%, assuming one qualifying review for each listed review order. The component shares overlap and do not necessarily total the overall rate. A naïve event count of 6/200 = 3% would overcount. The public sample has different selection and coverage, so its 30% is not comparable to the 1% internal review component.

An incomplete private export, absent order identifiers, unknown review linkage or unavailable denominator should be recorded as unknown, not as zero. Avoid merging variants or time periods without confirming their scope. Use the seller's official dashboard for actual NCX metrics; public reviews alone do not support a competitor NCX estimate or a claim about actual returns.

## Use with TubeText

The [Amazon Product Search Scraper output schema](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) documents observed product information and, with details enabled, approximately 8–13 displayed top reviews when available. Use those for small evidence samples and listing-comparison workflows, keeping the exact marketplace, ASIN, observed date, variant label and sample counts. This is not a random review sample, seller order/return export, seller support feed or Voice of the Customer dashboard. The numbers above are fictional; no production Actor, seller account or order data was accessed.
