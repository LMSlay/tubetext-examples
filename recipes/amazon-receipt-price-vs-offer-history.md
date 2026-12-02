# Reconcile an Amazon order price with a saved public offer

An Amazon price graph and a receipt answer different questions. [Amazon's reference-pricing help](https://digprjsurvey.amazon.com/csad/help/node/GQ6B6RH72AX8D2TD) distinguishes comparisons against Featured Offer history from other reference prices. A receipt documents a particular purchase, not all eligible offers at that moment.

| Fictional evidence for the same child ASIN | Amount |
| --- | ---: |
| Public offer observed at 15:00 | $24 |
| Receipt item subtotal before discounts | $24 |
| Promotion allocated to that line | −$5 |
| Receipt line after discount, before tax or shipping | $19 |

There is no $5 disagreement in this fixture: the offer and the pre-discount receipt agree, and the customer paid a lower line amount because of the promotion. If the pre-discount amounts differ, compare marketplace, seller, condition, variant, quantity and timestamps. If the order was between snapshots, mark the matching public price unknown, not unchanged. Do not allocate an order-wide promotion to a product without line-level evidence or a labeled allocation rule.

In a shared sheet, keep public observations and authorized receipt figures in separate tables. Record current item price, receipt discount, shipping and tax as distinct fields. Omit buyer names, addresses, payment details and order identifiers. A limited sample cannot establish a historical minimum or a tracker sampling policy.

The [TubeText Amazon Product Search Actor output](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) documents a current product price, not order or promotion-redemption records. Use it for observed offers only; [metered usage pricing](https://apify.com/tubetext/amazon-product-search-scraper/pricing) applies. TubeText Labs maintains the Actor. Fictional example; no real invoice or run.
