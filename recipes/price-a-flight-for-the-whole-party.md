# Quote a flight for the whole party, not one traveller times three

A single-traveller fare is a budget clue, not a quote for the family. Search with the actual passenger mix before approving a trip or triggering a fare alert. Don't assume that the average per person will always rise or always fall when you change the number of travellers.

| Fictional search | Keep it as |
| --- | --- |
| One adult, USD 210 | One-adult observation; USD 630 for three is only an estimate. |
| Three adults, same flights and fare terms, USD 780 total | Three-adult observation; USD 260 is an average, not necessarily the price of each ticket. |
| Three adults, agent checkout shows USD 810 | A separate seller quote at that time; investigate changes in fare rules, fees or availability before deciding why it differs. |

1. Record passenger types and counts, flight numbers and dates, currency, cabin, bundle and booking source. Record whether the price is per traveller or total. Keep one-way and return searches separate.
2. Compare like with like. Hold the itinerary, seller, currency and bundle constant when varying passenger count, and run the checks close together. A difference doesn't by itself prove a particular fare rule or number of cheap seats left.
3. Share the observed party total and timestamp as a **search result**. Recheck the actual party at the seller before treating it as bookable. Don't recommend splitting a party solely from those numbers: that would be a different booking arrangement.

[Google Flights](https://support.google.com/travel/answer/2475306?hl=en) makes passenger count a search input. [Amadeus](https://admin.developers.amadeus.com/self-service/apis-docs/guides/developer-guides/faq/) distinguishes finding an offer from reconfirming its price and availability.

TubeText maintains this checklist. Its [Google Flights Actor inputs](https://apify.com/tubetext/google-flights-scraper/input-schema) document the adult count (default one); the [output schema](https://apify.com/tubetext/google-flights-scraper/output-schema) defines `price` as the total for the requested passengers. Keep the input alongside the export so the total doesn't lose its denominator. If you need children or infants, check whether the workflow can express that exact mix before using it as evidence. No actual fare was queried, booked or guaranteed for this example.
