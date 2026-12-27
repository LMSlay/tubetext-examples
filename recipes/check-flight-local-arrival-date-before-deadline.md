# Check a flight's local arrival date before a deadline

A departure-day price search answers "What can I leave on that day?" It does not establish "Can I be at the destination by a specific local date and hour?" A cheap overnight fare can miss a hotel check-in or event deadline. Conversely, a westbound flight can arrive at an earlier clock reading without traveling backward in time.

## Start with the actual fare row

The [TubeText Google Flights Actor](https://apify.com/tubetext/google-flights-scraper) can return outbound fare snapshots for selected routes and dates. Its [output schema](https://apify.com/tubetext/google-flights-scraper/output-schema) documents `departure` and `arrival` as local times, `durationMinutes` as travel time, and `legs` and `layovers` as optional arrays. The public example has local date-time strings without numeric UTC offsets. A route summary or calendar day is not an individual itinerary.

For every candidate, keep:

- The requested route, departure date, fare currency and observation time.
- The concrete operating airports from the itinerary, not just metropolitan codes such as NYC or LON.
- Both full local date-times, their airport time zones, the reported duration and the original search link.
- The required arrival deadline as a full local date-time at the destination.

For a round trip, the outbound option may show the total round-trip price; check the separately selected return before assessing a return deadline. Multi-city first-leg options and whole-trip prices are not a complete set of selected onward flights.

## Compare in the right time frame

1. Apply the time-zone rules for the date and actual airport, not the departure airport's offset for both endpoints. The [IANA Time Zone Database](https://www.iana.org/time-zones) is a reference for historical and seasonal rules, including daylight saving changes.
2. If the full local destination date and time are verified, compare them with the deadline in the same destination zone. Never attach the requested departure date to an arrival clock by default.
3. If comparing different airports or calculating elapsed time, resolve both endpoints to unambiguous UTC instants. Compare elapsed time with the reported travel duration; if inconsistent, inspect the underlying itinerary rather than adjusting the reported date automatically.
4. A repeated or nonexistent clock time around a daylight-saving change requires the actual schedule's offset or another authoritative disambiguation. If the arrival date, airport or offset necessary to resolve the deadline is missing, mark the candidate **needs verification**, not on time or late.

A [public flight-schedule project](https://github.com/alexwoolford/flight-schedule/blob/main/ROUTING_QUERY_REFERENCE.md) documents a concrete example of how attaching an origin date to an overnight arrival caused deadline-filter errors in its own graph. Its experience is not evidence of a TubeText parser defect. It illustrates why deriving the date from the clock alone can break an otherwise plausible filter.

## Fictional validation cases

These are invented schedules, not current flight offers, booking links or Actor outputs. All deadlines are destination-local; the elapsed intervals in the first three rows are calculated from the listed date-specific airport time zones.

| Scenario | Departure local | Arrival local | Elapsed | Destination deadline | Classification |
|---|---|---|---:|---|---|
| Westbound, JFK → LAX | Jan 15, 2027 07:00 EST | Jan 15 10:00 PST | 360 min | Jan 15 10:30 PST | On time |
| Overnight, LAX → JFK | Jan 15, 2027 23:00 PST | Jan 16 07:30 EST | 330 min | Jan 15 23:59 EST | Late |
| Date line, HND → HNL | Jan 15, 2027 00:30 JST | Jan 14 12:00 HST | 390 min | Jan 14 13:00 HST | On time |
| Incomplete arrival | Jan 15, 2027 23:00 PST | 07:30, date missing | Unknown | Jan 15 23:59 EST | Needs verification |
| Repeated clock, destination New York | Not established | Nov 7, 2027 01:30, offset missing | Unknown | Nov 7 01:45, first occurrence | Needs verification |

For the overnight case, adding a day to the deadline would falsely allow a fare that misses the intended date. For the date-line case, forcing the arrival date to be on or after the departure date would discard a valid chronology. For the westbound case, subtracting local clock times yields three hours, whereas the elapsed interval is six.

## What to do with the shortlist

Export or retain the fare rows that meet your verified arrival cutoff. Add your own ground transfer and event buffer separately: landing time is not time at an appointment. If a hotel or meeting begins soon after arrival, verify transport, baggage and entry requirements with the appropriate provider. Always confirm the exact itinerary and fare before purchasing.

The Actor provides price and schedule observations, not guaranteed bookings, guaranteed airport connections, or a complete timezone-normalized schedule. See its current [pricing](https://apify.com/tubetext/google-flights-scraper/pricing): result events and Actor Start fees apply. The examples above require no paid run and do not claim the public parser has been tested on date-line or daylight-saving edge cases.

Further reading: [Google Flights help](https://support.google.com/travel/answer/2475306) and [Google's ITA Matrix date-search guidance](https://support.google.com/faqs/answer/2736491).
