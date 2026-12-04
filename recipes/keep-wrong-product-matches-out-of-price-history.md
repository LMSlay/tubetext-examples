# Keep wrong product matches out of a price history

If a price chart suddenly drops after a product-title match, check the pack before calling it a discount. A €3.80 listing for 500 g and a €2.20 listing for 250 g are different items, even if the names match. In this fictional example the smaller pack is also more expensive per kilogram (€8.80 vs €7.60).

| Observation | Evidence | What to do |
| --- | --- | --- |
| 09:00, €3.80 | Retailer A, SKU 41, 500 g | Keep in the 500 g series |
| 10:00, €2.20 | Retailer A, SKU 78, 250 g | Remove from the 500 g series and record why |
| 11:00, €3.10 | Retailer A, SKU 92, pack size missing | Hold for review rather than filling the chart |
| Next day, €2.05 | Retailer A, SKU 78, 250 g | Keep out even if the matching job finds it again |

1. Keep the original listing URL, retailer, SKU or GTIN where supplied, pack size and count, currency, and observation time. If there are contradictory identifiers or sizes, verify the listing before using the row. [GS1's GTIN standard](https://ref.gs1.org/standards/gtin-management/#page=12) distinguishes changes to declared net content from a change in price.
2. If a mapping is wrong, reject **that retailer listing's mapping to the tracked variant**. Do not blacklist the retailer or erase legitimate offers. Save the rejection independently of the price so a rerun doesn't quietly relink it.
3. Rebuild the chart and its min/max alerts from observations that still have an approved mapping. Correct a bad price point without removing the source record you need to audit the fix. If the retailer reuses a SKU or changes the pack, review the identity again before accepting it.
4. Keep observed online offers separate from receipts. A chart made from product listings does not prove what anybody paid or what was available at checkout.

For an existing [TubeText idealo export](https://apify.com/tubetext/idealo-price-scraper), this is a downstream check for snapshots you already have, not an Actor feature. Keep the offer evidence, and leave missing identifiers or pack sizes unconfirmed rather than assuming the scraper supplies them. See also [matching the exact variant across markets](idealo-compare-exact-variant-across-markets.md). No retailer or Actor was queried to produce the fictional prices above.
