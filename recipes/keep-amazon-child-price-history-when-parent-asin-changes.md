# Keep an Amazon price series when its parent ASIN changes

A parent ASIN groups variations; the [specific child ASIN is the item you can buy](https://affiliate-program.amazon.com/creatorsapi/docs/en-us/api-reference/resources/parent-asin). If a child moves to a different parent page, that alone is not a new product, a price change or an out-of-stock event.

Record the child ASIN and marketplace on every confirmed price observation. Keep the observed parent ASIN and time alongside it, rather than overwriting history with today's parent. Keep seller, condition and currency consistent when tracking a particular offer. If you can only see the parent page, leave the child's price unverified.

| Fictional observation | Selected child | Parent observed | Offer observed | What to record |
| --- | --- | --- | --- | --- |
| Monday | C1 | P1 | $23 | Baseline for C1. |
| Tuesday | C1 not verified | Absent from the observed P1 page | Unknown | Price observation missing; not a delisting or zero. |
| Wednesday | C1 | P2 | $23, same seller and condition | Same child price series; parent differs from Monday. Exact change time unknown. |
| Thursday | C2 | P2 | $19 | Different child. Do not record a $4 cut for C1. |

[Amazon's GetVariations documentation](https://affiliate-program.amazon.com/creatorsapi/docs/en-us/api-reference/operations/get-variations) lists the variation group's minimum separately from the prices on individual offers. A new group's lower minimum is not a new price for the original child.

[TubeText's Amazon Product Search Scraper](https://apify.com/tubetext/amazon-product-search-scraper) documents a detail lookup by ASIN or product link. Check that the observed listing matches the requested child before using its quote. This example does not assert the Actor returns parent membership or that it can identify who changed it. No live lookup was run for this example.
