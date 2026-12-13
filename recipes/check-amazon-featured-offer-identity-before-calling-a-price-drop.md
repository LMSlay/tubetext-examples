# Check Featured Offer identity before calling it a price drop

A Featured Offer notification can mean the same offer got cheaper, or a different seller won the Buy Box. An item price that looks lower may cost more after shipping.

1. **Match the buyer context.** Compare the same child ASIN or variant, pack size, condition, marketplace, currency, and equivalent shipping and eligibility context. Use timestamps for both observations. Keep buyer addresses and account information out of shared exports.
2. **Match the offer.** Verify the seller and fulfillment terms, and use a stable offer ID if you have one. The same shipper or “fulfilled by Amazon” doesn't establish the seller. If the offer can't be matched, label it unverified rather than calling it a same-offer price change.
3. **Calculate comparable delivered price.** Add evidenced shipping and mandatory fees, subtract discounts the same buyer would actually qualify for, and use a consistent tax basis. A list price, conditional coupon, missing shipping, or unknown seller isn't a checkout quote.
4. **Label the change you can support.** Distinguish a comparable reduction, a winner or terms change, no eligible offer, and insufficient evidence. Keep the original observations so a reviewer can check. Displayed price changes aren't completed sales.

**Fictional example:** Seller A goes from the featured slot at $28 with free shipping to seller B at $22 plus $8 shipping. The displayed item price drops by $6, but the observed pre-tax delivered figure goes from $28 to $30. That's a winner change, not a $6 same-offer discount.

[Amazon's notification reference](https://developer-docs.amazon.com/sp-api/docs/notification-type-values) defines a Featured Offer change as a change of winner or price. [Keepa's product schema](https://keepa.com/api-docs/product-object.html) documents distinct price, shipping and seller history fields; don't join them from mismatched observations or treat missing and non-offer values as actual prices. [TubeText's Amazon output schema](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) lists optional observation fields; it isn't a guarantee of offer identity, price history, or checkout totals. Use only fictional or already-authorized data.
