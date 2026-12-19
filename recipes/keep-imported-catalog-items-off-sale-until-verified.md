# Keep imported catalog items off sale until the offer is verified

A catalog row can be useful for finding products even when it cannot support an order. In [Open Mercato issue #11573](https://github.com/open-mercato/open-mercato/issues/11573), a proposed PrestaShop import describes products that can remain active after import even if the source item is not orderable or has a zero price. “Active in the destination” and “sellable at the source” are different fields.

| Imported example | Keep for research? | Publish as orderable? |
| --- | --- | --- |
| Active row, source orderability unknown | Yes, label unknown | No |
| Active row, source item explicitly non-orderable | Yes, label unavailable | No |
| Source displays zero; offer terms are not verified | Yes, keep observed zero distinct from a missing price | No |
| Product page shows stock but the selected variant is not confirmed | Yes, record product-level evidence | No |
| Correct source variant, eligible offer, price and currency verified | Yes | Eligible for a separate publication decision, not an automatic publish |

Keep the original product and variant identifiers, currency, price basis, observation time and source URL. Do not silently turn null into zero or treat a listing, coupon, or page price as a selected-variant quote. Preserve publication state separately from evidence. If a previously verified source becomes unconfirmed, flag it for review rather than reusing the old data as current.

[TubeText Taobao & Tmall Scraper](https://apify.com/tubetext/taobao-tmall-scraper) supplies public sourcing data for a shortlist. Its documentation distinguishes listing and detail prices and does not guarantee verified SKU price or stock. This static example does not sync a private store, run an Actor, or establish that an imported item can be purchased.
