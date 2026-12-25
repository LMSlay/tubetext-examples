# Reconcile Amazon competitive-price thresholds with public offers

A seller can see competitors listed around £23 and still receive an eligibility warning referring to £9.97. That does not establish that either figure is wrong, or that a price reduction is profitable.

A [UK FBA seller reported this discrepancy](https://www.reddit.com/r/AmazonFBA/comments/1yk5ddl/am_i_being_shadow_banned_by_amazon_and_how_do_i/) in December 2026. The seller initially saw their own offer featured on another phone, then reported seeing a list of four offers instead of the Featured Offer. The thread did not establish the underlying reference, the exact competing variation, an executed sale, or an eventual resolution. It is an example of a diagnostic question, not proof of a platform-wide error.

## Keep three price signals and an independent cost floor

| Signal | What it can establish | What it cannot establish |
| --- | --- | --- |
| Public displayed product price and observed offer | An observation for a particular product, marketplace, viewer context and time | The seller-specific price-health decision, all available offers, or actual purchase price |
| Competitive price reference | An Amazon-provided comparison signal for the relevant ASIN, where returned through authorized seller tools | That the public Amazon price or a different variation is the reference |
| Featured Offer Expected Price (FOEP) | An estimate for the seller's SKU and applicable buyer location | Guaranteed placement or sales |
| Seller's contribution floor | The minimum acceptable economics under the seller's own assumptions | Placement eligibility |

Amazon's [location-based SP-API example](https://github.com/amzn/selling-partner-api-samples/discussions/106) describes `CompetitivePriceThreshold` as derived from pricing at other retailers; being above it after shipping and applicable points can affect eligibility. Its `WasPrice` is a separate historical paid-price measure, and location-specific FOEP is another signal. Do not substitute a storefront list price for these records. [Amazon's competitive-summary example](https://github.com/amzn/selling-partner-api-samples/discussions/100) describes the relevant data and notifications; they require the seller's authorized integration. Amazon's [Featured Offer explanation](https://sell.amazon.com/blog/buy-box-featured-offer) also distinguishes display preference from other available offers.

## Build a review packet, not a repricing rule

1. Record the exact child ASIN, marketplace, currency, condition, pack size, seller and observed shipping/delivery conditions. Keep timestamp and any known buyer context. A similarly named variation is not automatically comparable.
2. Obtain the seller's own current Pricing Health record, if authorized. Preserve the reference type, amount, time and exact SKU/ASIN. A missing or expired record means unknown; do not borrow a reference from a neighboring variation. Do not assume a public data provider can supply the account's eligibility.
3. Record the selected Featured Offer and the presence of other available offers separately. No featured offer in one context does not imply all offers vanished or that the product is universally unavailable.
4. Work out the contribution after applicable tax treatment, referral, fulfillment, shipping, sourcing, returns, advertising and other applicable costs. If the seller's actual economics are missing, the decision remains unverified.

Fictional calculation using the reported price magnitudes, not the seller's real economics: assume the comparison threshold is £9.97, the current offer is £23.00, shipping and points are both zero, and the seller's other total costs are £11.50 per unit (for this simplified example treat costs as fixed). The requested reduction would be £13.03 and the modeled contribution at the threshold would be **−£1.53 per unit**. Even if such a price improved eligibility, it would not establish a profitable listing or a guaranteed Featured Offer. Real costs can vary with price and taxes; calculate them at each candidate price.

| Observation | Review status |
| --- | --- |
| £23.00 public price, £9.97 verified same-context reference, costs unknown | Reference discrepancy; margin unknown |
| Same with simplified £11.50 costs | Below modeled floor; do not automatically change price |
| £9.50 item + £1.00 shipping, comparison threshold £9.97, no points | Compare £10.50 rather than £9.50 |
| £9.50 item, shipping unknown | Incomplete delivered-price comparison |
| £9.97 reference for a different pack/ASIN or expired | Not comparable |
| No Featured Offer, four other offers visible | Selected placement absent in observed context; availability not proved false |

## What the public product scraper can contribute

[TubeText Amazon Product Search](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) documents the ASIN, price text, currency, and optional product details such as availability, seller and shipper. Its [input schema](https://apify.com/tubetext/amazon-product-search-scraper/input-schema) selects the marketplace by country, not an individual postcode/Prime buyer context. Product details for keyword results are off by default and are a separately billed event when requested. These are useful for an authorized public-price evidence packet, but not a substitute for seller-authorized SP-API or Pricing Health, full offer-list coverage, actual shipping cost, or private seller economics.

Use the packet to review an apparent discrepancy and, if needed, give Seller Support evidence about the exact variation. Do not repeatedly change prices until a badge appears; the review can conclude *not enough evidence*. No live product lookup, seller account access, change, support contact or order was performed.

Related: [check Featured Offer identity before calling a price drop](check-amazon-featured-offer-identity-before-calling-a-price-drop.md) and [separate used and new offers](keep-amazon-used-offers-separate-from-featured-new-price.md). This checklist focuses on a separate issue: the seller's private price reference and economics do not come from public offer observation.
