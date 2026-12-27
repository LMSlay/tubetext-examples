# Compare tourism observation panels with stable coverage

A destination researcher may have hotel quotes, flight quotes and guest reviews collected at two different times. A change in the average of the available rows does not necessarily mean the underlying prices changed: the properties, routes or eligible reviews may have changed. This checklist shows how to retain a comparable observation panel and explain its coverage.

The example is entirely fictional. It is not a demand forecast, transaction dataset, official tourism statistic, or an evaluation of an actual destination.

## 1. Choose comparison keys before looking at the results

Keep one row per requested observation, including failures and unknowns. Retain the collection time separately from the travel date or review date.

| Dataset | Comparison unit and context | What it measures |
|---|---|---|
| Hotel quote | Property identity, deliberate stay dates, number of travelers and nights, currency, offer/room and policy where verified | Observed rate under the requested conditions, not sold rooms |
| Flight quote | Route, trip type, departure/return dates, cabin, passengers, stops, currency and fare conditions where verified | Observed fare for a defined search, not flown passengers or seat capacity |
| Guest reviews | Property identity, source, collection window, review/stay period, score scale and language/filter settings | Observed review sample, not every guest's experience |
| Official tourism indicators | Reporting geography, scope, reference period and official series definition | What the statistical authority defines and publishes |

A lead-time study has a different design from repeatedly collecting prices for a fixed travel date. Do not mix the two. Use dates and query context explicitly rather than silently accepting changing defaults. A calendar of future stay dates observed today is not a historical time series of earlier collection dates.

## 2. Example: changing coverage vs changing quotes

Here is a fictional sample of one-night comparable quotes (EUR), same traveler and room conditions. A, B and C are the three planned properties. D appeared in the second observed search but was not in the original panel.

| Property | Observation 1 | Observation 2 | Classification |
|---|---:|---:|---|
| A | 100 | 110 | Comparable |
| B | 200 | 220 | Comparable |
| C | 300 | unknown | Missing later quote; reason unresolved |
| D | not in panel | 70 | Newly observed, outside baseline |

Naively averaging the three priced rows in each snapshot gives EUR 200 versus EUR 133.33, an apparent fall of 33.33%. But this calculation changes the property mix.

Compare only A and B, the two properties priced under matching conditions both times:

- Observed paired average: EUR 150 → EUR 165 (+10%).
- Paired coverage: 2 / 3 planned properties (66.67%). Baseline property C is missing later. D is outside the original comparison.
- The +10% describes the matched subset under these illustrative quote conditions. It does not estimate the price change for the destination as a whole.

Preserve both the changing-search average and the paired measure if they answer different questions; label their universes. Never convert a missing quote into a zero price or infer a sold-out hotel, closure or lost rooms from its absence.

## 3. Add flight and review panels without blending their populations

For a fictional two-route departure panel, suppose X has a comparable quote EUR 180 → EUR 198 and route Y has no second observation due to an error. Report X's +10% and one of two routes paired, not a 10% airfare market change. Retain the actual result status and fare assumptions; flights returned by a search are not verified seats.

For reviews, suppose the first window has ten eligible observed reviews for A from source S, three reporting a cleanliness concern; the next has six eligible reviews from source S, two reporting the concern. The sample shares are 3/10 (30%) and 2/6 (33.33%). Report both denominators. Do not silently append ten reviews syndicated from another source, treat repeated observations as new reviews, or combine them with missing responses as negative ratings. If the collection is incomplete, mark its coverage unknown even if some reviews were observed. A review posting date is different from the stay date.

Do not add these metrics into a single tourism score unless you have a documented model, weights, coverage and validation. Preserve a new series version when the sampling protocol changes.

## 4. What TubeText can and cannot supply

- [Google Hotels input schema](https://apify.com/tubetext/google-hotels-scraper/input-schema) supports destination, stay dates, number of adult guests, currency, result bounds, optional booking offers and a forward date calendar. The prices are observations, not actual transaction or occupancy data. Matching a property alone is insufficient if an offer or room condition changed or is unavailable.
- [Google Flights input schema](https://apify.com/tubetext/google-flights-scraper/input-schema) supports route and dates, party size, cabin, stops, currency, bounded flight results, optional booking options for eligible top one-way results and a date calendar. Its optional route price insights describe Google's own summary; they are not a substitute for archived, identical historical fare/offer observations.
- [Agoda & Booking.com Reviews output schema](https://apify.com/tubetext/agoda-reviews-scraper/output-schema) includes source, hotel ID, review date, stay month, rating, text and optional hotel/insight rows. Retain review rows separately from aggregate/AI summaries. It does not provide the denominator of all guests or actual occupancy, even when reported review totals are present.
- [Eurostat tourism statistics metadata](https://ec.europa.eu/eurostat/cache/metadata/EN/tour_occ_esms.htm) describes independently defined occupancy and capacity statistics. These are a separate source and reporting scope; a public quote or review sample cannot substitute for them.

Record data-source version, requested scope, timestamp, status, original terms, and completed / missing / excluded counts. Use only authorized data sources and avoid collecting unnecessary personal details. This worksheet is a static explanation; no Actor has been run, and no historical completeness, actual travel purchase, or commercial result is claimed. Check the current product pricing and data-use terms before any run.

TubeText Labs · checked 2026-12-27.
