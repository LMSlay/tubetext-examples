# Separate aircraft seat maps from ticket and upgrade availability

A seat map can show open positions even when the airline is not offering more tickets in that cabin. An open-looking map also does not guarantee a paid or certificate upgrade. For a fare-monitoring dataset, these are separate observations, not alternative counts of the same thing.

A [traveler discussion](https://www.reddit.com/r/delta/comments/1yihura/website_glitch_or_something_else/) reports that a premium cabin was marked sold out in the reservation search while eleven positions looked available on the map. The traveler later reported that the airline said eleven Basic Business tickets had been sold without those seat assignments. This is a self-reported explanation, not independently verified airline inventory. A [second discussion](https://www.reddit.com/r/delta/comments/1yerx3t/no_delta_one_guc_availability_but_no_d1_seats/) describes an empty-looking premium cabin without a certificate upgrade offer; the eventual upgrade outcome is unknown.

## Track four distinct evidence types

| Source | What you can record | What not to infer |
|---|---|---|
| Public new-ticket search | Returned price for the specified passenger count, route, date, cabin and seller | Remaining capacity or completed purchase |
| Seat-selection map | Positions selectable, blocked or assigned for the particular selection context | Number of passengers who have purchased a fare or remaining tickets |
| Existing reservation's paid upgrade offer | Current incremental offer and eligible passenger/segment, if actually displayed | Certificate inventory or availability for another passenger |
| Airline certificate or waitlist record | Eligibility, confirmed upgrade or waitlist status for that particular booking | Guaranteed aircraft space or future clearance |

[Delta's seats help](https://www.delta.com/us/en/need-help/support-seats) explains that unavailable positions can be reserved for operational or passenger needs, and that an occupied seat on its map has been selected. [Amadeus's SeatMap FAQ](https://admin.developers.amadeus.com/self-service/apis-docs/guides/developer-guides/faq/) makes the different concepts explicit: a blocked position may not be occupied but may be inaccessible to the particular passenger or fare class. The provider also documents cases where no seat map is returned. Do not count unavailable data as zero vacant positions. [Delta's upgrade-certificate guidance](https://www.delta.com/content/www/en_US/skymiles/medallion-program/choice-benefits/choice-benefits/systemwide-upgrade-certificates.html) distinguishes purchase availability from upgrade availability and describes waiting for a qualifying upgrade to clear. Rules vary by airline and ticket.

## Fictional observation grid

The following figures are invented solely to demonstrate data labels. They are not current flight prices, actual seat maps or an available upgrade.

| Observation | Map selectable | Matching new fare | Paid upgrade on own ticket | Certificate status |
|---|---:|---:|---:|---|
| A | 11 | not observed | unknown | unknown |
| B | 8 | $1,200 | unknown | waitlisted |
| C | map unavailable | $1,100 | $250 extra | not requested |
| D | 0 | not observed | unknown | confirmed by airline |

For A, 11 is not 11 bookable tickets. B shows a fare but no confirmed certificate clearance. C has an observed private offer despite missing map data. D illustrates that the actual confirmed upgrade record, not the public map, supplies confirmation. These rows are independent situations; do not add them or calculate a conversion probability from them.

Retain the observation times, verified flight segment and operating carrier, exact cabin, passenger scope, fare type and displayed status. A map observation must be linked to its source context rather than joined to a different flight number, date, fare or traveler. An unavailable or unrequested private upgrade is not a zero-price upgrade. If a genuine offer is returned for an existing booking, [compare it with a replacement ticket using verified net refunds](google-flights-upgrade-offer-vs-new-ticket-price.md). Leave unknown refunds and private balances unknown.

## What public fare monitoring can do

[TubeText Google Flights Scraper](https://apify.com/tubetext/google-flights-scraper) compares public fare snapshots. Its [input](https://apify.com/tubetext/google-flights-scraper/input-schema) and [output](https://apify.com/tubetext/google-flights-scraper/output-schema) document route/date, adults, cabin and currency, itinerary prices, flight segments, status and optional limited-scope one-way booking options. Preserve the exact search inputs and timestamp. A returned result is not ticketing confirmation. A failed retrieval or empty search is not physical inventory.

The Actor does not access aircraft seat maps, private bookings, upgrade offers, fare-class allocations or certificate waitlists. For an actual existing reservation, consult the authorized airline channel and follow its confirmation process. Keep personal booking identifiers out of public monitoring outputs. Consult current Actor pricing before use; result and start charges may apply.

This is a static evidence checklist, not a live fare lookup, availability prediction, booking or upgrade service. No Actor or airline account was run or accessed.
