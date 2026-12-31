# Check a product-level Google Merchant shipping override before ranking delivered offers

A shipping rate at the product level can make an apparently cheap offer misleading when a minimum order restriction has disappeared from its Merchant Center data. A public comparison is not the same as a seller's actual checkout configuration.

Google's [shipping attribute documentation](https://support.google.com/merchants/answer/6324484?hl=en) explains that a product-level shipping price overrides account-level settings, including the account's minimum order value. If the real minimum still applies, provide a separate item-level [minimum order value](https://support.google.com/merchants/answer/16989009?hl=en). Match its country, service, surface and currency; do not assume the standard service and express service have the same minimum. The [account shipping setup](https://support.google.com/merchants/answer/12577710?hl=en) also explains how multiple applicable shipping options are compared.

## Synthetic single-item comparison

Assume a US destination, USD, an identical item, online purchase, and no taxes. The store's checkout requires a $40 subtotal for A.

| Offer | Item price | Shipping | Minimum for the applicable service | Single-item comparison |
| --- | ---: | ---: | --- | --- |
| A, Standard | $28 | $3 product override | Checkout $40; missing product minimum in feed | Not eligible; $31 is not an orderable total |
| B, Standard | $35 | $4 | No minimum | $39 eligible |
| C, Standard | $32 | $5 | Unknown | $37 displayed; eligibility unknown |
| A, Express | $28 | $12 product override | $60, explicitly associated with Express | Not eligible; do not use the Standard minimum |

For A, explicitly record the actual minimum in the offer data for Standard, for example `minimum_order_value(country:service:surface:price)` with `US:Standard:online:40 USD`, alongside the shipping data with the corresponding service name. Express has its own $60 minimum. Do not add a fictional filler item; if the shopper intentionally orders a $12 accessory that counts toward Standard's minimum, the $40 basket can be eligible and costs $43 if the $3 charge remains valid. It is not a $31 single-item offer.

## Evidence checklist

- Keep one product identifier, seller, condition, currency, destination, delivery service, basket quantity, and observation time.
- Capture the apparent shipping amount and the eligible order subtotal separately. A missing minimum is unknown unless the seller's terms establish that none applies.
- For a seller-owned feed, compare the account default, product-specific override and actual minimum in the same service. Do not carry a restriction from another country or a local-pickup surface into online delivery. If a product-level minimum is necessary, declare it explicitly.
- Separate the cheapest displayed price from the cheapest verified eligible total. Record unknown eligibility outside the verified ranking.
- For seller-owned checkout evidence, compare shipping for the actual destination and basket. Google describes [inaccurate shipping cost remediation](https://support.google.com/merchants/answer/10248678?hl=en); the seller must correct its own configurations before requesting review.
- Keep zero shipping distinct from unknown shipping; an offer with free shipping may still require a minimum spend.

Public offer records such as the [TubeText idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper) offer rows can supply displayed item price, shipping and displayed total for price comparison (see [the offer-level comparison](idealo-compare-price-including-shipping.md)). Those public rows do not establish a merchant's private Google feed, destination-specific checkout behavior or minimum-order configuration. Join any seller-provided evidence separately. See [free-shipping threshold versus minimum order](google-shopping-free-shipping-threshold-vs-minimum-order.md) for the different basket conditions.

All prices, services and configurations above are fictional examples, not a live Merchant Center audit, Actor run, checkout quote or claim of reduced disapprovals.
