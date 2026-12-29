# Check a hotel rate's advance booking window before calling it sold out

A public price calendar can lose an offer as check-in approaches, even when the hotel still has rooms. Another offer may only appear inside a defined booking window. A cheaper room price from yesterday is not necessarily a rate a traveller can buy today.

## The restrictions are different

Google's [availability documentation](https://developers.google.com/hotels/hotel-prices/dev-guide/ari-availability-message) describes rules on the hotel, date, room type and rate plan. Several conditions may apply at once. Its [ARI field reference](https://developers.google.com/hotels/hotel-prices/xml-reference/ari-avail) distinguishes minimum and maximum advance booking offsets, in the property's local time, from length-of-stay rules. The booking offset concerns **when a reservation can be made**; length of stay concerns **how many nights are booked**.

A separate [transaction reference](https://developers.google.com/hotels/hotel-prices/xml-reference/transaction-messages) also distinguishes a booking-window restriction from no vacancy, a price issue or a price that was not fetched. Those provider-side reasons are not automatically visible in a public search result.

## Static example: two rates at the same property

Suppose a hotel has two rate plans for the same room and occupancy. Both would permit a three-night stay from February 1 to February 4, 2027 if all other constraints pass. In the property's local date:

- Rate A is $240 total, and the illustrated minimum advance booking offset is 2 days, maximum 30 days.
- Rate B is $300 total with no advance-booking restriction in this example.
- The illustrative nightly inventory is positive, the stay dates are open and no other restriction prevents either rate.

| Local booking date | Days before Feb 1 arrival | A passes advance window? | B passes advance window? |
|---|---:|---|---|
| Jan 1 | 31 | No — too early | Yes |
| Jan 2 | 30 | Yes | Yes |
| Jan 30 | 2 | Yes | Yes |
| Jan 31 | 1 | No — too late | Yes |

Under those assumptions A's disappearance on Jan 31 removes the $60 cheaper choice; it does not prove that the property raised A to $300 or sold out. Without explicit rate-plan/window evidence in a real observation, the explanation remains unknown. Do not infer an actual hotel's internal conditions from this example.

## Same-day cutoff is local to the property

Google's ARI reference gives a same-day example of `MinAdvancedBookingOffset="P0DT6H"`: cutoff at 18:00 on the arrival day in the property's local time. For an illustrative Seoul property on February 1, 2027 (UTC+09:00), 08:59 UTC is 17:59 local and is before the cutoff; 09:01 UTC is 18:01 local and is later. This is distinct from a date-only advance window, and from the guest's own timezone. Verify the actual policy and local time zone including daylight-saving changes where applicable.

## Monitor without false alerts

For authorized public observations from [TubeText Google Hotels Scraper](https://apify.com/tubetext/google-hotels-scraper), preserve property ID, exact check-in/out, occupancy, currency, seller/room/rate detail when shown, quoted amount and observation time. The documented calendar and booking-offer outputs are public price snapshots, not the hotel's private rate feed, nightly inventory or permission to make a booking.

1. Keep the exact stay and rate identity fixed across observations; if rate identity is missing, mark a comparison as unconfirmed.
2. Record a missing rate as unobserved unless the source expressly says why. Ask the authorized supplier or check documented conditions before identifying an advance restriction, sold-out night or price increase.
3. Separate legitimate same-rate price changes from rate mix changes. Show a cheaper prior observation as historical, not available now.
4. Verify the final current all-in rate, restrictions, dates and cancellation terms on the seller's authorized booking page before making a purchase decision.

The figures and dates are fictional, and the example is a static illustration, not a live hotel query, an available offer or an integration with a hotel system.
