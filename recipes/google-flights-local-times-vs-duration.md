# Compare Google Flights' local arrival times without misreading the duration

Use the arrival airport's local date to answer “which day do I land?” Use elapsed minutes to answer “how long is the trip?” Subtracting the printed clock times can give the wrong result when airports are in different time zones.

## Example with made-up times

| Event | Airport-local time | Same instant in UTC |
| --- | --- | --- |
| Depart Tokyo | December 1, 2026 at 17:00 JST | December 1 at 08:00 |
| Arrive Los Angeles | December 1, 2026 at 10:30 PST | December 1 at 18:30 |

The calendar date is December 1 at both airports; the arrival clock reads earlier, but the elapsed time is 10 hours 30 minutes. The UTC conversion uses the airport time zones on that date. This is not a real flight or schedule.

- For hotel check-in or airport pickup, keep the destination's local date and time. If your source shows a next-day marker, preserve it. [ANA's schedule notes](https://www.ana.co.jp/en/th/plan-book/local/th-america/) give one example of local-time displays and a next-day marker.
- For a connection, compare the previous leg's arrival and next leg's departure at the correct connection airports. Use the full dates and confirmed time zones. A positive gap is not proof a transfer is viable; check terminal/airport changes and the carrier's connection rules.
- For a data export, keep the verbatim date/time, airport and any explicit offset, alongside a separate duration. Do not append `Z` to a timestamp with no offset. If a time is ambiguous because of a daylight-saving change, resolve it from the source before deriving UTC.

[TubeText's Google Flights Scraper](https://apify.com/tubetext/google-flights-scraper#output-example) documents separate `departure`, `arrival`, `durationMinutes`, and available leg details. Use the documented duration for like-for-like itinerary comparisons and confirm which leg the display timestamps refer to before treating them as a whole-trip arrival. No Actor run, live search, or booking was performed for this example.
