# Check segment fare basis before treating same-brand airline quotes as equivalent

Two airline checkouts can show the same cabin and a similar branded fare, yet the ticket-level conditions or booking classes can differ. A fare-name match is useful evidence, not enough to establish identical tickets.

On [October 24, 2026](https://www.reddit.com/r/etihad/comments/1xefj9a/website_shows_a_different_fare_compared_to_google/), an Etihad traveler reported a three-passenger business itinerary from Toronto to Cairo priced at CAD 20,700 through an independent airline search and CAD 18,700 via a Google Flights click-through to Etihad. Both were described as Comfort. They reported booking the lower price, but did not supply fare basis codes or payment records. A commenter suggested a possible difference in fare construction; that explanation was not verified. An [earlier United traveler](https://www.reddit.com/r/unitedairlines/comments/1opiasf/price_through_google_flights_vs_directly_on/) likewise reported buying a lower Google-to-airline quote for matching flights, without providing fare-rule evidence.

## Match the ticket, not just the marketing label

For each observed quote, record these details when available from authorized sources:

| Scope | Required comparison |
|---|---|
| Search context | Same origin/destination, dates, passengers and types, sales market, currency and observation time |
| Actual itinerary | Every segment's departure date, airports, operating and marketing carrier/flight, and cabin |
| Fare identity | Brand/family plus per-segment reservation booking class (RBD), fare basis where disclosed, and which segments are grouped on the ticket |
| Rules and inclusions | Change fees and fare differences, restrictions on refunds/no-show, baggage, seat/other desired benefits, and applicable eligibility |
| Price evidence | Group total and required taxes/fees; record independent airline quote, partner-linked checkout quote, and actual paid receipt separately |

[Etihad's fare guidance](https://www.etihad.com/en/help/faq/fares) illustrates that fare families and ticket issuance dates affect benefits and restrictions; its [conditions of carriage](https://www.etihad.com/en/legal/conditions-of-carriage) refer to reserved class and ticket restrictions. A business cabin label alone does not identify every rule. [Amadeus's flight developer guide](https://github.com/amadeus4dev/developer-guides/blob/master/docs/resources/flights.md) separately describes search and price confirmation.

Do not infer fare codes or inventory from the fact that one route is cheaper. Booking class can matter to reconciliation, but an identical class does not alone establish identical fare rules or price availability.

## Synthetic check: identical family, different evidence

All quotes below are invented group prices for three passengers, same sales market and CAD currency. Assume reference **A** is a current airline direct quote for CAD 6,000 with two fully verified segments, same fare family, and known conditions. Example fare-basis identifiers are symbolic, not actual airline inventory codes.

| Other quote | Total | Evidence | Classification | Difference vs A |
|---|---:|---|---|---:|
| B | 5,400 | both segments, fare codes and conditions match; current checkout | equivalent quote | 600 |
| C | 5,200 | same brand, second segment class differs, rules unknown | terms need verification | not comparable |
| D | 5,100 | same family name; one fare basis missing and change/refund restrictions not shown | terms unknown | not comparable |
| E | 5,500 | all segments match but restrictive cancellation vs flexible A | different product rules | not comparable |
| F | 5,300 | only first segment confirmed | itinerary incomplete | not comparable |
| G | 5,000 | complete historic search card, checkout not confirmed | historical/discovery only | not a currently revalidated comparison |
| H | 5,700 | equivalent, current checkout; receipt later records CAD 5,800 | keep quote and payment separately | 300 quote gap; 200 observed paid-vs-reference difference |

A quote difference is not achieved savings until there is purchase evidence, and a paid-vs-reference comparison is still against a counterfactual quote, not two purchases. Don't multiply a group total by the passenger count. If one quote's change conditions differ, you can estimate a separately labeled hypothetical cost scenario using confirmed fees, but cannot assert they are the same ticket or guarantee later refund amounts.

## What TubeText can supply

[TubeText Google Flights](https://apify.com/tubetext/google-flights-scraper/input-schema) documents route, date, adults, cabin and currency. Its optional `bookingOptionsForTop` is documented for one-way searches only, range 0–10, default 0. [The output schema](https://apify.com/tubetext/google-flights-scraper/output-schema) includes group price, currency, flight numbers, legs and optional booking options with seller, fare name, price and estimated checked-bag fees. It does not document per-segment fare-basis codes, complete booking-rule text, a guaranteed individual checkout deep link, or confirmed ticket issuance. Multi-city results cover first-leg options with the whole-trip price, so comparing only that leg cannot prove identical whole itineraries.

Treat this data as a discovery layer and obtain fare-specific rules or a current seller confirmation through an authorized channel before declaring offers equivalent. The comparison table is static; no live fare search, reservation, ticketing or payment was performed.
