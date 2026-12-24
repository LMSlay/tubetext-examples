# Reconcile agency-ticket repricing with servicing fees and travel credits

A fare drop after a ticket is issued is not automatically a refund opportunity. If the booking was made through a travel agency or credit-card travel portal, the organization able to exchange the ticket may differ from the one showing the new fare. Even a changeable ticket can have an additional service charge, and a residual credit may be restricted or forfeited.

## 1. Identify the current servicing channel

- Locate the original seller, ticketing airline and booking reference in the authorized confirmation. The airline's and travel portal's confirmation codes may differ.
- Confirm the ticketed fare, passenger count, flights, coupon status, payment method, change rules and any applicable waiver. A new public fare may not be available for the existing ticket.
- Request an exact *preview* through an authorized servicing channel. Separate the fare adjustment, airline change penalty, any agency or airline handling fee, ancillary changes and the form of residual value.
- Do not cancel or reissue while the replacement offer, applicable rules or servicing authority is uncertain.

For example, [American's optional fees](https://www.aa.com/web/i18n/customer-service/support/optional-service-fees.html?anchorevent=false&from=footer) show a $50 Reservations assistance charge for certain voluntary changes originally booked externally. Its [ticket FAQ](https://www.aa.com/web/i18n/customer-service/faqs/reservations-tickets-faqs.html?locale=en_US) separately describes no extra handling charge if an eligible agency reservation is changed online at aa.com; later servicing then stays with American. This does not mean every agency ticket is changeable online or that the fare difference or other fees are waived. [American's agency ticketing guidance](https://saleslink.aa.com/en-US/resources/html/ticketing-information.html) describes handling and ticket reissue/exchange subject to the fare's rules.

A [December 20, 2026 customer discussion](https://www.reddit.com/r/americanairlines/comments/1ypo4fb/rebookprice_drop_policy_advice/) illustrates the distinction: the traveler reported a Main Cabin ticket purchased via a card portal, with an airline quote of $50 per passenger for assistance, greater than the potential savings. The thread did not verify a completed exchange, fee payment or refund.

## 2. Separate cash and credit

The [Capital One Travel credit guide](https://www.capitalone.com/help-center/capital-one-travel/how-to-use-your-travel-credits/) distinguishes its own portal credit from airline-issued credit held for a specific booking/passenger. Depending on the applicable terms, the portal credit can retain a balance while an airline credit may be usable for only one new ticket. [Its flight-change guide](https://www.capitalone.com/help-center/capital-one-travel/change-your-flight/) also describes when a carrier handles changes and warns that a second change request through another channel can incur additional fees. [Chase's booking guidance](https://www.chase.com/personal/credit-cards/education/basics/how-to-cancel-a-chase-travel-booking) similarly emphasizes the actual ticket and provider rules.

Record credit issuer, type, currency, passenger restrictions, redemption channel, expiration, ability to retain a balance, and actual issued or posted status. AA's [travel credit terms](https://www.aa.com/pubcontent/en_US/customer-service/payment-options/travel-credit.html) distinguish Trip Credit, Flight Credit and vouchers. None of these is necessarily cash returned. Preserve the original form of payment: points or credit returned to their respective balances are not a cash deposit.

## 3. Illustrative worksheet

For a confirmed change preview, keep two columns:

- Cash effect = promised cash refund minus new cash charges/fees.
- Conditional credit face value = new residual credit actually quoted, held apart from cash and valued only if its use is confirmed. Nominal combined effect is not actual cash savings.

The table uses invented fares and hypothetical servicing terms in USD, assuming the same itinerary and no hidden ancillary costs. It is not a quote or an actual booking.

| Scenario | Old / public new total | Cash refund in preview | New usable credit face value in preview | Extra fee | Cash effect | Nominal combined effect |
|---|---:|---:|---:|---:|---:|---:|
| Fee exceeds proposed credit | 395 / 361 | 0 | 34 | 50 | -50 | -16 |
| Two passengers, $50 handling each | 1000 / 820 | 0 | 180 | 100 | -100 | 80 |
| Cash adjustment | 600 / 500 | 100 | 0 | 30 | 70 | 70 |
| Single-use credit residual forfeited | 600 / 400 | 0 | 0 | 0 | 0 | 0 |
| Quote or credit restrictions unknown | 600 / 400 | unknown | unknown | unknown | unknown | unknown |
| Exchange unavailable | 600 / 400 | — | — | — | not actionable | not actionable |

Even a positive nominal amount can be a poor outcome when a credit cannot be used before expiry or additional fare conditions change. If the actual exchange is not permitted, a public quote gap is only a research signal. Keep proposed and completed amounts separate and verify issued credit or posted cash with authorized records.

## 4. Where public fare data fits

[TubeText Google Flights API](https://apify.com/tubetext/google-flights-scraper/output-schema) documents public route/date fare snapshots, flight details and related summary/calendar outputs; it is not a booking service. Use public price data to prioritize which existing itineraries warrant a quote, not to determine an agency's service rights or prove a refund. Review actual itinerary and fare terms with the original authorized seller or permitted carrier before changing anything.

This example is a static reconciliation method. No traveler accounts, ticket or credit numbers, payment data, private records, actual ticket changes or paid Actor runs were used.
