# On Amazon, “Ships from Amazon” is not “Sold by Amazon”

**Use the seller field to answer who sold the offer. Use the shipper field to answer who fulfills it.** One product page can show offers from multiple sellers, and a third-party seller can use Amazon to fulfill orders. [Amazon's offer display guide](https://sell.amazon.com/blog/buy-box-featured-offer) · [Fulfillment by Amazon](https://sell.amazon.com/fulfillment-by-amazon)

## Same item, same price, different seller

Fictional example for one exact child ASIN, condition, delivery destination and observation time. These are not scraped offers.

| Item price | Sold by | Ships from | Keep if the purchase must be sold by Amazon? |
| --- | --- | --- | --- |
| $24 | Example Gear Shop | Amazon | No |
| $24 | Amazon | Amazon | Yes |
| $23 | Example Gear Shop | Example Gear Shop | No |

An “Amazon-fulfilled” filter keeps two rows. An “Amazon-sold” filter keeps one. A missing seller should be **unknown**, not a match, even if the shipping column says Amazon.

## Watch for changes without mislabeling them

1. Compare snapshots for the same child ASIN, marketplace, item condition and delivery location. Keep the capture time. Separate seller changes from price changes: if the displayed offer goes from Shop A at $24 to Shop B at $24, the seller changed even though the price did not.
2. Confirm both labels are attached to the **same offer** before joining them. Do not copy the seller from the featured offer to another row from “Other sellers.” Keep separate fields for seller and shipper, and preserve the marketplace's original label if an identity cannot be normalized safely.
3. When one party is missing, leave it unknown or open the exact offer for a manual check. Recheck the seller before ordering. Neither label alone proves item authenticity, warranty coverage, a return deadline or the checkout total.

[TubeText Amazon Product Search Scraper](https://apify.com/tubetext/amazon-product-search-scraper) documents seller data in product details. Use that data to shortlist, but do not assume the export also returns a separate shipper field or every competing offer. No Actor run or purchase was performed for this example.
