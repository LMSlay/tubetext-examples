# A Google Shopping feed can expire while checkout still works

When a seasonal offer disappears from Google Shopping, distinguish **the merchant feed record**, **whether the exact variant can be purchased**, and **whether a particular search saw the offer**. One of those can change without the others.

[Merchant Center's expiration-date documentation](https://support.google.com/merchants/answer/6324499) says feed items generally expire 30 days after the last refresh. An explicit `expiration_date` can end the record sooner. Google can refresh validated items from the site, and items added directly in Merchant Center don't use the ordinary expiration rule. Use the processed status rather than inferring the last refresh from the date on your local file. An explicit expiry has a time-zone context and may take several hours to take effect.

## Fictional check

Assume this is one country, one store and the exact variant in each row. The processed feed status is visible only to the owner.

| Offer | Merchant and storefront evidence | What to record |
| --- | --- | --- |
| A | Explicit expiry passed; processed status shows Expired; checkout accepts the exact variant | Feed expired; observed purchasable |
| B | No explicit expiry; more than 30 days since the last confirmed refresh; processed status shows Expired; exact checkout not checked | Feed expired; stock unknown |
| C | Current feed record; seller page says the exact variant is sold out | Record observed out of stock; not a feed-expiry diagnosis |
| D | No row in one public search; competitor's feed and checkout not checked | Not observed; both cause and stock unknown |

[Merchant Center's visibility guide](https://support.google.com/merchants/answer/12488713) gives owners the status and issue checks. First match item ID, destination and market, then confirm the processed record and exact variant at checkout. If a seasonal offer was supposed to end, don't remove its expiry merely to restore traffic. For an unintended feed lapse, check the refresh job and verify the status after the next valid refresh; don't claim a restock or a restored search placement from a successful upload alone.

For a separate public price comparison in a supported market, [TubeText Idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper) reads idealo listings. It does not expose Google's merchant feed or stock history. This is a synthetic diagnostic example; no live feed was accessed, no settings changed and no Actor ran.
