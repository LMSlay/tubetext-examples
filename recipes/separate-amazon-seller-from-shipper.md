# Tell who sells an Amazon offer before sending a competitor alert

Seeing Prime or “Ships from Amazon” is not enough to label an offer Amazon retail. Record **Sold by**, **Ships from**, and the **Prime badge** separately for the exact offer you saw.

| Example snapshot | What you can report |
| --- | --- |
| Sold by Store A, ships from Amazon, Prime shown | Store A is the seller. Don't classify it as Amazon retail. |
| Sold by Store B, ships from Store B, Prime shown | Third-party seller and shipper on this offer. Prime doesn't contradict that: [Seller Fulfilled Prime](https://sell.amazon.com/programs/seller-fulfilled-prime) supports eligible seller-fulfilled offers. |
| Sold by missing, ships from Amazon | Seller unknown. Don't send the Amazon-retail alert or code it as a verified non-Amazon seller. |

1. Pin marketplace, exact ASIN and variant, condition, delivery location, and observation time. Record which offer is highlighted. The [Featured Offer](https://sell.amazon.com/blog/buy-box-featured-offer) isn't a list of all sellers.
2. Alert only on the change you can prove. If just the badge or shipper changed, report that. Use “Amazon retail is the featured seller” only when the **Sold by** field explicitly identifies the Amazon retail entity in that market. For retrospective order support, compare with the receipt or order record rather than today's product page.
3. A missing seller is a data-quality issue, not a confirmed competitive entry or exit. If details are needed, check their price before running the workflow on every search result.

TubeText maintains this checklist. The [Amazon Product Search output schema](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) lists seller and shipping fields on product details. The [input documentation](https://apify.com/tubetext/amazon-product-search-scraper/input-schema) describes opening the details page as a separately charged event. The fields don't prove complete offer coverage, and this guide used fictional offers rather than a live Actor run.
