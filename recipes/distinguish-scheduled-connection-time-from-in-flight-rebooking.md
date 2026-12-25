# Compare a scheduled connection with an in-flight rebooking

A connection shown in a fare search can be valid for the original schedule even if an airline later changes the reservation. A public itinerary is not the current ticket, and an updated estimated arrival is not the original scheduled arrival.

## Keep four records separate

| Record | Source | What it answers |
| --- | --- | --- |
| Original itinerary | Booking confirmation; matching public schedule snapshot | What was originally scheduled? |
| Connection rule | Applicable carrier/airport, date and flight-specific rule | What scheduled transfer interval applies? |
| Operational update | Airline or airport's timestamped flight status | How much time is currently expected? |
| Revised reservation | Airline's current confirmation and travel instructions | Which flight is the passenger now booked on? |

[IATA's station-standard MCT description](https://www.iata.org/en/publications/manuals/station-standard-minimum-connecting-time-mct/) bases its transfer interval on scheduled arrival and departure and addresses both the traveler and luggage. Do not assume the station standard is the applicable rule for every carrier, route, terminal or date. An operational forecast is not a new schedule-validation decision and is not evidence that either the passenger or bag will miss a flight.

## Worked example: fictional times at one connecting airport

Assume an illustrative rule of 50 minutes, not an actual airport or airline rule. All times below are on the same local date and in the same zone.

| Observation | Inbound arrival | Onward departure | Nominal interval |
| --- | ---: | ---: | ---: |
| Original schedule | 06:10 | 07:05 | 55 minutes |
| Later inbound forecast | 06:19 | 07:05 | 46 minutes |
| Revised departure | 06:19 (forecast) | 10:10 | 231 minutes |

- Original scheduled interval: 55 minutes, 5 above the assumed rule.
- Forecast interval: 46 minutes, 4 below the illustrative rule. Flag the change for review; this is not proof of a missed connection or an actual rule breach.
- Revised onward departure is 185 minutes later than the original departure. This is **not** the final-destination arrival delay.
- A gate arrival, boarding cutoff, aircraft arrival, gate-in event and bag transfer are different observations. A passenger reaching a gate does not establish bag transfer, active booking or boarding permission.

For an actual trip, use the airline's current instructions; do not attempt to board a superseded flight on the strength of the old itinerary. If the status or reason is unclear, ask the carrier for confirmation. For a later travel-disruption review, keep the original and revised confirmations, timestamps and actual final arrival separately. Do not publish booking references or passenger details.

## Mapping to TubeText Google Flights

The [Google Flights Actor output](https://apify.com/tubetext/google-flights-scraper/output-schema) documents flight rows, `legs`, `layovers`, `stops`, `durationMinutes`, local times and flight numbers. These public fare-search snapshots help compare candidate itineraries *before* booking or preserve an observed baseline. They are not the passenger's booking record or a live operational feed. Keep the capture time, route, travel date, time zone and source in your own audit record. Normalize dates before subtracting times for an overnight connection.

For each flight row, check `type=flight`, `status=ok` and usable segment/time data. Summary/calendar rows and `no_flights` or `error` cannot establish the booked connection. Missing times or authoritative rule means unknown, not zero. This product does not assign the applicable MCT, track bags, retrieve a PNR, establish the airline's rebooking cause, book flights, or decide compensation. Separate those records obtained from authorized sources. Live Actor use is billed according to the [current price page](https://apify.com/tubetext/google-flights-scraper/pricing), including Actor Start where applicable; no Actor was run for this example.

The scenario is motivated by public travel discussions about pre-emptive in-flight changes; the discussion is an unverified individual report, not an evidence-backed airline rule. See [Singapore Airlines' general conditions of carriage, Article 10](https://www.singaporeair.com/en_UK/ae/global_footer/conditions-carriage/) for general schedule/disruption wording; it does not establish a particular trip's rights or reason. This is a static teaching example, not an actual itinerary or travel recommendation.
