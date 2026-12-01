# Check a Google Shopping sale window before flagging a price mismatch

A Google Shopping snapshot and a product-page snapshot can show different prices because you collected them on opposite sides of the sale window. Compare the **same variant, storefront, currency and timestamp** before calling either result wrong.

For your own feed, check `price`, `sale_price`, and `sale_price_effective_date` separately. [Google's sale window reference](https://support.google.com/merchants/answer/6324460?hl=en) says to include the time and offset; without a time zone it uses UTC. [Google's sale price requirements](https://support.google.com/merchants/answer/6324471?hl=en) require the submitted sale price to match the landing page and checkout. Whether a discount badge appears is a separate question.

## Worked example

Synthetic store: standard price **$60**, sale **$45**, scheduled from **09:00 to 18:00 New York time on December 4, 2026**.

- The intended start is **14:00 UTC**, not 09:00 UTC.
- A feed date-time of `2026-12-04T09:00` without the offset would mean a start five hours earlier than intended. Specify `2026-12-04T09:00-0500/2026-12-04T18:00-0500` for the feed's date range.
- A 13:55 UTC product-page observation of $60 and a 14:05 UTC observation of $45 can both be consistent with the intended schedule. That example doesn't establish when Google fetched, processed or displayed the change.

For a public competitor, you cannot confirm their private feed window from two prices. Keep each observation's UTC time, displayed amount, URL, variant and market. If the mismatch persists in near-simultaneous checks, look for buy-box, delivery, membership and variant differences rather than rewriting prior observations. [TubeText's idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper) can supply public merchant offer snapshots on supported markets, not a Google Merchant Center feed or proof that an offer was purchasable. No live snapshot or Actor run was used here.
