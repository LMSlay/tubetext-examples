# Compare Google Shopping member prices separately from public prices

A price can be visible in Shopping even though you must join a program to get it. Before alerting that a merchant is cheaper, check whether the visible number is the public price, a public sale, or a price for a specific membership tier.

[Google Merchant Center's member-pricing guide](https://support.google.com/merchants/answer/16465657) distinguishes the public price and sale-price fields from member prices in the loyalty program data. It also says Google can show immediately accessible membership offers to nonmembers, including paid memberships. Seeing the price while signed out does not by itself establish that a shopper can pay it without joining.

## Worked example

Compare the same model, condition and pack size in the same market. In this fictional snapshot, all amounts are USD before shipping and tax:

| Seller | Public price | Member price | Eligibility |
| --- | ---: | ---: | --- |
| A | $100 | $80 | $30 membership required; buyer is not a member |
| B | $95 | Not observed | No membership required for the public price |

A screenshot of $80 does not make A the cheaper public offer. For an eligible existing member, A is $80 before other costs. For a one-off purchase where a nonmember must pay the entire $30 fee, A is $110, so B is $15 cheaper. If the fee isn't known, leave the new-member total unknown instead of treating the fee as zero.

## Keep separate fields in your export

Store the offer ID or variant, seller, observation time, currency and region, then record public price, public sale, member price, tier or eligibility notes, and shipping separately. An unlabeled price should not be copied into both price fields. Compare the checkout shown for the intended buyer, when authorized, before treating a conditional discount as a delivered quote.

For other price differences, see [checking a sale window](google-merchant-sale-window-timezone.md) and [normalizing pack sizes and unit prices](google-shopping-normalize-volume-price.md). This checklist works on saved listings and does not assume that any exporter recognizes all loyalty tiers. Static example only, no Actor run or purchase.
