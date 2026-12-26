# Compare marketplace offers without confusing a discount with seller authorization

A marketplace offer might appear cheaper than the brand's own store, or more expensive after a coupon, yet still be a different purchase. Compare the exact item, delivered cost, seller, warranty and return path separately. Retail price matching is a third, independent decision.

This is a fictional checklist, not a live price comparison, warranty ruling or recommendation to buy from any merchant.

## 1. Identify the identical offer

Record the brand, manufacturer model number, memory/storage configuration, color, condition, included accessories or protection plan, seller of record, shipping destination/currency, observation time and source. A title or photo is not a reliable SKU identifier.

A search result is a candidate, not a checkout quote. [TubeText AliExpress Search](https://apify.com/tubetext/aliexpress-search-scraper) describes keyword search rows with advertised prices, country/currency selection and visible offer signals. It is not a checkout service, seller-authentication service, verified warranty database or guarantee of a specific variant's stock. [AliExpress Terms §3.2](https://terms.alicdn.com/legal-agreement/terms/suit_bu1_aliexpress/suit_bu1_aliexpress202204182115_66077.html) restrict systematic collection and commercial exploitation without written permission. Use only data you are authorized to access and reuse. This example requires no collection or Actor run.

## 2. Compare checkout and delivered cost

Check the same variant and destination at each authorized seller's checkout. Record which price includes shipping, taxes, import/handling charges, optional protection and the actual applied coupon. Do not subtract a coupon twice. Distinguish taxes already collected from unknown charges on delivery. A delivery estimate is not a commitment unless independently confirmed.

For example, [AYN's shipping policy](https://www.ayntec.com/policies/shipping-policy) says listed product prices exclude shipping, remote-area charges and taxes; its [return policy](https://www.ayntec.com/policies/refund-policy) sets return conditions. Neither policy alone proves warranty coverage for a specific marketplace seller. Check the current policy for your country rather than relying on a historical threshold or forum advice.

Fictional amounts, USD, same requested new 512 GB device and color:

| Candidate | Checkout display | Additional delivery/import charges | Seller and warranty evidence | Decision |
| --- | ---: | --- | --- | --- |
| Brand direct | 520 (including shipping) | Unknown | Direct seller, protection plan confirmed | Cannot rank final cost until additional charges resolved |
| Marketplace offer | 545 after a 45 coupon | Unknown | Seller authority and protection-plan inclusion unknown | Hold equivalence and final cost |
| Local retailer | 560 including taxes | 0 confirmed | Actual seller, exact configuration and protection plan confirmed | Comparable if other conditions verified |

The marketplace display is $25 higher than direct; it is not necessarily $25 more expensive when delivered. If direct has an independently verified additional $40 and the marketplace has none, direct costs $560 and marketplace costs $545. That $15 difference still does not make them equivalent while seller identity and protection are unresolved. If the coupon is not applied, the fictional marketplace checkout would instead be $590 before any extra charges. Never fill an unknown charge with zero.

## 3. Verify the seller separately

Use the manufacturer's official site or authorized retailer list for the exact country and channel. Verify the seller's legal identity and store identifier, not just an “official” name or star rating. Obtain written terms covering warranty, proof of purchase, where repairs and returns go, who pays return shipping and whether a bundled plan applies. If facts are missing, mark them unknown. A marketplace return window, a payment dispute mechanism and a manufacturer warranty are distinct.

## 4. Price matching is not the same as comparing delivered cost

For the US example, [Best Buy's official Price Match Guarantee](https://www.bestbuy.com/site/help-topics/price-match-guarantee/pcmcat290300050002.c?id=pcmcat290300050002) requires an eligible competitor, matching new brand/model/color, immediate availability and an eligible public pre-tax price. Third-party marketplace items, coupons, certain bundles, delivery and other excluded offers do not qualify. Check both actual sellers and current policy; do not assume a brand's own store or marketplace is qualified merely because the retailer sells a product.

In our fictional table, the $545 coupon offer cannot be treated as an approved match. The $520 direct checkout includes shipping and may not even be the eligible product-only price. A match is not confirmed until the retailer verifies the actual qualifying offer. No matched price is assumed.

## Acceptance checklist

Exact SKU and condition, same destination and currency, final checkout from each seller, independently documented remaining charges, separately verified seller/warranty/return terms and distinct price-match decision. If proof is missing, retain separate states instead of publishing a “best deal.” Recheck changed prices or terms before purchase. No Actor was run, no price match was requested, no merchant contacted and no purchase made.
