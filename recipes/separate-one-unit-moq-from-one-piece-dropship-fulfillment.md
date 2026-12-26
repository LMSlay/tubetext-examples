# One-unit minimum order is not one-piece dropshipping

A [December 2026 sourcing discussion](https://www.reddit.com/r/dropshipping/comments/1ytpqwa/i_checked_15_products_on_1688_for_onepiece/) reports a buyer screening 30 products and examining 15 in more detail. Only one had clear public listing evidence of individual-order dispatch; two had partial variant or bundle evidence, and twelve were unverified. No orders had been placed. This is a small self-reported sample, not a marketplace-wide acceptance rate.

A listing that permits buying a single unit is useful for purchasing samples. It does not establish that the supplier will ship individual orders to your customers on an ongoing basis.

## Keep the procurement questions separate

- **Product identity:** exact variant, specification, pack size and included components.
- **Minimum order:** per product, option, case, or overall order. Ask whether single units are available at the quoted rate.
- **Fulfilment service:** whether that exact variant or complete bundle can be dispatched individually to the intended destination, under your agreed seller/channel arrangement.
- **Delivery terms:** unit price, packaging, transport, handling, tracking, dispatch timing, returns and applicable taxes/duties.
- **Proof:** listing claim, written confirmation, representative delivered order, and recurring performance are different levels of evidence.

The [Alibaba.com sourcing guide](https://seller.alibaba.com/businessblogs/best-product-sourcing-platforms-by-business-model-px002dtj0) distinguishes individual-order fulfilment from stock purchasing and recommends testing the actual process. Its [wholesale guide](https://seller.alibaba.com/businessblogs/how-to-buy-wholesale-and-in-bulk-online-for-your-business-px002dtip) separates order minimum, case pack, quantity-price tier and timing. These are Alibaba.com guides, not a verification of a 1688 seller or a universal promise of terms.

## Synthetic supplier comparison

All products, prices and outcomes below are fictional. The chosen offer is a two-piece bundle. Currency CNY. Do not assume a price per piece is a price per bundle.

| Candidate | Listing offer | Evidence for selected bundle | Fulfilment state |
|---|---|---|---|
| A | 6 per piece, MOQ 1 | No individual-order confirmation | Unknown |
| B | 10 per two-piece bundle, MOQ 1 | Only one component shown as eligible | Partial, not confirmed for bundle |
| C | 14 per complete bundle | Written agreement for exact bundle and destination | Agreement, delivery not tested |
| D | 12 per bundle | Supplier explicitly declined individual dispatch | Not supported |

A and B are not verified fulfilment routes. C has a stronger agreement but is not proven until a representative fulfilment is accepted. D is explicit negative evidence, not the same as A.

For C, suppose customer revenue is 30, purchase 14, shipping 5, packaging 1, payment cost 1, estimated returns allowance 1 and other variable costs 2. The **modelled contribution** is:

30 - 14 - 5 - 1 - 1 - 1 - 2 = 6.

If an additional forwarding leg costs 5, contribution drops to 1. If the combined fulfilment cost is not confirmed, don't report 6 or 1 as actual profit. Include policy-compliant duties, applicable taxes, acquisition cost, and other real costs before computing a business's net profit. Reserve cash and actual return/refund losses separately from speculative estimates.

A quote at 6 for one piece would not make a two-piece bundle cost 6. Even 12 for two pieces is only an estimate until the supplier confirms both the pack and the applicable one-order price.

## A pre-listing review sheet

Use one row per exact supplier/variant/pack/destination combination. Preserve:

`source`, `source_item_id`, `variant`, `pack_units`, `observed_at`, `quoted_quantity`, `quoted_unit_basis`, `moq_scope`, `dropship_evidence`, `written_quote_reference`, `destination`, `shipping_and_fees`, `return_terms`, `delivery_test_status`.

Never promote a row from unknown to confirmed because the MOQ is one, because a sibling variant has a fulfilment tag, or because a similar listing has attractive pricing. If the seller changes a selected variant or pack, validate the new scope. Preserve authorized quote evidence privately, never expose customer addresses in public examples.

## Where product research fits

[TubeText Taobao & Tmall Scraper](https://apify.com/tubetext/taobao-tmall-scraper) documents product search by Chinese or English keyword, item links, shop, displayed CNY prices and optional seller scores, with coverage status. [AliExpress Search Scraper](https://apify.com/tubetext/aliexpress-search-scraper) documents keyword search, displayed price and other listing fields. These products do **not** establish 1688 access, negotiated one-piece fulfilment terms, exact variant stock, or delivered orders. They can help screen their own supported, authorized sources, not replace a supplier agreement. Only collect and reuse data you have permission to use; [AliExpress terms](https://terms.alicdn.com/legal-agreement/terms/suit_bu1_aliexpress/suit_bu1_aliexpress202204182115_66077.html) restrict systematic collection/commercial exploitation without permission.

Choose a sourcing workflow based on the verified fulfilment model and complete delivered cost, not a low displayed unit price.

*TubeText Labs — static workflow illustration; no live sourcing, supplier messages, commercial scraping, or Actor run.*
