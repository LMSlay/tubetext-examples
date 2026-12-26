# Check a cart-only bundle discount against a Google Shopping feed

A video may advertise a three-item bundle at 20% off. But if the product page shows the undiscounted total and the bundle app applies the discount only in the cart, the sale amount in a Merchant Center feed may disagree with the landing page.

## Reconcile the same offer, not just the cheapest number

1. Identify the precise feed item, variant or retailer-defined bundle, quantity, target market, currency and sale window. Capture the landing URL and observation timestamps.
2. From your own authorized Merchant Center data, capture `price`, any active `sale_price` and its effective period. The [sale price documentation](https://support.google.com/merchants/answer/6324471?hl=en) describes when a sale price is appropriate, the base-price field, displayed prices and checkout consistency. A discount that is only available to some buyers needs separate review, not a blanket discounted price.
3. Compare the current price in the returned landing-page HTML and applicable structured data with the feed, then check the customer-visible offer and the same bundle in the cart and checkout. [Google's price mismatch guidance](https://support.google.com/merchants/answer/12159029?hl=en) describes how crawling and structured data affect mismatch checks, including client-side changes after page load. Match the currency, taxes/fees under the applicable market rules and offer scope before comparing.
4. [Shopify Cart Transform](https://shopify.dev/docs/api/functions/latest/cart-transform) can change the cart's presentation and prices. It does not itself prove that the same offer's landing page and its structured data already reflect a discount. Google's [bundle attribute](https://support.google.com/merchants/answer/6324449) applies to the relevant merchant-created bundle with a main product; it is not a replacement for price consistency and does not apply automatically to every set, multipack or manufacturer-defined bundle.

## Worked example (invented)

Three components have listed prices of USD 25, 20 and 15. A genuine 20% reduction on the whole USD 60 basket gives USD 48. These observations are illustrative, not actual feed data or Google approvals.

| Scenario | Feed's active amount | Initial HTML / structured current price | Same bundle in cart and checkout | Interpretation |
|---|---:|---:|---:|---|
| Discount only in cart | 48 | 60 / 60 | 48 | Mismatch |
| Visible discount, stale structured data | 48 | 48 / 60 | 48 | Mismatch |
| Consistent sale | 48 | 48 / 48 | 48 | Price-consistent for this snapshot only |
| Other variant selected | 48 | 48 / 48 | 48 | Not comparable until identity is verified |
| Discount restricted to members | 48 | 48 / 48 | 48 for members | Eligibility mismatch if fed as universally available |
| Missing checkout evidence | 48 | 48 / 48 | Unknown | Incomplete |

In a real sale, keep the legitimate original USD 60 and active USD 48 price fields where required and match their effective dates. If the discounted offer cannot be presented consistently to the intended customer, correct the feed/offer using the applicable platform guidance; don't merely change the number, hide discrepancies or assume a bundle flag resolves them. A consistent snapshot is not a promise of Merchant Center approval or of a particular campaign result.

## Where TubeText fits

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) can structure public creative observations for research. Its [public output schema](https://apify.com/tubetext/video-ad-analyzer/output-schema) lists optional creative IDs, ad source, video URL, `offer`, `products`, `claims` and `ctaText`. Retain the source and confirm the exact visible claim rather than treating AI output as a verified price. The Actor cannot validate a merchant's private feed, cart transform, live checkout, eligibility, or campaign approval. Use authorized feed and website evidence separately. See live pricing; Actor Start and fetching fees can apply even when analysis fails.

Static example only. No store, advertisement, Merchant Center account, purchase or live Actor was accessed for this example.
