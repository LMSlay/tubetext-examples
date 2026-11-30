# Verify the return flight behind a round-trip price alert

A round-trip search can show a departure at $420, even when the return flight you want makes that pair $495. Keep the displayed search price as a lead for review, not as a quote for an unselected return.

[TubeText's Google Flights scraper](https://apify.com/tubetext/google-flights-scraper) describes round-trip rows as outbound options with a round-trip price. Use the returned `googleFlightsUrl` to open the search and choose the actual return. [Google Flights' own instructions](https://support.google.com/travel/answer/2475306) likewise have you choose a flight for each part of the trip before selecting a seller.

## Use two alert states

- **Search price detected:** Save the search timestamp, dates, airports, passenger count, cabin, currency, departing flight and displayed round-trip total. Leave the return flight blank if it has not been selected. Don't double the total or add an unrelated one-way fare.
- **Specific pair checked:** Select the actual outbound and return, then match baggage needs, ticket structure and the seller's current total. In particular, mark separate tickets or self-transfer rather than treating them like a protected connection. A checked price can still change.

**Fictional example:** the watch budget is $450. The $420 search result merits a look. Choosing the required 6 p.m. return shows $495 for the same passengers: send the review alert, but don't mark the exact itinerary as under $450. If the traveler can change the return, check the cheaper pairing separately.

This example is not a live fare, booking or Actor result. Check the [current Actor pricing](https://apify.com/tubetext/google-flights-scraper/pricing) before running a monitor. Use a source that actually returns priced pairs if no human can verify the return.
