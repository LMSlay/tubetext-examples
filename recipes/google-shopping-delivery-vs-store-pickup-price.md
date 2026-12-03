# Keep store pickup offers out of a delivered-price comparison

A lower Google Shopping price can be real and still be the wrong comparison. Before marking a competitor as cheaper, check whether the amount refers to a specific store, local pickup, or delivery to the address you selected.

Google documents store-specific inventory landing pages that carry a store code in the URL and display that store’s price and availability. Its Pickup today feature has a pickup timing requirement and can have a pickup charge or order minimum. Neither is evidence that the same price ships to you. [Store-specific landing pages](https://support.google.com/merchants/answer/14617076?hl=en) · [Pickup today](https://support.google.com/merchants/answer/14634281?hl=en)

## One SKU, two different comparisons

Fictional offers for the same model, quantity and condition, before tax. Delivery uses the same destination for both merchants.

| Merchant | Store pickup | Delivery |
| --- | --- | --- |
| A | $79 at Store 12, available Monday | $89 + $10 shipping = $99 |
| B | Not observed | $83 + $5 shipping = $88 |

For pickup on Monday at Store 12, A is an observed option. For delivery, B is **$11 cheaper** on the shown components. Comparing A’s $79 pickup amount with B’s $88 delivery amount would flip the conclusion. “Not observed” for B is not proof that B has no pickup.

- Record the variant, seller, timestamp, channel (pickup or delivery), pickup store or delivery region, availability, and shown charges. Keep public links to the observed offers; don’t include a customer’s full address in shared notes.
- If a retailer link opens with a different store selected, don’t overwrite the first offer with the new price. Reopen the right store or mark the first offer as unverified.
- Keep taxes, unknown shipping, separate pickup fees and checkout-only charges explicit. A blank amount is unknown, not zero. Do not call a price “delivered” without a matching destination and fulfillment option.

TubeText’s [Idealo shipping comparison example](idealo-compare-price-including-shipping.md) covers a separate public-offer workflow. It does not read Google’s local inventory feed or verify a retailer checkout. This recipe uses fictional data; no retailer session, checkout or Actor run was used.
