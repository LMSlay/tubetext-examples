# Check whether a product page's JSON-LD gives an offer or only a price range

A search result can be blank even when a retailer page contains product markup. For a price comparison, check the selected pack or variant and the kind of price you found before adding a row to your shortlist. [Google's product snippet docs](https://developers.google.com/search/docs/appearance/structured-data/product-snippet) distinguish an individual `Offer` from an `AggregateOffer`, whose `lowPrice` is the low end across offers. Google advises against using aggregate offers to represent product variants.

| Fictional page evidence | What to keep |
| --- | --- |
| Product “Plain oats, 240 g”, matching GTIN; selected `Offer` says BRL 18.90, matches visible price | BRL 18.90 observed offer for this pack; record seller, URL, time and any known conditions |
| Same product; `AggregateOffer` says BRL 14.90–23.90; no individual seller/fulfillment details identified | Price-range context only. Don't rank BRL 14.90 as a verified buyable offer |
| Product “Plain oats, 500 g”; individual `Offer` says BRL 21.90 | Different pack; separate row, not a replacement for the 240 g offer |
| Exact pack but the page withholds the offer until a delivery area or login is supplied | Price unknown in this observation. Do not guess a price or bypass the restriction |

1. Start with the exact GTIN or SKU when available. Confirm brand, variant, net weight and pack count in visible page text. Track the destination and currency separately.
2. Read the `Offer` attached to that product/variant, not the first numeric value in all the page markup. Check currency, price type and visibility. If the visible and structured prices disagree, record the mismatch and leave it out of an automatic cheapest-offer list.
3. Keep item price separate from delivery, tax and eligibility. A markup snapshot can be stale, and a product image or availability label isn't a checkout confirmation.

For supported marketplaces, a TubeText export such as [idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper) can supply observed offer rows within its documented markets. It is not a generic structured-data collector for Brazilian retail sites. The example is illustrative; no product page was parsed, no Actor was run, and no offer was purchased.
