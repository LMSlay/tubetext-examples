# How to compare sale prices without mixing product variants

A product page may advertise a low price, a coupon or a sale deadline. If the page contains multiple sizes, colors, sellers or offers, the lowest number on the page is not necessarily the discounted price of the variant you are monitoring.

## Why this matters

On December 25, 2026, [WooCommerce issue #72679](https://github.com/woocommerce/woocommerce/issues/72679) reported three confirmed structured-data problems involving variant promotions: missing regular-price information and incorrect expiration, the ordinary price of a cheaper variant being reported as a sale, and a local expiration date being shifted by UTC formatting. [PR #72680](https://github.com/woocommerce/woocommerce/pull/72680) proposes changes but was still open when checked. Its description also notes that when several variants have the same minimum sale price, the selected expiration is still taken from the first one.

Google's [product variant guidelines](https://developers.google.com/search/docs/appearance/structured-data/product-variants) call for distinguishable variant identities and URLs that preselect the variant with its correct details. Its [product snippet reference](https://developers.google.com/search/docs/appearance/structured-data/product-snippet) describes aggregated offers as a different concept from a family of variants. A group-level price range is not enough to identify a specific sale.

These sources describe a particular bug and search markup guidance. They do not prove another shop or marketplace exhibits the same behavior.

## Fictional offer comparison

All offers below are from the same illustrative US seller, in USD, and observed at the same time. The regular reference price, active price, and expiry are independently recorded where known.

| Variant | Regular reference | Active price | Promotion status | Local expiration |
| --- | ---: | ---: | --- | --- |
| Red / Small | 24 | 24 | No verified sale | — |
| Red / Large | 60 | 45 | Verified sale | 2027-02-14 |
| Blue / Large | 75 | 45 | Verified sale | 2027-02-20 |
| Green / Large | unknown | 39 | Unknown | unknown |

The cheapest displayed item is Red / Small at $24. The cheapest **verified sale price** is $45, shared by two variants with different reference prices and end dates. Red / Large is 25% below its own $60 reference; Blue / Large is 40% below its own $75 reference. Do not pair $24 with $75 to claim a discount of 68%. Do not infer a percentage for Green / Large from the $39 price alone. The known sale expiry for one large variant does not apply to another.

For an explicitly verified discount, calculate `100 * (reference_price - active_price) / reference_price` only with a positive reference price and same variant, seller, currency and offer terms. A page's stated list price is not proof that the item sold at that price in the past.

## The expiration clock

If a merchant explicitly states a local cutoff of February 14, 2027 at 23:59:59 in New York, that instant is February 15 at 04:59:59 UTC. A local end date of February 14 should not be relabeled February 15 for shoppers. Keep the original timezone, local date and exact cutoff if known. A date by itself does not specify a precise cutoff; don't invent one.

If the selected variant's markup, visible amount, seller or expiry disagree, preserve both observations and suppress a verified-sale notification until the terms are independently confirmed. A missing expiry is not proof of an expired sale, just as a missing reference price is not evidence of zero discount.

## Use it in a product monitoring workflow

1. Record marketplace, currency, seller, exact variant identifier, URL, observed time and result coverage.
2. Preserve the source and scope of each amount: visible page, structured markup, list price, coupon, and conditional or membership prices. Do not apply an unverified coupon to the price.
3. Compare the same variant and offer over time, not the first result in a changing list.
4. Verify a price decline or promotion against the exact item and terms. Keep expired, conflicting and unknown offers separate from confirmed alerts. Check checkout conditions independently before using prices for a purchase decision.

The [TubeText Amazon Product Search Scraper](https://apify.com/tubetext/amazon-product-search-scraper) documents product lookup by ASIN or search and public price, list-price and coupon fields; supported details may add seller and availability. The [Taobao & Tmall Scraper](https://apify.com/tubetext/taobao-tmall-scraper) documents product prices, promotion prices and shop information plus coverage summaries. Use these as candidate observations only. Neither tool is a WooCommerce structured-data validator, guarantees all variant or promotional terms, supplies private merchant price history, or confirms final checkout price. Check the current [Amazon pricing](https://apify.com/tubetext/amazon-product-search-scraper/pricing) and [Taobao pricing](https://apify.com/tubetext/taobao-tmall-scraper/pricing) before executing calls; usage and optional detail charges can apply. Use permitted sources only.

This is a static guide with invented prices. No live WooCommerce store, checkout, Actor or promotion was tested.
