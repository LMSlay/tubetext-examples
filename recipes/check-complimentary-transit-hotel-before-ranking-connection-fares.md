# Check complimentary transit hotel eligibility before ranking connection fares

A long layover is not the same as a confirmed free hotel. A flight comparison that assumes a carrier will pay for accommodation can rank the wrong itinerary.

## Separate the flight result from the hotel entitlement

For example, [Emirates Dubai Connect terms](https://www.emirates.com/us/english/before-you-fly/dubai-international-airport/dubai-connect/terms-and-conditions/) currently describe connections from 6 through 26 hours for the listed cabins, but also require the shortest available connection for the relevant journey. Economy and Premium Economy fare conditions refer to base fare plus carrier-imposed fuel surcharge, not the total amount displayed by a metasearch tool. Ticketing, operating-carrier, entry and accommodation availability conditions also apply. A deliberately longer connection isn't automatically eligible.

Check the [Dubai Connect booking page](https://www.emirates.com/us/english/before-you-fly/dubai-international-airport/dubai-connect/) and verify the actual request deadline, as the main text and a footnote differ. Do not leave confirmation until the departure day.

[Qatar Airways' transit accommodation page](https://www.qatarairways.com/en/help/transit-accommodation.html/) distinguishes paid accommodation from eligible complimentary accommodation, and says costs above a transit voucher's value are payable separately. Its program also has checked-baggage conditions; an itinerary requiring a stopover rather than transit accommodation can need ticket reissue. Do not apply Emirates' duration or fare rules to Qatar.

## Keep these evidence fields

1. Same origin/destination, exact segments, local dates, passenger count, operating carrier and booked fare. Record the full airfare and currency.
2. Transfer airport and actual connection length. Record shorter *available* options for that booking, not merely a theoretical schedule or the shortest row in a truncated search.
3. Carrier-side eligibility and ticket conditions, including required entry authorization and applicable passenger/fare restrictions. Record if the hotel request is pending, approved, declined or unknown.
4. Separate the confirmed covered services from paid room, transfer, meal or add-on costs. A voucher with a spending limit does not mean every hotel choice is free. Keep the fallback quote and its time.

## Fictional comparison (one traveler, USD)

| Option | Airfare | Layover situation | Hotel-related additional cost | Comparable illustrative total |
| --- | ---: | --- | ---: | ---: |
| A | $500 | 10 hours, shorter 4-hour connection available; no carrier accommodation | $100 verified room/transfer | $600 |
| B | $550 | 8 hours, shortest available for its itinerary; all requirements met and hotel/transfer confirmed | $0 | $550 |
| C | $490 | 8 hours; shorter availability and accommodation approval unknown | Unknown | Unknown |
| D | $560 | 9 hours; ticketed economy fare components below applicable minimum | $100 verified room/transfer | $660 |
| E | $520 | Eligible transit voucher of $120, selected covered-category accommodation costs $160 | $40 confirmed excess | $560 |

B costs $50 more in airfare than A but $50 less after verified accommodation. C has the lowest displayed fare, yet cannot be ranked as a fully priced overnight transfer without a confirmed room benefit or fallback cost. For a provisional budget, C plus a separate $100 fallback estimate is $590, not a quote or guaranteed cost. D's displayed total does not settle its eligible fare calculation; a passenger must verify the specific ticket breakdown with the carrier. E's voucher is not cash returned to the traveler.

## Where a flight data export helps

The [TubeText Google Flights output schema](https://apify.com/tubetext/google-flights-scraper/output-schema) documents party-level `price`, `currency`, `airlines`, flight numbers, `layovers` and `legs`. It can help shortlist flight observations for comparison. It does not document carrier-side hotel eligibility, voucher balances, visa approvals, terminal compatibility, exhaustive availability or an issued booking. Obtain those confirmations from the airline or authorized booking evidence, not a guessed value derived from layover duration alone. See also [checking the multi-city stopover fare](verify-multi-city-stopover-fare-before-counting-savings.md).

All amounts and itinerary scenarios are synthetic examples, not live offers, eligibility decisions, bookings or Actor tests. Always use current carrier terms for the actual traveler.
