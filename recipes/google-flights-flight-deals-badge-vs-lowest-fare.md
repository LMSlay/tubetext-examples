# Google Flights savings badges can rank a more expensive fare first

A Google Flights **Flight Deals** savings badge is a comparison with the usual price for a similar trip. It is not a ranking by the cash you need to spend. Read the displayed price separately and check the actual trip before comparing.

| Fictional offer | Displayed price | Similar-trip baseline | Relative savings |
| --- | ---: | ---: | ---: |
| A | $410 | $550 | 25.5% |
| B | $350 | $390 | 10.3% |

A saves a larger percentage, but B costs $60 less. [Google's Flight Deals documentation](https://support.google.com/travel/answer/16497283?hl=en) says it normally ranks qualifying deals by savings percentage, with lower absolute price breaking a tie, and highlights fares at least 20% below the typical price. Google describes that comparison as a similar-trip baseline using the past 12 months. A cheap unbadged result can still be a better choice if both trips work for you.

When saving an offer, record the route, travel dates, cabin, stop constraints, seller, currency and collection time with the price. Keep any visible badge as a separate field. If the export doesn't include it, leave the badge unknown; don't invent Google's baseline from a handful of observations.

[TubeText's Google Flights tool](https://apify.com/tubetext/google-flights-scraper) is documented for route/date fare comparison and price insights. Check the output you actually have before relying on a Flight Deals-specific badge or baseline. If you instead need to [compare a fare with your own budget or historical median](google-flights-alert-threshold-vs-median.md), apply those rules separately.

Synthetic example. No fares were fetched, no Actor ran, and no seller quote was validated.
