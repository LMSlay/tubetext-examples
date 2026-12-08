# Check package dimensions before comparing carrier-calculated shopping costs

A product page can show the size and weight of the item without showing the size of the box it ships in. Copying the product measurements into the shipping fields can make a bulky package look cheaper to ship than it is.

For a feed you manage, [Google Merchant Center's shipping dimension guide](https://support.google.com/merchants/answer/6324498) calls for the packaged length, width and height. Supply all three with the same unit. Keep the [product size fields](https://support.google.com/merchants/answer/11018531) separate, and check the package weight too. Under [Google's carrier-calculated rules](https://support.google.com/merchants/answer/7052112), omitting shipping dimensions removes the basis for dimensional calculation, and oversized surcharges are not automatically calculated.

| Synthetic record | What to do |
|---|---|
| Shipping box: 16 × 12 × 8 in | All dimensions use one unit. Verify box weight and carrier settings separately. |
| Shipping box: 16 × 12 in, height blank | Get the actual height; don't substitute item height. |
| Shipping axes: 16 in, 30 cm, 8 in | Normalize all three from the same package into a single supported unit before submitting. |
| Product dimensions: 12 × 8 × 5 in, no shipping fields | Keep the item size, but mark package dimensions unknown. |

The four fixtures check field presence and consistent units only. They don't establish that a package qualifies for a carrier service or calculate a quote. If auditing a public offer with [TubeText's idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper/output-schema), keep displayed shipping separate from any private package measurements or checkout quote. Don't invent a shipping rate from the product description.

Synthetic fixture only. No shopping feed, carrier quote, checkout, or Actor was run.
