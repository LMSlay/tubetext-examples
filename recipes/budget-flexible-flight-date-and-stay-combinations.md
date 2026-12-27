# Budget flexible flight searches across dates and stay lengths

If a trip watcher accepts several routes, departure dates and possible stay lengths, the number of candidate trips grows quickly. Budget the search by the data you actually need, not by an assumption that one calendar returns every date pair.

This is a fictional planning worksheet. No flight searches, bookings, account changes or paid Actor runs were made.

## Count the candidates first

Suppose a traveler has two explicitly allowed origin/destination route pairs, 60 possible outbound dates, and five acceptable stay lengths (5–9 nights). The theoretical search matrix has 2 × 60 × 5 = 600 route/date/duration combinations, assuming all combinations satisfy the travel constraints. That number is not an API call count, a bill, or a claim that all 600 combinations have available fares. A fixed arrival deadline or maximum trip date can further reduce eligible combinations.

TubeText's [Google Flights Actor input](https://apify.com/tubetext/google-flights-scraper/input-schema) supports batched routes and a calendar for up to 60 consecutive outbound dates. A round-trip calendar holds the submitted trip duration fixed. Plan each stay length separately; do not infer an entire departure-and-return matrix from one duration. For more about fixed-duration versus fixed-return searches, see the [date comparison checklist](google-flights-date-comparison-checklist.md).

## Use a bounded first wave

For this example, plan an initial sample of both routes, 10 dates, and two of the five stay lengths. With two same-duration batches, the planned coverage is 40 combinations. Keep the other 560 combinations explicitly unprobed.

The following is fictional bookkeeping *after* that first wave. Assume four requested dates returned no verified price and six observed prices are older than the workflow's chosen freshness threshold. No real tool performance is represented.

| Candidate status | Count |
| --- | ---: |
| Current within the chosen freshness threshold | 30 |
| Previously observed, now stale | 6 |
| Attempted but no verified price | 4 |
| Not probed | 560 |
| Total eligible candidates | 600 |

Observed price coverage is 36/600 = 6%; freshness-qualified observed coverage is 30/600 = 5%. A stale result remains an observation but cannot be presented as a current offer. An unprobed date is unknown, not expensive, unavailable or zero. An attempted date without a verified price is not the same as a confirmed absence of all flights.

Use `route | departure_date | return_date | passenger_count | cabin | stops | market | currency` as part of a comparison key. Preserve the actual source and observation timestamp separately. Cache only data you are allowed to retain and reuse, and use an expiry threshold appropriate to the task. A price within that threshold may still change; check a shortlisted offer with the booking provider before treating it as bookable.

## Estimate charges separately from candidate coverage

The [current Store pricing](https://apify.com/tubetext/google-flights-scraper/pricing) reviewed December 27, 2026 shows a Free-plan result event at US$2 per 1,000 and a US$0.00005 Actor Start charge. Other plans have different result pricing; check the pricing panel before execution. Platform credit is not an absence of usage charges. Each flight, route summary or calendar day can be a separate billable result.

A fictional charge receipt, not an Actor output or actual bill:

| Event count assumption | Quantity |
| --- | ---: |
| Billed calendar result events | 36 |
| Billed route summary events | 4 |
| Billed flight-option result events | 20 |
| Total result events | 60 |
| Start events | 2 |

If those are the confirmed billed events at the illustrative Free-plan rates, the resulting event estimate is 60 × $0.002 + 2 × $0.00005 = **US$0.12010**, before any other separately applicable costs. It is not a guarantee that the first wave will cost exactly that much. A returned calendar row count, an attempted combination count and the billed event count are different quantities. Reconcile the actual account/run billing summary, including any charges on incomplete runs, rather than infer the bill from rows alone. Repeat searches can incur new charges. Reserve the next wave's budget using conservative assumptions for all event types, not just calendar rows. If the remaining budget cannot safely accommodate a new wave, stop and retain explicit unknowns; this worksheet does not implement or promise an enforced billing cap.

A developer can prioritize a fresh shortlist and a few previously unexplored dates, then inspect exact itineraries. This is a cost-coverage tradeoff, not proof of global cheapest price. Keep non-comparable results out of the ranking, and do not reuse an expired or differently scoped quote as a fresh one.

## When an API is unnecessary

For a traveler who only wants price notifications, Google's [native price tracking](https://support.google.com/travel/answer/6235879) includes a flexible-date option. A structured paid export is particularly relevant when an authorized developer needs to integrate scoped observations into their own workflow. The Actor is not a booking service and this worksheet makes no promise of all available offers, live availability, fare accuracy, global optimization, or savings.

Prepared by TubeText Labs as a text-only educational example.
