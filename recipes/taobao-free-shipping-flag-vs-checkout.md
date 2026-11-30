# Shortlist Taobao products with a free-shipping label

Use the [Taobao & Tmall Product Scraper](https://apify.com/tubetext/taobao-tmall-scraper/input-schema) when you need products whose public listing explicitly says free shipping. Use checkout to confirm what a particular address and item option would actually cost.

- Turn on `freeShippingOnly` for a strict shortlist. The [Actor notes](https://apify.com/tubetext/taobao-tmall-scraper) say that only `freeShipping: true` passes; false and unknown are excluded. An empty shortlist does not prove there are no eligible products outside the retrieved sample.
- If the goal is to compare offers, leave the filter off and keep three states in the export: free-shipping label shown, not marked free, and unknown. The [output schema](https://apify.com/tubetext/taobao-tmall-scraper/output-schema) allows a null flag. Never convert null into a zero shipping cost.
- Save the product ID, URL and displayed price separately from any checkout quote. The product-page and listing prices are separate fields, neither guarantees the price for a particular SKU or delivery address. If the order is going to a forwarder, check both delivery legs.

Fictional example: Product A lists ¥28 and shows a free-shipping label. Product B lists ¥25 and has no shipping information. A passes a strict shortlist; B's total is still unknown. A's actual delivery to your destination still needs confirmation.

No Actor was run for this example. Check the [current Pricing tab](https://apify.com/tubetext/taobao-tmall-scraper/pricing) before collecting data.
