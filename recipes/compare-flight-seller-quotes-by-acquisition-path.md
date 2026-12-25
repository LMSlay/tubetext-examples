# Compare flight seller quotes by acquisition path

A flight price shown after clicking through a comparison page may differ from the amount displayed when searching a seller directly. A data buyer needs to know which stage and acquisition path a price represents before treating it as a comparable offer.

## Observed problem

In a [December 2026 Apify community discussion](https://www.reddit.com/r/apify/comments/1ys4m8d/where_do_apify_flight_scrapers_get_their_prices/), a traveler reported seeing €381 via a flight search tool and €410 when searching the same seller directly. The test involved a tool outside Apify. The traveler later said the lower price persisted to the payment screen. The thread does not establish that a ticket was issued or all fare conditions were identical. It does not demonstrate a TubeText bug or prove the reason for the difference.

Google's [Travel Analytics Center quality documentation](https://support.google.com/travelanalytics/answer/11230452?hl=en) distinguishes a missing/unbookable itinerary from a price difference exceeding its partner accuracy threshold. Its partner reports are sampled and have their own measurement scope; they are not evidence of the accuracy of any public scraper. Google's [partner participation requirements](https://developers.google.com/travel/transport/guides/partner-integration/participation-requirements) also address consistent pricing on landing and booking pages.

## Keep the stages separate

| Stage | Evidence to retain | What remains unknown |
|---|---|---|
| Search or comparison listing | Timestamp, seller label, displayed fare, exact requested itinerary | Actual seller checkout |
| Seller landing page | Path from comparison or direct search, seller's returned itinerary and quote | Full amount and eligibility |
| Final checkout display before authorization | Same itinerary, selected fare and baggage, fees, currency and final displayed total | Whether payment succeeds or ticket is issued |
| Authorized booking record | Confirmed itinerary, issued ticket status, actual paid amount | Subsequent refunds/changes unless verified |

Do not record a purchase solely because a booking page loaded. Do not use private payment information or persist session-bearing referral links; a descriptive source/path label and permitted public identifiers are enough for analytical comparison.

## Pairwise comparison checklist

- Fix all flight legs/dates, number and type of travelers, cabin and fare product. Record point-of-sale context, currency, baggage, cancellation/change terms, payment-related fees and seller identity.
- Record observations near the same time, preserving direct versus comparison-clickthrough as separate labels. Use only ordinary, authorized public access or valid partner access; do not bypass account or location restrictions.
- Label unavailable or incomparable offers separately. If baggage, fare conditions or fee basis is missing, do not call the difference savings.
- Compare like stages. A public quote versus a checkout total is a quote-to-checkout difference, not a direct-versus-referral checkout comparison.
- If a seller quote changes, keep both snapshots. Do not attribute the cause to referral discounts, cached prices, personalization or availability without evidence.
- A later purchase or ticket confirmation is a different observation. Record it only from authorized evidence, not from search rankings.

## Static sample

For hypothetical identical one-passenger checkout conditions at the same seller, €410 direct and €381 through a comparison path would differ by €29, or approximately 7.07% of the direct amount. If the cheaper snapshot excluded a bag that the more expensive snapshot included, or if one was still only a search listing, this paired-checkout comparison would fail. In the actual discussion the evidence needed to verify comparability and completed purchase was absent.

## TubeText scope

The [Google Flights Scraper input schema](https://apify.com/tubetext/google-flights-scraper/input-schema) offers `bookingOptionsForTop` for one-way searches, with allowed values 0–10 and default 0. The [output schema](https://apify.com/tubetext/google-flights-scraper/output-schema) documents optional booking options containing seller, price, fare name, site and checked-bag fees, and reports counts or an error when available. These are useful as public quote observations, not a verified checkout recorder, booking engine, guaranteed referral link, or source of ticket/payment data. Record query context alongside them and follow the [current pricing](https://apify.com/tubetext/google-flights-scraper/pricing) for data collection.

Eight synthetic comparison and arithmetic checks passed on the example classifications. No actual flight purchase, live checkout, Actor run, access workaround, or conversion was performed.
