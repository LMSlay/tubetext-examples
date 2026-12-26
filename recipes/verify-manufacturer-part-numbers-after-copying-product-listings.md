# Verify manufacturer part numbers after copying product listings

Duplicating a product page is convenient when onboarding another color, capacity or configuration. But duplicating the content is not the same as establishing the new item's identity.

## A real example of an identity problem

On December 25, 2026, [WooCommerce issue #72676](https://github.com/woocommerce/woocommerce/issues/72676) reported that copying products could retain the manufacturer's part number (MPN), even though the global identifier was cleared. The reporter encountered it after moving manufacturer codes into WooCommerce's core MPN field. [Draft PR #72677](https://github.com/woocommerce/woocommerce/pull/72677) proposes clearing the copied MPN on products and variations. It was not a released fix when checked.

Google Merchant Center's [MPN guidance](https://support.google.com/merchants/answer/6324482?hl=en-GB) says to use the manufacturer-assigned number and distinguish variants. Some variants, for instance certain clothing sizes, legitimately share an MPN, so requiring a different part number for every row is not correct either. Google's [unique product identifier guidance](https://support.google.com/merchants/answer/160161?hl=en) recommends finding the exact identifier on the packaging or from the manufacturer; don't approximate a missing identifier. Its guidance also has special cases for the manufacturer or private-label seller, bundles and multipacks.

The WooCommerce report is an observed issue in that environment, not evidence that every copied listing has an incorrect MPN.

## A fictional example

Suppose a merchant imports a copy of a portable lamp listing. The following IDs are invented, not identifiers of actual goods.

| Listing | Merchant SKU | Brand | Variant | Observed MPN | Manufacturer evidence | Result |
| --- | --- | --- | --- | --- | --- | --- |
| Original | SKU-41 | ExampleCo | 10W | EX-L10 | EX-L10 | Verified |
| Copy A | SKU-42 | ExampleCo | 20W | EX-L10 | EX-L20 | Conflict |
| Copy B | SKU-43 | ExampleCo | 30W | EX-L10 | Unknown | Unverified |
| Copy C | SKU-44 | OtherCo | 10W | EX-L10 | EX-L10 | Verified for OtherCo only |

Copy A inherited the old identifier. It should not be matched to the 10W model or included in its price history. Copy B's value isn't independently established; hold the identity decision. Copy C illustrates why matching the MPN string without the manufacturer or brand can give a false match. A separately verified common MPN for two clothing sizes may be valid, but the two sizes still need their own variant identity.

An internal SKU identifies a merchant's item within its own catalog. A marketplace listing ID, such as an ASIN, identifies an item on that marketplace. An MPN describes a manufacturer part, and a GTIN identifies a trade item under its assigned code. These fields serve different purposes. Do not fill a missing manufacturer code with a seller's SKU, marketplace ID or a sibling's code merely to make the field nonempty.

## Identity audit before merging or exporting

1. Save the original and copied listing IDs, merchant or seller scope, source URL, observed time, brand, condition, package quantity, and exact variant attributes.
2. Keep separate fields for observed MPN, independent manufacturer evidence and review status. Retain the original supplied value even if judged unsafe for export.
3. Check the exact variant against packaging or the manufacturer's authoritative product record. For copied products, review all copied variants as well as the parent.
4. Use `verified`, `conflict` or `unknown`; do not silently replace one identifier with another. Prevent an automatic join on conflicted or unverified identifiers. If a merchant works under the documented private-label/manufacturer exception, record that scope explicitly.
5. Recheck the marketplace, offer, condition, pack and variant before comparing prices or applying any catalog changes. Keep the original row and its identifier history.

## Where public product research fits

[TubeText Amazon Product Search Scraper](https://apify.com/tubetext/amazon-product-search-scraper) offers public listing samples by keywords, product links or ASINs, with optional product specifications and brand information where available. [Taobao & Tmall Scraper](https://apify.com/tubetext/taobao-tmall-scraper) provides public product/price observations and shop information. These can help discover candidate products for manual identity review, but neither guarantees manufacturer MPN/GTIN availability or accuracy, verifies private merchant catalog records, repairs WooCommerce feeds, or asserts that matching names or images identify the same trade item.

Check current [Amazon pricing](https://apify.com/tubetext/amazon-product-search-scraper/pricing) and [Taobao pricing](https://apify.com/tubetext/taobao-tmall-scraper/pricing) before a run. Usage and detail fees may apply. Use only permitted data sources. This static example has no live merchant feed, product change, Actor execution or paid verification.
