# Why a Google Flights price alert can fall while your dates cost more

An **Any dates** alert can be correct even when your chosen itinerary got more expensive. [Google's tracking help](https://support.google.com/travel/answer/6235879?co=GENIE.Platform%3DDesktop) describes three scopes:

| What you track | What to compare next time |
| --- | --- |
| Route on selected dates | Same airport pair, dates, stops, cabin, and passenger count |
| A selected flight or itinerary | Same outbound and return flights, plus equivalent fare terms |
| Route on Any dates | Flexible route minimum; identify which date pair and itinerary produced it |

**Fictional example:** You need February 12–19. The lowest matching nonstop fare for those dates moves from $450 to $480. Meanwhile the route's flexible minimum moves from $430 to $380 because February 5–12 gets cheaper. The two numbers measure different things. Neither is a checkout quote.

1. If the travel dates can't move, track the selected dates, or the selected itinerary if you care about specific flights. For one personal trip, start with Google's own alerts; they report significant changes and don't promise every small change or a user-defined threshold.
2. For a spreadsheet, keep a fixed-date series and a flexible-candidate series separate. For each quote retain the observation time, airports, departure and return dates, trip length, cabin, stops, passenger count, and currency. Compare baggage or cancellation rules separately if those aren't in the result. Record no result as missing, never zero.
3. Reprice the exact itinerary with the seller before relying on a quote. See [how to check the outbound and return pair](google-flights-verify-round-trip-return-pair.md) if selecting the outbound changed the return options.

[TubeText Google Flights Scraper](https://apify.com/tubetext/google-flights-scraper) documents a forward-looking calendar for up to 60 departure dates and separate route price-history insights. Historical points are not forward itinerary quotes. Use a timestamped export when you need structured multi-date observations; a custom threshold or alert requires your own workflow. [Check the current usage charges](https://apify.com/tubetext/google-flights-scraper/pricing) before scheduling runs. TubeText Labs maintains the Actor. No alert, quote, purchase, or Actor run was tested for this example.
