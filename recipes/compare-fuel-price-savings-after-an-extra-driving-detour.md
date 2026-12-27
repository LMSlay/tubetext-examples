# Compare fuel price savings after an extra driving detour

The lowest displayed pump price is not necessarily the lowest cost for a trip. Along a planned route, the savings on the fuel you need can be smaller than the additional fuel, tolls and time required to reach a cheaper station.

## Separate price observations from route measurements

The [TubeText Gas Prices Scraper output schema](https://apify.com/tubetext/gas-prices-scraper/output-schema) documents station identifiers, addresses, optional coordinates, price, reporting time and unit. Its selected price may use credit or cash as a fallback. Compare only equivalent, compatible fuel grades, payment terms, units and reasonably current observations. If the applicable price cannot be confirmed, keep it unknown.

An address or coordinate is not a driving route. Obtain the **additional total road miles compared with the original itinerary** separately, including the return or rejoin leg. Do not substitute straight-line distance. Use an appropriate estimate of your vehicle's miles per US gallon, for example through the [U.S. government fuel economy trip calculator](https://fueleconomy.gov/trip/index.shtml).

## Worked example

All figures below are invented USD-per-US-gallon examples, not current station prices or measured savings.

Assume 12 gallons are needed for the original itinerary; the baseline station on that route costs $3.50 per gallon. For detour fuel consumed, use a common $3.50 per gallon valuation and 25 miles per gallon as simplified assumptions.

| Station | Price | Extra miles | Gross price savings | Extra fuel cost | Net before time/tolls |
|---|---:|---:|---:|---:|---:|
| Baseline | $3.50 | 0 | $0.00 | $0.00 | $0.00 |
| B | $3.20 | 8 | $3.60 | $1.12 | $2.48 |
| C | $3.20 | 32 | $3.60 | $4.48 | -$0.88 |
| D | $3.10 displayed | unknown | unknown | unknown | unknown |

D's applicable payment price and route are unverified. Do not rank it as cheapest.

- Gross savings = needed gallons × (baseline price − alternative price).
- Extra fuel estimate = extra miles ÷ miles per gallon × assumed fuel valuation.
- The fuel-only break-even extra total distance for B or C is 25.71 miles under these assumptions: $3.60 ÷ $3.50 × 25.

If B involves a $3 incremental toll, its illustrative saving becomes -$0.52, even before counting time, wear or additional fees. A fleet can account for those separately; a favorable fuel-only estimate is not a verified net saving.

## Practical limit

Keep actual route, vehicle efficiency, quote time, station availability, safe access and eventual receipt separate. A price snapshot or cheapest-station summary does not establish an open pump, suitable grade, travel time, route, final payment or guaranteed savings. Do not take an unnecessary trip based on an unconfirmed price.

This static calculation uses no live data or paid Actor run. It is a decision worksheet, not a navigation recommendation or claim of savings.
