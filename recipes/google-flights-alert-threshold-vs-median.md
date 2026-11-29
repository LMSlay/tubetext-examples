# Separate your airfare budget from your price-history alert

“Below my budget” and “cheaper than usual” answer different questions. An airfare can be lower than your recent observations and still cost more than you're willing to pay.

## Compare the same trip before evaluating either rule

For each quote, record the observation time, origin and destination airports, round-trip or one-way, travel dates or date window, eligible stay length, passenger count, cabin, stop limit and currency. Keep relevant bag or fare conditions consistent where shown. With flexible dates, preserve the actual itinerary behind the observation.

If you monitor several destinations, keep a baseline per like-for-like route or explicitly defined search. If the policy is “the lowest qualifying price across this country,” define the airport set and conditions first and keep those fixed. Don't compare a single-airport fare to a mixed-airport country minimum or silently change the tracked airport set.

## Keep two separate flags

| Rule | Example with a BRL budget of R$7,500 |
| --- | --- |
| At or below budget | Latest comparable observed fare is R$7,700, so **no**. |
| Below your observed baseline | Three earlier comparable observations were R$7,600, R$7,900 and R$8,100. Their median was R$7,900, so **yes**, by R$200. |

An R$7,200 result with a stop doesn't qualify if the saved search is nonstop only. If a check returns nothing or fails, record that separately instead of writing a zero price. Set and document a lookback and minimum number of comparable observations before calculating a baseline; the three-point example only illustrates the arithmetic.

[Google Flights price tracking](https://support.google.com/travel/answer/6235879) already supports fixed dates or “Any dates.” Its flexible-date notifications follow Google's price-change logic, not the two custom flags above. Google’s displayed price insights and the median you calculate from your own saved observations are also distinct.

TubeText maintains a [Google Flights Actor](https://apify.com/tubetext/google-flights-scraper) that returns observed fare, airline, stops and times for a configured route and dates. Store matching snapshots and apply any alert rule separately. This is a fictional example, not an Actor run, a fare guarantee or a booking service. Verify the itinerary and final amount with the seller before paying.
