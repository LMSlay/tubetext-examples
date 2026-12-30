# Compare Hilton fifth-night points with the same cash stay

A fifth-night award is not a generic 20% discount on an arbitrary cash rate or on an average nightly points quote. Compare the same property, room and five-night itinerary before deciding whether to use points.

## Establish the award quote separately

Hilton's current [Honors terms](https://www.hilton.com/en/hilton-honors/terms/) and [benefit FAQ](https://www.hilton.com/en/help-center/hilton-honors-benefits/redeem-a-fifth-night-free/) specify eligibility for elite members: a consecutive standard-room reward stay paid entirely in points at one participating property. The applicable fifth, tenth, fifteenth and twentieth nights carry zero points, up to four complimentary nights per stay. Other nights retain their applicable charge. Paid stays, Points & Money offers and excluded promotional packages do not qualify. Confirm the actual award quote and eligibility; do not infer availability from a cash listing.

For reward stays paid completely in points, Hilton's terms waive resort fees at participating hotels that charge them; local taxes, extra-person charges, optional extras and cancellation penalties may remain. An early checkout before the fifth night forfeits that benefit. A shorter stay is a different quote.

## A synthetic five-night example

One standard room, two adults, USD, identical dates and comparable cancellation conditions. These are invented numbers, not Hilton offers.

| Night | Separate illustrative standard room points | Applicable charged points in an eligible award |
|---|---:|---:|
| 1 | 40,000 | 40,000 |
| 2 | 50,000 | 50,000 |
| 3 | 60,000 | 60,000 |
| 4 | 70,000 | 70,000 |
| 5 | 80,000 | 0 |
| Total | 300,000 | 220,000 |

The fifth night is 80,000 in this fixture, so the discount is 26.67% of the undiscounted points sum, not 20%. A split itinerary or premium reward cannot reuse this arithmetic without a fresh eligible quote.

Suppose the comparable public cash stay is $950 inclusive of known resort fees and taxes. Suppose the confirmed eligible award has $50 of additional cash charges. Then the cash avoided is $900. At an assumed points opportunity cost of 0.4 US cents (= $0.004) per point, the award's modeled economic cost is $930; the modeled advantage is $20, before any difference in points earned, extras or cancellation terms. Break-even is $900 / 220,000 = approximately 0.409 US cents per point. If those other terms differ, reassess the comparison rather than label one option cheapest. An unknown cash charge is unknown, not zero.

## Collect the cash side

[TubeText Google Hotels Scraper](https://apify.com/tubetext/google-hotels-scraper) documents `locations`, `checkInDate`, `checkOutDate`, `adults`, `currency` and optional `includeBookingOffers` in its [input schema](https://apify.com/tubetext/google-hotels-scraper/input-schema). Record the displayed stay total, tax/fee flag, hotel identifier and seller from the [output schema](https://apify.com/tubetext/google-hotels-scraper/output-schema). Inspect the specific room and rate term at the seller, and compare the same dates and occupancy. A public quote does not prove standard-room reward availability, private member tier, points balance, a fee waiver at checkout or an actual booked rate. Optional booking-offer extraction has a separate billing event.

Keep the cash and award observations in separate records: property identifier; dates; room type; occupants; currency; quoted cash total/fee basis; award eligibility, point total and cash supplement verified by the member; cancellation deadline; captured time. Do not pool different dates or room types. Do not substitute individual daily price snapshots for a confirmed whole-stay booking.

This is a static decision worksheet. No Actor run, booking, loyalty-account access or live award inventory was tested. 
