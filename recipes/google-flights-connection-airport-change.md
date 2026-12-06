# Check for an airport change inside a connecting itinerary

The same city name on two legs doesn't mean you stay in the same airport. Look at the **arrival airport code of one leg** and the **departure airport code of the next**. If they differ, treat the ground trip as a separate part of the journey, even if the results group both legs under one city.

For example, [British Airways' London connection guide](https://www.britishairways.com/en-gb/information/airport-information/london-heathrow-airport/lhr-connections) says baggage isn't automatically forwarded between Heathrow and Gatwick. It must be collected before leaving the first airport. Check the airline and exact booking for your own flight; don't assume that a same-airport connection or a through ticket has the same procedures as this example.

| Fictional quote | Arrival → next departure | Fare | Ground transfer | Comparable cost |
| --- | --- | ---: | ---: | ---: |
| A | LHR → LGW | $320 | $55 | $375 |
| B | LHR → LHR | $350 | No inter-airport trip | $350 |

A looks $30 cheaper in the fare list but is $25 more once both totals include the required ground trip. This example assumes the same traveler count and baggage costs and doesn't price time. For a real transfer, confirm the operating hours and allow time for bag collection, travel, check-in and re-entry. Don't mark a connection as feasible just because the time between flights looks long.

[TubeText's Google Flights Scraper](https://apify.com/tubetext/google-flights-scraper) returns fare snapshots, not booking confirmation. If an export only has the first and last airport codes or a city-level stop label, mark the airport change as unknown until you inspect the exact legs. When ports match, you're only ruling out an inter-airport trip, not a terminal change, baggage recheck or separate-ticket risk. For the ticketing distinction, see [self-transfer versus through ticket](google-flights-self-transfer-vs-through-ticket.md). The example is static; no flights were priced or booked.
