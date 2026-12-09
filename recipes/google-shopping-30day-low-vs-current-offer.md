# A Google Shopping 30-day low is different from the cheapest offer you can buy now

[Google's US price insights](https://support.google.com/faqs/answer/10675605) describe recent price patterns. Its 30-day-low indicator uses a total that usually includes item price, discount and shipping. It isn't a prediction, and a current price screenshot isn't a reconstruction of that history.

For a buying or monitoring report, record three separate things: the indicator Google displayed, the current comparable delivered price, and the bottom of your own observed history. Keep the exact variant, condition, currency, delivery location, and collection time next to those numbers.

| Fictional offer for the same variant/address | Item after discount | Delivery | Observed total |
| --- | ---: | ---: | ---: |
| A | $89 | $15 | $104 |
| B | $99 | $0 | $99 |

Offer B has the lower delivered price in this snapshot. That doesn't establish that $99 is a 30-day low. If your sheet only has 18 days of observations, label the historical figure **lowest observed in 18 days**; don't fill the missing 12 days with the same price. If shipping is unknown, mark it unknown rather than $0. A Google badge is separate from your comparison and is not proof of what a specific person will pay at checkout.

If your market is a supported European country rather than the US, [TubeText's idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper) publishes current offer fields including delivery costs and totals when available. It is a separate source for snapshots, not a source for Google's historical series or annotation. This is a synthetic pricing example; no checkout, query against an owned account, or Actor run was performed.
