# Do not add the phone plan twice when comparing Google Shopping offers

A phone's advertised upfront amount, monthly device instalment and required service plan are different amounts. For a public comparison, first check which of them the offer already includes. The same field name can mean something different in different markets.

## Match the local rule before adding the numbers

[Google's Merchant Center documentation](https://support.google.com/merchants/answer/7437904) describes how eligible wireless offers can carry a separate `subscription_cost`. Its Australian instructions are different: use `price` for the minimum total including the device down payment, device instalments and wireless plan. Adding the plan again to that total counts it twice.

These examples are invented, use local currencies, and are not competing offers:

| Same-market quote | Fields verified for this example | Correct comparison value |
| --- | --- | --- |
| Canada, service contract and upfront phone only | CAD 100 due upfront, CAD 35/month service for 12 months, no device instalments or other fees in the example | CAD 520 minimum committed amount |
| Australia, disclosed minimum total with the plan included | AUD 720 minimum total, AUD 45/month plan is part of that total | AUD 720, not AUD 1,260 |
| Any market, only a headline monthly amount known | Upfront amount, term or mandatory service cost unknown | Unknown; exclude from a lowest-total ranking |

A phone you can buy outright may have no required contract. Compare like with like: either keep device-only and bundled quotes separate, or compare complete costs over a common time horizon while stating what service is included. Verify destination, offer variant, term, mandatory fees, promotions or credits and pay-in-full terms at the source before deciding. Don't assume a price-discovery export has those fields.

This TubeText-maintained example checks the arithmetic only; it is not a live quote or a checkout. A public merchant-offer tool such as [TubeText idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper) can help shortlist offers in its supported markets, but a snapshot is not a verified service agreement. See also [separating a device instalment from the cash price](google-shopping-installment-vs-pay-in-full.md).
