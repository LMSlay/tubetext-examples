# Compare airfare hold deposits with nonrefundable option fees

A flight-price search, a paid reservation hold and an issued ticket are three different states. If you need a day or two to decide, compare what happens to the hold payment both when you complete the purchase and when you let it expire.

## Two different airline arrangements

- [British Airways hold terms](https://www.britishairways.com/content/en/us/flights/hold-your-flight-price): eligible flights can be held for up to 72 hours. When all held fares are paid in full in time, the fee is returned separately to the original payment method within 21 days under the published terms. An unused hold normally forfeits the fee. The detailed terms also distinguish fixed fare/carrier charges from third-party taxes at final payment; check the actual final amount rather than promising that every charge is immutable.
- [Air France Time to Think terms](https://wwws.airfrance.us/information/legal/edito-time-to-think): the option has a stated validity period, is not a ticket, and its charge is additional to the fare and taxes rather than deductible from them. The published terms specify no refund of the option fee. Eligibility, the actual fee and deadline depend on the selected booking.

Always use the carrier's offered conditions for the exact route, party, fare, dates and booking market. Not all fares qualify.

## Compare the two payment paths

Illustrative amounts, in USD, for two adults on otherwise comparable trips. These are fictional quotes, not current carrier prices. Assume the listed ticket amounts remain unchanged, online completion is before the hold deadline, and there are no other fees.

| Offer | Ticket total | Hold payment | Outcome if completed | Outcome if expired unused |
| --- | ---: | ---: | ---: | ---: |
| A: refundable upon completion | 600 | 20 | 600 net, 620 temporarily paid | 20 lost |
| B: nonrefundable extra charge | 590 | 40 | 630 net | 40 lost |
| C: search quote only | 580 | unknown | unknown until purchase | no hold evidenced |

A requires more temporary cash than its eventual net cost. B appears cheaper before the extra charge, but costs $30 more when completed. C cannot be ranked as an available held price. A refund expected in the future is not the same as cash already returned. The outcome of other cancellation or refund scenarios depends on the purchased terms, not this example.

## Use with flight search data

[TubeText Google Flights](https://apify.com/tubetext/google-flights-scraper/output-schema) documents public fare observations and optional booking options for a limited number of one-way results. Keep the current quote separate from the airline's actual hold offer, fee, confirmation, expiration and payment evidence. The schema does not document a hold or ticket-issuance function. This guide is static; no airfare was held, purchased or queried using the Actor.
