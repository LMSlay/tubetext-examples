# Distinguish a flight-search seller from the airfare refund merchant

When comparing booking sites, price and refund handling are separate questions. A [recent traveler discussion](https://www.reddit.com/r/TravelProperly/comments/1yov52u/if_the_airline_cancels_does_the_booking_site/) asks who returns the money if an airline cancels a flight before a ticket has even been chosen. No purchase or refund outcome is established.

For scheduled flights to, from or within the US, the [US Department of Transportation refund guidance](https://www.transportation.gov/individuals/aviation-consumer-protection/refunds) distinguishes the entity processing the airfare payment from the airline operating the flight. A search result can identify candidate sellers, but it cannot establish the actual payment processor or the disposition of a refund.

## Record distinct roles

| Stage | Evidence | What it establishes |
| --- | --- | --- |
| Search | Itinerary, observation time, currency, quoted fare, booking seller and channel | A candidate offer, not a completed purchase |
| Booking | Owner-authorized confirmation and airfare receipt | Ticket-specific transaction and booking reference |
| Payment | Owner's statement or payment receipt matched to the airfare transaction | The actual merchant of record, if identifiable |
| Disruption | Airline notice, original and replacement itinerary, traveler response | Facts needed to assess which rules apply |
| Resolution | Merchant or airline confirmation, then actual credit/refund record | A requested or issued refund is not necessarily settled |

The [TubeText Google Flights output schema](https://apify.com/tubetext/google-flights-scraper/output-schema) describes optional `bookingOptions` for the top one-way results, with fields for `seller`, `sellerIsAirline`, `price`, `fareName`, `site` and `checkedBagFees`. The count and error fields can help explain missing seller offers. Missing data is not evidence of an airline-direct purchase. This is public offer research, not access to card records, ticket ownership, disruption notices, refund eligibility or payments.

## After booking, reconcile the transaction

1. Preserve a timestamped offer snapshot only when accessible and permitted. Do not send customers' payment documents, booking references or card data to a public scraper.
2. Match the owner-authorized airfare receipt against the actual charge, using currency, amount, booking date and authorized transaction references. Separate the airfare from independently charged agent fees, bags and other optional services.
3. Identify the merchant that processed the airfare payment, not just a brand on the search results. The [DOT final rule explanation, page 72](https://www.transportation.gov/sites/dot.gov/files/2024-04/Final%20Rule%20Refunds%20and%20Other%20Consumer%20Protections%20(2105-AF04).pdf#page=72) notes that statements can carry both airline and agent names. If the two are ambiguous, the cardholder can verify the actual merchant with the issuer. Do not guess from the descriptor or assign two refunds to one charge.
4. Confirm whether a qualifying cancellation or significant schedule change occurred and whether the traveler accepted transportation or substitute compensation. The [DOT small-business compliance guidance](https://www.transportation.gov/sites/dot.gov/files/2024-12/Refund%20Final%20Rule%20Small%20Business%20Compliance%20Guidance.pdf#page=4) explains the responsibilities of airlines and ticket agents when a refund is due. A traveler who simply chooses not to use a non-refundable ticket on an operating flight should not be treated as an airline-cancellation case. The separate 24-hour booking rule has different conditions and does not automatically apply to OTA sales.
5. Keep a documented routing decision per charge. For airfare, a verified ticket-agent merchant has a different role from an airline merchant; for unprovided or qualifying baggage services, consult the applicable ancillary-service rules. DOT guidance distinguishes those obligations even when an agent collected the fee.
6. Record the confirmed amount and form of any refund independently of the current replacement fare. A newly advertised cheaper fare is not a refund calculation.

## Fictional validation examples

All names and amounts below are invented. Assume the USD airfare was for an applicable US itinerary; examples with cancellations assume the traveler rejected the alternative unless stated otherwise.

| Case | Search record | Payment evidence and event | Evidence-based route |
| --- | --- | --- | --- |
| A | Agency A, $420 | $420 airfare processed by Airline B; carrier cancels | Airline B is the documented airfare merchant |
| B | Agency A, $420 | $420 airfare processed by Agency A; carrier cancels | Agency A is the documented airfare merchant |
| C | Agency A, $420 | Statement lists both names; no verified processor | Unknown; cardholder clarification required |
| D | Airline B, $420 | Airline B processed airfare, Agency A charged a separate $20 fee | Treat $420 airfare and $20 fee as separate transactions; do not automatically add the fee |
| E | Agency A, $420 | Verified agent merchant; traveler accepts replacement flight | Do not assume original fare refund is due under cancellation rules |
| F | Agency A, $420 | Non-refundable fare; flight operates; traveler elects not to travel | No automatic cancellation refund inferred |
| G | Agency A, $420 plus $30 checked bag | Agent processed airfare and bag fee; qualifying unprovided checked bag service | Evaluate bag-fee refund through the applicable carrier rule separately |
| H | No seller options available | No receipt or statement | Unknown; no completed purchase established |

For case D, a later public offer of $350 does not reduce the original $420 ticket transaction to $350. It also does not prove a $70 refund. An eligible and actually issued refund must be established from transaction-specific records. Track statuses such as `eligibility_unconfirmed`, `merchant_unconfirmed`, `requested`, `issued` and `settled` separately.

## Limits

This is a static evidence worksheet, not legal advice, live pricing, payment verification, ticket servicing or a refund guarantee. It applies only to the stated US itinerary context; check current DOT guidance, the specific transaction and applicable jurisdiction. No private ticket, payment or refund records were accessed and no Actor was run.
