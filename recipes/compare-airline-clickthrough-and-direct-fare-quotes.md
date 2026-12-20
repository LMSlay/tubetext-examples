# Compare the airline click-through quote with a fresh direct search

A metasearch card, the airline page opened by that card, and a fresh search on the same airline site can show different totals. Don't treat them as interchangeable just because the destination is on the same domain. [Google Flights](https://support.google.com/travel/answer/7664728) says the same itinerary may show offers from different sellers. [Amadeus's flight API workflow](https://admin.developers.amadeus.com/self-service/apis-docs/guides/developer-guides/faq/) separates search from verification of current price and availability.

## Capture three observations

| Stage | What to save |
| --- | --- |
| Search or alert | Seller shown, timestamp, display currency, segments and quoted amount. |
| Click-through | The seller that will issue or service the ticket, amount before payment, billing currency shown, passenger count, fare family, bags and ticket structure. |
| Fresh direct search | The same comparison fields, on the same intended sales market, without changing dates, passengers, cabin or desired terms. |

Compare exact segments and offer conditions before calculating a price difference. If one includes a checked bag or offers a different ticket arrangement, label the terms separately. If everything visible matches but prices differ, write “price difference observed; cause unverified.” Do not guess that cookies, taxes or deliberate price discrimination caused it. A retrievable price also isn't a confirmed booking.

**Fictional example:** search card $710, airline click-through $803, fresh airline search $1,069. Report the card-to-click-through difference as $93, not a $359 verified saving. If the $803 quote and the $1,069 quote have the same documented terms, the observed difference is $266 before payment. If terms aren't available, report why comparability is unknown.

[TubeText Google Flights Scraper](https://apify.com/tubetext/google-flights-scraper) documents discovery prices and calendar data. Treat them as search observations, not final invoices. This checklist is a static example, not a live quote, a booking attempt or a guarantee of a price.
