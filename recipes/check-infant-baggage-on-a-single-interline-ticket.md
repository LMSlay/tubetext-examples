# Check infant baggage on a single interline ticket

A public airfare and the baggage allowance attached to a particular passenger's issued ticket are different records. This matters when the first flight is domestic and another airline operates the international connection.

A December 2026 [traveler discussion](https://www.reddit.com/r/westjet/comments/1ype2gw/westjet_charged_me_about_cad_485_for_a_checked/) describes a charge of roughly CAD 485 despite an alleged infant allowance on the itinerary. The traveler reported a denied refund; the ticket, charge and final complaint outcome are not independently verified. A booking reference alone does not settle the question.

## What to record

For an international interline itinerary to or from Canada issued on or after April 1, 2015, the [Canadian Transportation Agency's rule](https://otc-cta.gc.ca/eng/interline-baggage-rules-canada) calls for one baggage policy across the single-ticket itinerary and disclosure on the e-ticket or itinerary receipt. Its [questions and answers](https://otc-cta.gc.ca/eng/interline-baggage-rules-canada-questions-and-answers) list the governing carrier, allowance and charges, dimensions, conditions and restrictions. Do not infer the governing carrier from the longest flight, the first flight's operator or the seller alone.

Build a separate record for each passenger and direction, using the passenger's own relevant issued ticket documents:

| Field | Why it matters |
|---|---|
| Passenger type and ticket scope | Adult, child, or lap infant; confirm the connected legs form a single ticket for that passenger, not merely one booking reference. |
| Applicable baggage-policy carrier | Record the carrier shown on the ticket, including any qualified exceptions. |
| Ordinary checked allowance | Preserve the original piece or weight system, size limits, fare restrictions and currency. |
| Stroller or child seat | Separate special equipment from ordinary checked luggage; do not add its allowance to ordinary bags. |
| Actual charge | Preserve receipt, date, currency, amount and reason, matched to the exact passenger/bag/direction. |
| Status | Confirmed in documents, missing, or inconsistent; missing does not mean zero. |

For example, [Turkish Airlines' infant information](https://www.turkishairlines.com/en-ca/any-questions/infants-and-children/infant-passenger/) distinguishes piece and weight allowances as well as fare-specific exceptions. The published general policy is not proof of what was issued on a particular ticket.

## Synthetic comparison (not a live booking)

Assume three fictional adults-plus-infant itineraries are quoted in CAD at the same time, for the same route, travel dates, cabin and passenger mix. The adult bag and all other costs are held equal for this illustration.

| Option | Public family fare | Infant ordinary checked allowance on issued ticket | Fee evidence for one compliant infant bag | Comparable family total |
|---|---:|---|---|---:|
| A | 1,200 | 1 piece | CAD 0 confirmed | 1,200 |
| B | 1,100 | Not disclosed | Unknown | Unknown |
| C | 1,100 | 0 pieces | CAD 150 confirmed | 1,250 |

A is CAD 50 cheaper than C under those assumptions. B cannot be ranked on bag-inclusive total. A stroller-only entitlement would not prove the ordinary bag is free. A CAD receipt and a USD fee cannot be directly subtracted without a documented currency conversion. An unexpected charge after ticketing should be separately recorded and reconciled against the ticket and receipt; do not label it an entitlement change or guaranteed refund.

## Where public flight data fits

[TubeText Google Flights API](https://apify.com/tubetext/google-flights-scraper) can help compare public fare snapshots, airlines, stops and times. Its optional one-way booking options may show sellers and bag fees. These are useful for candidate selection, not passenger-level ticket issuance or entitlement evidence. The documented passenger input is not a substitute for an infant ticket or a family-specific live checkout quote. Obtain any missing family prices/terms separately from the booking party before comparing.

Keep unknowns explicit, use only authorized ticket and receipt records, and do not publish reservation codes, passenger identities, or payment information. This is a static workflow example, not a booking, live Actor run, or individual legal determination.
