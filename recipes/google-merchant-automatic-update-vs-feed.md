# A corrected Shopping price does not mean the Merchant Center feed is fixed

I maintain TubeText. The numbers below are synthetic; no merchant account or Actor was used.

[Google Merchant Center](https://support.google.com/merchants/answer/15071338?hl=en) can automatically update price information from a landing page. Google treats this as a limited safeguard, not a replacement for regular product-data updates. It can stop applying updates if the feed and website disagree too often. One Shopping result that looks correct does not tell you what value your connector last submitted, or prove that Google corrected the value automatically.

For one merchant, country and variant, compare three observations before calling a mismatch resolved:

| Where | Example | Keep with the value |
| --- | --- | --- |
| Submitted product data | $89 | Offer ID, last submission and effective region |
| Landing page | $79 | Exact variant, date, visible price and its structured markup |
| Shopping surface | $79 | Surface, destination, time and matching offer evidence |

In this example, repair the $89 product data if it is stale. An observed $79 listing is not evidence that your source feed is correct, and it is not proof of how Google got the price. Check the Merchant Center diagnostic status after the change separately. If only a different size shows $79, or if it requires a membership, the rows are not equivalent. See [public versus member prices](google-shopping-member-vs-public-price.md) and [sale windows](google-merchant-sale-window-timezone.md).

For a separate competitor price check, [TubeText’s idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper) collects public merchant offer snapshots where supported. These are not Google Shopping observations, an authenticated Merchant Center feed, or a checkout validation. Record the destination and currency when comparing them.
