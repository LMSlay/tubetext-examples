# Separate store stars from product stars in Google Shopping

One offer can display a product rating and a separate rating next to the seller. Don't put both into a single `rating` column: a product can be well reviewed even when a particular store has a weaker delivery record.

[Google's Product Ratings guide](https://support.google.com/merchants/answer/14620705) says product stars aggregate reviews from multiple sources and are matched using identifiers such as GTIN. [Google's Store Ratings guide](https://support.google.com/merchants/answer/190657/seller-ratings) describes an overall business experience primarily after fulfillment, aggregated by country. Neither is an order count.

## A paper example

Two offers show the same verified model, but different sellers:

| Offer | Product card | Beside the seller name |
| --- | --- | --- |
| Seller A | 4.6 stars, 220 product reviews | 4.1 stars, 60 store reviews |
| Seller B | 4.6 stars, 220 product reviews | Not shown |

The repeated 220 may be the same aggregate displayed twice; don't sum it as 440, and don't attribute it to either seller. A missing store rating is unknown, not zero. If the export doesn't show what the number is attached to, leave the rating scope unknown until you can verify the original display.

For product comparisons, verify the selected model or variant and save the product stars and count separately. For seller comparisons, keep the seller, view country, store-star count and time checked. Record price, shipping expectations and return terms separately; a star rating cannot tell you whether a particular shipping promise applies to that offer.

The offers and scores are fictional. This isn't a live shopping lookup or a claim that an Actor always returns both rating types. See also [verify the selected variant](google-shopping-canonical-vs-variant-click-url.md).
