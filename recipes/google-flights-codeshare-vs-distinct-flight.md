# Count codeshares as one flight without discarding fare choices

Two flight numbers can describe seats on the same aircraft. [Google Flights Help](https://support.google.com/travel/answer/11583641?hl=en) explains that a codeshare lets one airline sell a seat on a flight operated by another. For a frequency report, count the underlying operation once. For a price report, keep each offer: seller and fare conditions can differ.

| Fictional offer | Local departure | Operating leg confirmed in flight details | Displayed price |
| --- | --- | --- | ---: |
| Example Air EA 201 | 08:10 | Example Air EA 201 | $236 |
| Demo Air DA 8201 | 08:10 | Example Air EA 201 | $219 |
| Demo Air DA 301 | 08:10 | Demo Air DA 301 | $249 |

For the same date and airport pair, the table shows **two confirmed operations and three offers**, not three departures or one departure. Equal departure times do not prove a codeshare.

1. For nonstop legs, group on the confirmed operating carrier and operating flight number, local departure date, and actual departure and arrival airports. For connections, match the ordered operating legs; one matching leg is not enough.
2. Keep the marketed flight number, seller and price in separate offer records. Compare fares only after aligning cabin, passengers, baggage and relevant conditions.
3. When the export does not explicitly identify the operating flight, check the flight details. If you cannot confirm it, mark the row unresolved rather than guessing based on a similar number, time or airline name.

The [TubeText Google Flights Scraper](https://apify.com/tubetext/google-flights-scraper) documents fare snapshots, airlines, flight numbers and times, plus optional seller data for top one-way results. These are shortlist inputs, not a guarantee of explicit operating-flight identifiers or a checkout quote. Review [usage pricing](https://apify.com/tubetext/google-flights-scraper/pricing) before running; billed results and start fees may apply. TubeText Labs maintains the Actor. All rows above are fictional; no Actor run or booking.
