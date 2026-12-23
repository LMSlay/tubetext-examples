# Compare run-of-house and guaranteed room type offers

A low hotel price can be valid without guaranteeing which room category will be assigned. A traveler who requires a private room, two beds or an accessible room should verify those conditions before choosing the cheapest offer.

## Distinguish the promised category from the room assignment

The [Oracle Hospitality run-of-house documentation](https://docs.oracle.com/cd/G26828_01/books/Hospitality/c-About-Run-of-House-Room-Types-nf1013686.html) describes a virtual category whose actual room is allocated from associated available room types at check-in. Properties may define several such categories (for example, standard or deluxe). Assignment at check-in alone does not establish overbooking, downgrade or cancellation. A named room category can also leave the specific physical room number unassigned until arrival. These are different situations.

[Google's Room Bundles documentation](https://developers.google.com/hotels/hotel-prices/dev-guide/room-bundles) separates room metadata from packages, pricing and availability. A property-level lowest price is not necessarily the price of a particular room or rate plan.

The [TubeText Google Hotels output schema](https://apify.com/tubetext/google-hotels-scraper/output-schema) documents property prices, date context and optional `bookingOffers`, including vendor prices and room types. Use permitted records as candidates for comparison, not proof of room assignment or guaranteed bed configuration. Obtain exact terms for a candidate from the seller or hotel before booking.

## Record the actual constraints of a selected rate

Keep property identity, dates, occupancy, currency, total price including mandatory costs, seller and rate identifier if known. Preserve the exact booking offer's room description. Then record:

- Room category fixed, drawn from a specified pool, or unknown.
- Exclusive/private room versus shared room or unknown.
- Bed configuration guaranteed, requested subject to availability, or unknown.
- Any accessibility or bathroom requirement, with confirmation tied to the selected offer rather than the property description.
- Time of verification and booking conditions.

A private room may have an unspecified bed layout; private bathroom and exclusive sleeping space are separate properties. A review of a previous room does not establish what this rate includes today.

## Fictional comparison

Assume all five rows concern the same property, same dates, two guests, USD, total mandatory charges included. The guests require an exclusive room with two guaranteed beds.

| Offer | Total | Room-category commitment | Exclusive room | Two beds | Decision |
| --- | ---: | --- | --- | --- | --- |
| A | $72 | Assigned from an unspecified pool | Unknown | Unknown | Confirm before ranking |
| B | $86 | Named private room | Yes | Request only | Confirm bed guarantee |
| C | $104 | Confirmed private twin room | Yes | Guaranteed | Eligible on known requirements |
| D | $60 | Named dormitory beds | No | Two beds in shared room | Exclude |
| E | $95 | Assigned at arrival within twin-room pool | Yes | Guaranteed in written terms | Eligible on known requirements |

In these invented offers, E is the lowest comparable candidate at $95, not D at $60 or A at $72. E illustrates that assigning the exact room later need not conflict with explicitly guaranteed attributes. If a required attribute is unknown, put that offer in a separate verification queue; do not silently count it as eligible or unavailable.

This is a static decision example, not a live quote, reservation, guarantee of accommodation or Actor test. Only use records you have permission to access and verify actual booking terms before checkout.
