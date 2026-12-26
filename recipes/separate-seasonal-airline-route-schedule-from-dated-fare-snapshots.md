# Keep seasonal nonstop routes separate from dated fare observations

A route map answers where a traveler might fly. A date-specific quote answers what was returned by a particular search. They are related but not equivalent, especially at regional airports with seasonal service.

A [public flight-planning discussion](https://www.reddit.com/r/indie_startups/comments/1yrvswn/i_built_a_map_of_every_nonstop_flight_so_you_can/) asks how a route map handles seasonal nonstop flights at smaller airports. [Bozeman Yellowstone International Airport's destination page](https://bozemanairport.com/flights) itself separates year-round routes (such as Denver) from seasonal routes (such as Nashville) when observed on December 26, 2026. That classification is not a statement that a flight operates or has seats on any particular day, and schedules can change.

## 1. Maintain two independent evidence tables

**Published schedule evidence.** Record directional origin/destination airport codes, airline if known, published service window, days of operation if stated, source, publication/version time and retrieval time. Distinguish year-round/seasonal labels from verified exact day coverage. An absent or undated schedule is unknown, not proof that service ended.

**Quote evidence.** Record the specific outbound/return dates, passenger count, cabin, currency, nonstop constraint, capture time, observed price/status and source. Use exact airport IDs where different city airports matter. Keep connecting fares separate from verified nonstop offers; an itinerary with more than one leg can have a whole-trip price, not a separate fare for every segment.

## 2. Fictional schedule-and-price examples

Suppose a mock Route A is published for June 1–August 31, 2027, operating Mondays and Fridays. The following prices and routes are synthetic. They are not Bozeman schedules or real fare quotes.

| Date / evidence | Schedule evidence | Search observation | Label |
|---|---|---|---|
| Monday June 7 | Within published service | Nonstop USD 180 observed | Dated nonstop quote |
| Friday June 11 | Within published service | Query completed, no results under same filters | No fare observed; schedule still separate |
| Monday June 14 | Within published service | Provider returned an error | Search failed; price unknown |
| Tuesday June 15 | Not a scheduled day | Connecting fare USD 150 | Connecting option only, not proof of nonstop |
| Friday September 3 | Outside the published season | No quote observed | Not scheduled in this version; keep route visible |
| Friday September 3 | Outside published season | Nonstop quote USD 195 observed | Conflicting schedule/quote; check current official schedule |
| Date not covered by source | Schedule unknown | No fare observed | No matching fare; schedule unknown |

For a route map, retain seasonal route identity and show the published applicable window or an unknown-date label rather than deleting a route from the database. If the schedule is a stale season or expressly subject to change, disclose that and verify before relying on it. A failed or restricted search cannot establish flight nonexistence. Conversely, an apparently priced option is not a confirmed reservation.

## 3. Where TubeText fits

The [TubeText Google Flights input schema](https://apify.com/tubetext/google-flights-scraper/input-schema) documents designated routes, departure/optional return dates, passengers, cabin, currency and stop filters, and a separate optional calendar of up to 60 consecutive departure days. The [output schema](https://apify.com/tubetext/google-flights-scraper/output-schema) documents row type, status including `no_flights` and `error`, price and routing/stop/leg details where present.

Compare only actual dated observations under the same filters. Preserve null or failed lookups without numeric defaults or invented dates. Record the request and capture time separately where not present in a row. Its price calendar is not a complete global airline seasonal schedule, and the input documentation says multi-city results provide first-leg options with whole-trip prices, not a guaranteed independently priced itinerary for each leg. An external official schedule and independently confirmed exact itinerary are required for schedule-level claims.

[Google Flights' user guidance](https://support.google.com/travel/answer/2475306) describes selecting each trip part and completing booking with a provider. Verify current flights and conditions through the airline or authorized booking channel before purchase. Price observations and published schedules do not establish actual operations, seat availability, fare eligibility, a connection guarantee or booking confirmation.

*TubeText Labs · Static educational example, no Actor execution, airline booking or charge. Product usage may incur fees.*
