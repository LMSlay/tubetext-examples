# Compare Taobao sourcing prices without mixing coupon eligibility

A Taobao search card can surface a useful candidate, but the promotion displayed on the card is not necessarily the amount a repeat buyer will pay for the required size and quantity. Keep a public price observation and a verified purchase quote in separate columns.

[Taobao's first-order allowance terms](https://terms.alicdn.com/legal-agreement/terms/suit_bu1_taobao/suit_bu1_taobao202101191414_30302.html) distinguish different first-order scopes, including store, brand and category. [Alibaba's historical 11.11 announcement](https://www.alibabagroup.com/zh-HK/document-1784016094848090112) separately described cross-store thresholds and 88VIP offers. These are examples of conditions, not offers assumed available today.

| Save in the row | Why |
| --- | --- |
| Product ID, shop and observation time; keep search card and detail-page values separate | Changing which page supplied the number is not a price drop. |
| Exact model, size, pack quantity and currency, if verified | A product ID doesn't identify the selected combination or prove the same unit basis. |
| Promotion text: first order, store or platform threshold, membership and validity | If eligibility is unknown or conditional, exclude the amount from the repeat-order shortlist until checked. |
| Verified selected-item subtotal or order-level total, clearly labeled | A basket discount is not a per-item reduction. Use the item's actual allocation if shown; otherwise keep it at order level. Include delivery and extras in a separate landed cost estimate, not in the advertised item price. |

## Fictional decision

A card says ¥49. One carton of the required variant is ¥69 before shipping, and the ¥49 requires a one-time ¥20 allowance. A comparable carton from another seller is ¥60. For recurring sourcing, compare ¥69 to ¥60 before delivery, provided the exact quantity and variant match. Keep ¥49 as a conditional first-order observation. If a basket instead gets ¥20 off for reaching a threshold, don't subtract ¥20 from every carton. Record the whole-basket reduction or the actual item allocation, not both.

[TubeText's Taobao/Tmall output schema](https://apify.com/tubetext/taobao-tmall-scraper/output-schema) documents separate nullable listing and product-page prices and promo prices. They are useful for screening, but do not establish the selected SKU, coupon eligibility or final payable amount. The example is static and fictional; no Actor run, cart, or purchase was used.
