# Compare an annual subscription quote without carrying over the monthly add-on

Record the **price, currency, and billing period for every line**. A display like “$10/month, billed yearly” is a way to describe an annual price. It doesn't tell you when an optional add-on is billed or what it costs after a plan change.

## A fictional change from monthly to annual

The provider's annual plan is $120 upfront, displayed as $10/month. The monthly plan had a $6/month export add-on. There is also a documented annual export add-on for $60/year.

| Observation | What it establishes |
| --- | --- |
| Annual base plan $120/year | Confirmed base for the new plan |
| $6/month on the old plan | An old monthly add-on, not the new annual price |
| Annual add-on $60/year | Separate eligible price to verify on the new quote |
| New recurring total $180/year | Expected only if both annual prices apply, before tax or other adjustments |

If the proposal says $126/year, check whether the old $6 monthly amount was attached to the yearly schedule. If the add-on really remains monthly and eligible, keep that schedule separate rather than silently moving it onto the annual bill. If there is no confirmed eligible add-on price for the new plan, flag it as unknown; neither multiplying by 12 nor discarding the line proves the price.

[Stripe's Price reference](https://docs.stripe.com/api/prices/object) separates the unit amount and currency from the recurring interval; its [subscription change guidance](https://docs.stripe.com/billing/subscriptions/change-price) distinguishes the existing item from a replacement price. Compare steady-state recurring prices separately from a one-time change invoice, which can include prorations. For public offers, [Google's guidance for eligible prepaid software subscriptions](https://support.google.com/merchants/answer/7169130?hl=en) uses the full prepaid term price, not its monthly display equivalent.

A public price snapshot is useful for comparing the advertised offers. It doesn't reveal a customer's negotiated add-on, invoice, or amount collected. This is a static example; no account, subscription or payment was changed.
