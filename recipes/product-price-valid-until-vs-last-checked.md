# Tell a product card's price expiration from its last checked date

A product card can show “€39 as of Dec 1” without promising the item still costs €39. Keep **when you saw the price** separate from **when the seller says it expires**. [Schema.org defines `priceValidUntil`](https://schema.org/priceValidUntil) as the date after which an offer's price is no longer available. It isn't a timestamp for when your card fetched the page. A future date doesn't prove the price is still available for your buyer or that the item is in stock.

Assume a fictional merchant card was checked at 12:00 UTC on Dec 1, and a reader opens it on Dec 4:

| Price evidence | Card treatment |
| --- | --- |
| €39 observed Dec 1; `priceValidUntil` Dec 3 | Don't display €39 as current. Show “Check current price” and link to the seller. |
| €39 observed Dec 1; `priceValidUntil` Dec 31 | If the card's own refresh window has elapsed, show “Last seen €39 on Dec 1” or refresh. Dec 31 doesn't extend your cache window. |
| €39 observed Dec 1; no expiration published | Expiration unknown. Apply the same freshness rule; don't assume the price is permanent. |

1. Match the selected SKU or variant, seller, and currency before showing even a historical price. Save the merchant URL and an observed timestamp with the price.
2. Keep the seller's expiration date in a separate field. Preserve the date as supplied; don't invent a UTC cutoff when the seller hasn't specified one. On the stated date itself, verify with the merchant if an exact cutoff matters.
3. Use your display policy to decide when to refresh or switch to “Check current price.” Don't roll the observed timestamp forward on a failed refresh. Keep shipping, delivery, and stock separate from the advertised item price.

See [Google's product markup guidance](https://developers.google.com/search/docs/appearance/structured-data/product-snippet) for the structured-data field and [the companion guide](product-jsonld-offer-vs-aggregate-price.md) for distinguishing one offer from an aggregate price range. For supported idealo markets, the [TubeText idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper) can provide observed public seller offers. It isn't a generic product-link parser, and this guide does not assume it returns the seller's expiration field. The examples are synthetic; no Actor was run and no checkout price was verified.
