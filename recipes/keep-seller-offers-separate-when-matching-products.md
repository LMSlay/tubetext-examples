# Keep seller offers separate when matching products

Two listings can describe the same model without offering the same size, condition, stock or final price. [Neo #581](https://github.com/r-scheele/Neo/issues/581) asks to group only supported matches while keeping each seller offer independently usable.

## Match the product, then compare the offers

1. Keep three levels: the product or family, the exact variant, and the seller offer. Record the identifiers you actually observed. A similar title or photo is a shortlist signal, not proof of identity. [GS1's GTIN guidance](https://support.gs1.org/support/solutions/articles/43000734071-how-many-gs1-gtins-do-i-need-for-my-products-) notes that size or colour variants need their own GTIN; a conflicting verified variant identifier should not be silently overridden.
2. For each seller offer, keep the link, seller, claimed condition and stock, price and currency, observed time, and any known expiry. An older snapshot is historical evidence, not stock available now. A product-level headline is not a variant quote.
3. If a link turns out to be mismatched, detach that offer and preserve the others. Keep the reason and evidence for the correction; don't rewrite their timestamps or prices.

| Fictional evidence | Result |
| --- | --- |
| Same verified variant, two sellers, different currencies | One variant, two offers. Don't rank currencies by amount alone. |
| Same title, different verified size identifiers | Keep separate variants. |
| Similar listing, no reliable variant evidence | Leave unmatched or label for review. |
| One association corrected after review | Detach only the affected offer. |

A [TubeText sourcing example](https://github.com/LMSlay/tubetext-examples/blob/main/n8n/sourcing-price-table-taobao-aliexpress-tiktokshop.json) illustrates keeping source links and native currencies. It is a starting point for a shortlist, not an identity resolver or checkout verification. These are static examples, not live stock or pricing tests.
