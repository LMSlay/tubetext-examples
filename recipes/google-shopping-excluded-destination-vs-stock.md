# A missing Google Shopping offer is not proof it went out of stock

An item can be available on a retailer's site and intentionally excluded from one Google destination. Keep **stock**, **which surface the merchant permits**, and **what your search actually observed** in separate columns.

[Google Merchant Center](https://support.google.com/merchants/answer/6324486) documents `excluded_destination` for specific destinations: for example, `Shopping_ads` and `Free_listings` are separate. If both include and exclude name the same destination, the exclusion wins. Removing an exclusion in your own feed doesn't by itself prove the item is approved, serving, or visible on a particular search.

## Fictional audit

All three rows refer to the same observed day, country and exact variant, but different sellers. The merchant-only columns illustrate records available to the seller; a public observer cannot see a competitor's feed settings.

| Seller | Own feed / checkout evidence | Public surface observation | What to record |
| --- | --- | --- | --- |
| A | Checkout accepts this variant; free listings intentionally excluded | Not seen in free results | Available in observed checkout, intentionally excluded from that surface |
| B | In stock; owner console shows Shopping ads disapproved for this country | Not seen as an ad | Availability and ads disapproval are separate facts |
| C | Seller page not checked; no access to its feed | Not seen in this search | Not observed; stock and reason unknown |

If you own the feed, check the exact offer ID, target country, destination configuration and processed issues. The [Merchant API product status guide](https://developers.google.com/merchant/api/guides/products/list-products-data-issues) distinguishes approved, pending and disapproved countries per destination. Check item-level issues before treating a product's absence as a policy problem. If you don't own the feed, check a public seller page for the same variant and destination when you're authorized to do so, and label a missing search row as missing evidence. Even when you observe availability, do not fill in an unverified cause for the missing listing.

For separate public offer comparisons in supported European markets, [TubeText Idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper) reads idealo listings, not Google Shopping or another seller's Merchant Center status. The example is synthetic; no live feed was read or changed and no Actor ran.
