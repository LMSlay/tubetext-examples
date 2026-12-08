# Check which shipping services still apply after adding a Merchant Center label

An `oversized` shipping label can make a bulky-item service available without removing standard shipping. When a listing shows unexpectedly cheap delivery, check all services that apply to that particular item and destination.

Google describes [shipping labels](https://support.google.com/merchants/answer/6324504?hl=en) as inclusive. They group items for shipping rules, and other applicable services may still apply. Google also documents a separate [offer-level shipping attribute](https://support.google.com/merchants/answer/6324484?hl=en) for cases where a product needs its own shipping policy. A label by itself isn't that override.

## Walk through one fictional $100 offer

Ignore tax in this example. The merchant has a general $12 standard service and a $28 bulky service for items with the oversized label. Hold the item and currency fixed and change only the services that actually apply.

| Services eligible for this delivery | Lowest eligible shipping | Observed price plus that rate |
| --- | ---: | ---: |
| Standard and bulky | $12 | $112 |
| Bulky only | $28 | $128 |
| No eligible service found in the data | Unknown | Unknown |

For an owned feed, if buyers in the same region can in fact use only the $28 service, verify why the $12 rule still matches. Check product eligibility and destination against the [account shipping settings](https://support.google.com/merchants/answer/12577710?hl=en) before changing individual offers. Validate the published listing and the checkout separately for the exact variant, quantity, and destination. Don't use the absence of a shipping rate as a zero fee.

For a competitor snapshot, keep the observed offer URL, variant, region, time and whether the shipping figure was shown. Do not assume access to the merchant's labels, policy rules or checkout. [TubeText's idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper/output-schema) documents public price and shipping fields when available; it does not read private Merchant Center settings. The arithmetic above was checked on synthetic rows only. No merchant listing, checkout, or Actor was run.
