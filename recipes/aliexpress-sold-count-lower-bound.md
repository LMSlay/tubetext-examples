# Compare AliExpress sold labels without inventing daily orders

[TubeText AliExpress Search Scraper](https://apify.com/tubetext/aliexpress-search-scraper/output-schema) exports both `soldText`, the displayed text, and `soldCount`, the parsed lower bound. Use the number to shortlist listings, but keep the original text when exporting or tracking changes.

| Fictional snapshot | `soldText` | `soldCount` | What you can say |
| --- | --- | ---: | --- |
| Monday | 10,000+ sold | 10000 | The listing showed a lower bound of 10,000. |
| Tuesday | 10,000+ sold | 10000 | The displayed lower bound did not change; sales may still have occurred. |
| Wednesday | 20,000+ sold | 20000 | The visible lower bound rose; that does not verify 10,000 new orders. |

Match on `productId`, keep the market and search settings consistent, and record when each label was observed. Treat a blank count or absent product as missing evidence rather than zero sales. The rank also depends on the query and sorting; it is not a platform-wide rank.

If comparing prices at the same time, preserve `priceText`, currency, ship-to market and any new-shopper flag. The search schema describes `price` as the lowest variant's displayed sale price. Check the exact option and checkout terms separately before using the figure as sourcing cost.

This example is fictional; no Actor was run. For usage charges, see the [current event table](https://apify.com/tubetext/aliexpress-search-scraper/pricing).
