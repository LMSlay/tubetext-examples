# Compare Google Flights prices for the actual passenger count

A price found for one person is not a quote for the whole party. Multiplying it may be useful as a rough budget placeholder, but it does not show that all seats are available at that price.

1. Set the actual passenger count and cabin before comparing dates. Match departure and return dates, airports, itinerary, currency, and any required add-ons. See [Google Flights search instructions](https://support.google.com/travel/answer/2475306?hl=en).
2. Save the passenger count with each result. Label the price as either a party total, a per-person quote, or an estimate you derived. If you divide a party total by the count, label that as an average, not a price a traveler can separately book.
3. If the full-party search doesn't return the itinerary, show “no matching quote found,” not a filled-in price based on a smaller party. Different results can reflect availability, filters or coverage; they don't prove why the fare changed.
4. Recheck all seats, exact itinerary, and the final total with the seller. If you compare two separate smaller bookings, keep them separate and don't assume both quotes will remain available while you book.

## Fictional example

| Price evidence | Passenger scope | Amount |
| --- | --- | ---: |
| Search result | 1 adult | $220 |
| Arithmetic estimate from the single-person result | 4 adults | $880 |
| Another search result for the same itinerary and cabin | 4 adults | $1,080 |

Use the $1,080 full-party quote for the comparison, subject to recheck. It averages $270 per adult. The $880 arithmetic estimate is not an alternative seller quote.

The [TubeText Google Flights Scraper input schema](https://apify.com/tubetext/google-flights-scraper/input-schema) documents an `adults` setting of 1–9, default 1, with prices for passengers together. Keep the input with your export rather than assuming every file used the same count. This doesn't establish separate child or infant fare support. Related: [compare the same checked-bag needs](google-flights-compare-fares-with-bags.md).

This is a worked example, not a live fare, booking or Actor run.
