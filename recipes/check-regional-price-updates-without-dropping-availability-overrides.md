# Check regional price updates without dropping availability overrides

An online product can have a national price and availability, plus regional overrides. A retailer updating a price should not accidentally erase the regional stock rule.

Google's [Merchant API update guide](https://developers.google.com/merchant/api/guides/inventories/update-regional-inventory) states that `regionalInventories.insert` replaces the complete regional inventory resource; it is not a price-only patch. The [regional setup guide](https://support.google.com/merchants/answer/16786149) describes the national fallback and regional records, the `region_id` parameter used on the landing page, and separate regional price and availability overrides. These are for online offers, distinct from store pickup inventory.

## A fictional acceptance fixture

For the same merchant and exact online product, take the following verified configuration. The national offer uses a realistic USD 120 price and is unavailable; the merchant only serves two configured online regions.

| Context | Price | Availability |
| --- | ---: | --- |
| National offer | $120 | Out of stock |
| Region A override | $100 | In stock |
| Region B override | $120 | In stock |

If the desired change is Region A's price from $100 to $95, preserve the in-stock override and all other fields of that current record. Region B and the national offer should remain untouched. If a price-only replacement drops Region A's availability override, the national unavailable rule can apply again. This is a potential effect of the documented replacement semantics, not a report of a live failure.

| Fictional readback | Assessment |
| --- | --- |
| Region A $95 / in stock; B unchanged | Expected |
| Region A $95 / availability no longer overridden; national out of stock | Scope loss; reconcile before claiming the price update succeeded |
| Region B $95 instead; A still $100 | Wrong regional target |
| Same regional prices visible, but only an unqualified national checkout was checked | Regional landing-page consistency unverified |
| A has no complete current record | Unknown; don't invent a missing stock or price rule |

## Read back the correct context

- For your own authorized feed, match merchant account, exact offer product identity, region ID and intended update window. Fetch the complete current regional record before proposing a replacement; preserve intentional absent fields as well as existing overrides. Avoid overwriting intervening changes, and stop if readback is incomplete.
- Check both the no-region landing page and the exact region-tagged landing page. A region must be reflected by both the visible price/availability and any corresponding page markup. Google's guide says the region ID should not be replaced by browser cookies, past visits or IP inference.
- The [regional inventory creation guide](https://developers.google.com/merchant/api/guides/inventories/add-regional-inventory) allows up to 30 minutes for updated inventory to appear in product data. A successful request does not establish what every shopper sees immediately.
- Keep price, availability, actual observation time and region context separate. Unknown does not mean sold out. Don't claim stock counts, orders or delivery from just a public price.

The [TubeText idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper) is an optional public offer discovery source in its supported markets, not Google Merchant Center, a regional inventory feed API, a seller's private orders, or a guaranteed checkout. Use authorized seller records to verify the actual update. This guide builds on [matching store-specific local stock](google-merchant-local-inventory-product-store-key.md) without treating local stores and national regions as the same keys.

TubeText Labs maintains the linked Actor. All rows are fictional; no merchant account, API write, prices, inventory, product or Actor was changed.
