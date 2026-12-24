# Reconcile group airfare holds, deposits and seat release before approving a travel budget

A group's fare quote can expire before the travelers are confirmed. Even a saved quote may not reserve airline inventory. A confirmed block may require money, a minimum number of travelers, and a final list of names before tickets are issued.

## Distinguish the records

- **Public fare observation:** route, flight, dates, currency, cabin, party size and observation time. Not a contracted group offer.
- **Group quote:** carrier/agent, quote ID, applicable itinerary, number of seats, fare/tax/fee components, applicable passenger and fare eligibility, quote expiry, and whether the quote itself holds inventory.
- **Confirmed block:** contract and booking reference, seats actually confirmed, validity, minimum group size and minimum utilization, release or reduction deadline, deposit amount and whether refundable, credited toward fare, or forfeitable.
- **Ticketing:** final payment, authorized passenger list, ticket issuance status and deadline. Keep personal passenger data in the authorized booking system, not in a shared price-research spreadsheet.
- **Settlement:** actual paid fare, separate booking fees, forfeitures, actual deposit applied or refunded, and any repricing or penalties. Do not classify an expected refund as money received.

Keep time zones on each expiry and cutoff. Do not mark a quote as booked, a paid deposit as issued tickets, or a ticketed group as fully settled.

## Fictional example: 15 seats with uncertain attendance

Consider an invented contract, not a real airline quote:

- 15 seats held; $360 total fare per ticket, $150 separate booking fee.
- $750 deposit paid now; it is a refundable security deposit, **not** applied to fare under this hypothetical contract.
- For the confirmed block after the release deadline, at least 12 travelers (80% of 15) must ticket to avoid a shortfall charge. If the group is still at least 10, deduct $50 from the security deposit for each seat missing from the 12-seat threshold. Below 10, group pricing must be renegotiated and the deposit is at risk.
- Final tickets can only be issued after the required details and payment have been accepted.

| Outcome | Ticket fare payable | Security deposit recovered after travel (if realized) | Final modeled expense including $150 fee, assuming recovery |
| --- | ---: | ---: | ---: |
| 15 ticketed | $5,400 | $750 | $5,550 |
| 12 ticketed | $4,320 | $750 | $4,470 |
| 11 ticketed | $3,960 | $700 | $4,160 |
| 9 intending to travel | Unknown | Unknown | Unknown; eligibility failed |

The 11-ticket scenario needs $150 + $750 + $3,960 = $4,860 cash before recovery. Actual net cash outflow becomes $4,160 only after the $700 refund is received. If the actual contract instead credits the original deposit against ticket payment, reduce the remaining amount due once; do not count a second future refund. If any seat reduction is requested before the release deadline, record the airline's accepted revised block and re-evaluate the terms rather than applying the old seat count.

These fictional rules do not apply to every carrier. Ask the contracting seller for the exact terms, including the precedence of the agreement, fee changes, partial utilization, reimbursement, cancellations and name corrections.

## Carrier examples

- [Cathay group agent terms, regional version effective May 21, 2026](https://www.cxagents.com/content/dam/cathay-agents/in/2026/GROUP%20BOOKING%20TERMS%20AND%20CONDITIONS_AE_IN_BH_LK_21052026.pdf), sections 1B/1D: a 96-hour saved offer does not secure inventory; payment and submitted names must be followed by ticketing finalization. Use the actual contract rather than assuming this regional document applies elsewhere.
- [JetBlue group bookings](https://www.jetblue.com/help/group-bookings): submitting a request doesn't reserve seats; the stated deposit, if eligible, reduces the final amount payable, unlike a separately refundable security deposit. Its booking and name deadlines differ by scenario.
- [Delta group travel terms](https://www.delta.com/eu/en/special-circumstances/group-travel): U.S./Canada group terms include minimum size, contract-specific utilization and deposit treatment. Changes can require renegotiation. 
- [Jetstar Australia/New Zealand group terms](https://www.jetstar.com/au/en/flights/group-bookings/australia-and-new-zealand-group-bookings-terms-and-conditions): some released seats can retain deposit value toward payment if minimum group eligibility still holds; exceeding the permitted percentage can forfeit deposit amounts. Check the specific contract and rounding method.
- [American Airlines group travel](https://www.aa.com/web/i18n/customer-service/programs-products/group-meeting-travel.html): group program for ten or more, with specific commitment and ticketing options.

## Use a fare snapshot as a benchmark only

[TubeText Google Flights API](https://apify.com/tubetext/google-flights-scraper) documents route, date, adult count, cabin and currency inputs, returning fare observations. Its [input schema](https://apify.com/tubetext/google-flights-scraper/input-schema) limits adult count to 1–9. A 15-person contract is therefore not an ordinary public search result from this Actor. Don't multiply a single or nine-person price into a guaranteed group cost; don't create fictitious travelers or bookings to qualify for a fare. Keep group quotes, payment and ticket status in the authorized airline or agency workflow. Use public observations only to contextualize the group's independently confirmed quote.

This is a static comparison using invented contract details and arithmetic, not an Actor run, airline quote, reservation, inventory guarantee, or booking recommendation.
