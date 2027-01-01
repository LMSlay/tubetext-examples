# Compare Google Shopping return methods by cash refund and net cost

Two offers can advertise the same return window but have different consequences if you need to return the product. A refund, an exchange and store credit are not interchangeable. And a return-shipping charge deducted from the refund must not be deducted again as an out-of-pocket expense.

[Google Merchant Center's offer-level returns specification](https://support.google.com/merchants/answer/17081382?hl=en) distinguishes country, item condition, window, return method, outcome, shipping fee and its payment mechanism. It also distinguishes fixed restocking fees from percentage fees; submit only one of those two forms. The specification permits multiple offer-level overrides, so do not flatten methods or countries into a single undifferentiated return row.

## Compare the exact product and return route

The following is a fictional, complete example. Each row covers the same eligible unopened item, same country and currency, within the confirmed return window. Assume no tax, the merchant does not refund the original $5 delivery cost, and there are no other charges. The restocking percentage in C is applied to the $90 item price by assumption. The item has been returned and the fictional outcome processed.

| Offer and method | Item price | Initial delivery | Return shipping | Restocking | Outcome |
| --- | ---: | ---: | --- | ---: | --- |
| A, mail | $100 | $5 | $8 deducted from refund | $6 | Cash refund |
| A, store | $100 | $5 | $0 | $6 | Cash refund |
| B, mail | $100 | $5 | $8 paid separately | $6 | Cash refund |
| C, store | $90 | $5 | $0 | 10% ($9) | Store credit |

| Route | Initial cash paid | Additional return cash paid | Cash received | Store credit received | Net cash cost of return |
| --- | ---: | ---: | ---: | ---: | ---: |
| A, mail | $105 | $0 | $86 | $0 | $19 |
| A, store | $105 | $0 | $94 | $0 | $11 |
| B, mail | $105 | $8 | $94 | $0 | $19 |
| C, store | $95 | $0 | $0 | $81 | $95 |

**Net cash cost = initial cash + later cash paid − cash actually refunded.**

A mail and B mail have equal net cash cost despite different headline refund amounts. Deducting A's $8 return postage a second time would incorrectly report $27 instead of $19. A's store route costs less in this fixture, before any travel cost. C initially looks $10 cheaper, yet its return delivers $81 in restricted credit rather than cash; it is not a $14 cash loss. If you deliberately value the credit at 100% or 50%, the corresponding modeled economic costs are $14 or $54.50, but neither changes the actual cash flow. If an exchange is chosen, retain that outcome separately rather than assigning a cash refund.

Return eligibility is not proof of a realized refund. Before the return occurs, label these figures conditional estimates. If any amount or the refund destination is unknown, leave the exact recovery unknown instead of treating it as zero or cash.

## Preserve the return fields with the offer

For a comparison export, keep item ID, variant, seller, country, observation timestamp, purchase price, original delivery charge and the exact return-policy link. Separately capture the applicable condition, time window, method, outcome, return fee, who pays it, and fixed **or** percentage restocking fee. When more than one method is offered, maintain one row per route. Public listing data does not verify a completed return or a bank refund.

Use the [exact-offer return policy checklist](google-shopping-return-policy-vs-store-default.md) first if the offer's terms are unclear. Then compare cash and non-cash recovery separately. If you operate the feed, [Google's return policy setup guidance](https://support.google.com/merchants/answer/14011730?hl=en) explains account-level defaults and exceptions; the public policy must correspond to the feed. A retail snapshot is not access to a merchant's account or proof of statutory rights.

This worksheet is an educational comparison using fictional prices. No purchase, refund, live Actor run, or Merchant Center edit has taken place.
