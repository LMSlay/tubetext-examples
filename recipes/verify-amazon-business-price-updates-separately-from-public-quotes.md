# Verify Amazon Business price updates separately from public quotes

A competitor price export can help you decide what to charge. It cannot verify that your own Business offer update reached the intended buyer.

## Separate the three observations

| Observation | Key | What it tells you |
|---|---|---|
| Public product snapshot | marketplace + ASIN + observation time | What a public page displayed |
| Authorized seller configuration readback | seller + seller SKU + marketplace + audience + currency | What the seller's listing records currently report |
| Fresh buyer quote | marketplace + exact offer/SKU + buyer audience + quantity + currency + time | What the eligible buyer was quoted at that quantity |

Keep the feed submission and its asynchronous processing report as additional evidence. An accepted request is not itself confirmation of a changed buyer-visible price.

Amazon's [purchasable offer documentation](https://developer-docs.amazon/sp-api/docs/manage-purchasable-offer) identifies offer configuration by marketplace, currency and audience. In [SP-API issue #5390](https://github.com/amzn/selling-partner-api-models/issues/5390), a seller reported discrepancies after submitting business-price changes. An Amazon engineer clarified that the percentage discount for a B2B offer uses that offer's base price, not the consumer price. This is an example of a verification problem; it is not evidence of a TubeText failure.

## Static example (invented values)

Suppose the US public price is $150. Your intended B2B base is $125, with 12% off for six or more eligible units. The Business target at six units is $110/unit ($660 before any other applicable charges), not $132.

| Case | Seller configuration readback | Eligible six-unit quote | Classification |
|---|---|---|---|
| A | USD 125, 6+ 12% | USD 110/unit | Confirmed for this observation |
| B | USD 120, 6+ 12% | USD 105.60/unit | Configuration does not match target |
| C | USD 125, 6+ 12% | Not checked | Buyer quote unknown |
| D | USD 125, 6+ 12% | USD 125/unit | Quote does not match target; investigate |
| E | Not checked | Public page USD 150 | No seller or Business verification |

Do not automatically update prices or retry a feed from this classification. Check processing details, audience eligibility, quantity, currency, marketplace, seller SKU and observation time; a missing quote is not a zero price. Even a matching quote is point-in-time evidence, not proof every eligible buyer sees it.

## Where TubeText fits

[Amazon Product Search Scraper](https://apify.com/tubetext/amazon-product-search-scraper) provides a public product discovery and price benchmark using keyword, link or ASIN input. Its [public output schema](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) lists price, currency, ASIN, marketplace and optional details such as seller; it does not document seller-account price update verification or account-specific Business tier quotes. Keep the other two checks in separate, appropriately authorized workflows. Do not send seller credentials or private account exports to a public scraper.

This is a static interpretation example, not an executed Actor, seller API test, or actual price change.