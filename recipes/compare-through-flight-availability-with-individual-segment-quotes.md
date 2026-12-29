# Compare a through-flight offer with individual segment quotes

An itinerary from airport A via B to C can be available even if a standalone search for A to B gives no matching offer. The reverse can also happen. Distinguish the exact origin and destination requested, the complete itinerary priced, and the individual physical flight segments before concluding a flight is sold out or building an alert.

[Amadeus revenue-availability documentation](https://amadeus.com/en/airlines/products/revenue-availability-active-valuation) describes origin-and-destination availability based on the journey context, including controls that link connecting segments. This is a reason to compare the full trip as booked, not evidence that a specific observed discrepancy was caused by one inventory rule. [Google's itinerary-result guidance](https://support.google.com/faqs/answer/2736485) notes that choosing flights can change other available choices.

## Keep the quote context with each segment

For a permitted public fare snapshot, store:
- Search origin and final destination, travel dates, passenger/party size, cabin, point of sale, currency and timestamp.
- Full ordered sequence of airports, flight numbers, operating carriers and connection dates/times.
- The returned offer's total, ticket structure as documented, and any verified baggage or restrictions. Mark unknown fields explicitly.
- Whether the observed result was an actual compatible offer, an empty response, a request error, or a partial result.

The flight number identifies a physical service, not a separately bookable fare. The offer identifier (if provided) and its itinerary context must remain intact. Do not allocate an observed through-trip total to its individual legs without evidence.

## Fictional comparison for one adult, same date, same currency

| Requested trip | Observation | Use in an alert |
|---|---|---|
| A to C via B, full itinerary | $240 total on one documented ticket | Valid candidate for A-to-C travel, subject to recheck |
| A to B alone, first matching flight | $160 standalone quote | Not the price of the first segment inside the $240 offer |
| B to C alone, second matching flight | $170 standalone quote | Not the price of the second segment inside the $240 offer |
| A to C via B, separate-tickets alternative | $330 if both standalone offers remain compatible and available | Different ticket structure; check connection, baggage, transfer costs and purchase conditions |
| A to C, same full itinerary for two adults | No verified priced offer returned | Party-size coverage unknown; do not double $240 and present $480 as a confirmed quote |

Even when both flights exist, the $330 sum does not establish that they can be bought on one ticket or that a self-transfer is suitable. The price difference of $90 is a comparison of these fictional displayed totals, not a transferable fare discount. When a standalone segment is missing, retain the absence of that particular result separately from the through itinerary's availability. Do not manipulate ticket inventory or use an itinerary for travel other than the actual booked journey. [American Airlines' agency guidance](https://saleslink.aa.com/en-US/resources/html/debit-memos.html) specifically prohibits circumvention of journey and married-segment controls.

## Apply to a search monitor

[TubeText Google Flights Scraper](https://apify.com/tubetext/google-flights-scraper) can supply documented search results and itinerary details. Preserve the exact search request and returned offer context; it does not reveal airline inventory algorithms, reservation control state or independently guaranteed seller availability. Recheck the actual traveler itinerary before reliance. A missing result is not proof there are no seats.

Static educational example only; no fare search, purchase, reservation, Actor run or inventory test was performed. See also [ticket mapping](map-flight-segments-to-tickets-before-ranking-self-transfers.md), [return-pair verification](google-flights-verify-round-trip-return-pair.md), and [current Actor pricing](https://apify.com/tubetext/google-flights-scraper/pricing).
