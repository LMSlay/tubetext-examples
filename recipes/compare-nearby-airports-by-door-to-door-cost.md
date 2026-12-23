# Compare nearby airports by total door-to-door cost, not just airfare

A cheaper airport is not always the cheaper trip. A fare comparison becomes useful when the traveler can compare the same trip, same party and same baggage needs, including the cost of reaching the final destination.

## 1. Collect comparable airfares

[TubeText Google Flights Scraper](https://apify.com/tubetext/google-flights-scraper) accepts a list of airport or city pairs. Build an explicit list of candidate airports first, rather than assuming that a single search covers every airport in a region. Hold departure and return dates, cabin, traveler count and currency fixed. If you need a price calendar, compare the same length of trip, then check the specific itinerary before using the price.

Use successful flight rows only; keep summary and calendar observations separate. The `price` field is the party's combined fare, including the return journey for a round-trip search. Do not multiply it by the traveler count again. For a multi-city search, the product documents a whole-trip price alongside first-leg options; do not add the whole-trip price for each leg or assume the later connection details were returned.

For one-way top-flight booking options, the optional booking detail may include seller and baggage information. If it is missing, get that cost from the seller rather than assuming a bag is free. Google explains that its baggage information comes from partners and estimated fees can have additional taxes ([Google Travel Help](https://support.google.com/travel/answer/9074247?hl=en)). The Actor does not currently return ground transportation prices.

## 2. Join separate costs for the same itinerary

For each candidate save the fare and query timestamp, the actual airport, party size, currency, baggage scope and seller. Add the party's extra bag cost *only when not already included*, transfers at both ends, and any additional unavoidable overnight stay. For round-trip comparison include transfer costs in both directions. Record the source, time and currency for each separate quote, and keep estimates separate from confirmed costs. A missing cost is unknown, not zero. Check date/time zones, transit schedules and whether the route meets the required arrival time; separately ticketed onward flights can have missed-connection and baggage risks. Verify all components before purchasing.

### Illustrative one-way comparison: same party, same dates, USD

These are invented values, not fares collected by an Actor.

| Candidate | Airfare | Extra bags | Origin transfer | Destination transfer | Extra hotel | Estimated total |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| A: direct destination airport | 420 | 0 | 0 | 20 | 0 | 440 |
| B: nearby hub | 350 | 0 | 0 | 105 | 0 | 455 |
| C: hub with unknown transfer quote | 350 | 0 | 0 | unknown | 0 | unknown |
| D: hub with extra bag and overnight | 350 | 40 | 0 | 105 | 70 | 565 |

Although B's airfare is $70 lower, its full estimate is $15 higher. C cannot be ranked on total price yet. Travel time and transfer feasibility should remain separate columns, not assumed equal. An explicit zero is only valid when the component is confirmed to have no incremental cost.

## 3. Static validation example

This example uses only toy data and represents a USD-only comparison. It performs no network requests, currency conversion, ticket purchase, or paid Actor run. A comparison across currencies needs a separately documented exchange-rate source and quote time.

```js
const total = (r) => {
  if (r.status !== 'ok' || r.currency !== 'USD' || r.sameTrip !== true) return null;
  const amounts = [r.fare,r.extraBag,r.originTransfer,r.destinationTransfer,r.extraNight];
  return amounts.every(x => Number.isFinite(x) && x >= 0) ? amounts.reduce((a,b)=>a+b,0) : null;
};
const A = {status:'ok',currency:'USD',sameTrip:true,fare:420,extraBag:0,originTransfer:0,destinationTransfer:20,extraNight:0};
const B = {...A,fare:350,destinationTransfer:105};
const C = {...B,destinationTransfer:null};
const D = {...B,extraBag:40,extraNight:70};
const E = {...B,status:'no_flights'};
const F = {...B,currency:'EUR'};
const G = {...B,sameTrip:false};
const H = {...B,extraBag:0,destinationTransfer:0};
const expected = [440,455,null,565,null,null,null,350];
const results = [A,B,C,D,E,F,G,H].map(total);
if (JSON.stringify(results)!==JSON.stringify(expected)) throw new Error('unexpected total');
console.log(results);
```

Product references: [input schema](https://apify.com/tubetext/google-flights-scraper/input-schema), [output schema](https://apify.com/tubetext/google-flights-scraper/output-schema), and [current pricing](https://apify.com/tubetext/google-flights-scraper/pricing). The optional summary and calendar rows count as results; starts also have fees. Check the current cost and availability before running a search. Flight snapshots are not booking confirmations or a guarantee of lowest price. Use only data you are permitted to access.
