# Distinguish hotel price-feed acceptance from a public rate refresh

Public prices can change at different times from a property's booking-engine price. A hotel manager should not count a successfully transmitted feed as proof that travelers were already seeing the new rate. A travel researcher should not count an absent official-site offer as a confirmed sold-out room.

[Google Hotels' price delivery documentation](https://developers.google.com/hotels/hotel-prices/dev-guide/delivery-mode) describes multiple delivery modes. Pull refresh behavior depends on price-change history; with Changed Pricing, old values may remain cached until updated. Even responses to auction-time Live Pricing Queries can be cached. For ARI push, Google gives an expected 15–20 minute visibility interval after receipt of a message, not an absolute guarantee for each public observation. The same documentation distinguishes transport success from the message body's processing result.

The [Transaction XML reference](https://developers.google.com/hotels/hotel-prices/xml-reference/transaction-messages) describes an optional price expiration timestamp. Google says it does not serve an expired price and the itinerary may become eligible for live pricing. External public snapshots do not disclose when a specific feed was processed, the private price expiration, or whether a quote is still being processed. A public Google Hotels API [issue](https://github.com/serpapi/public-roadmap/issues/2693), still open when checked, describes intermittent absence of the direct rate and a customer's request for a pending-processing indicator. This is a vendor-reported issue, not a verified defect or ongoing incident in TubeText.

## Record the observation and the feed separately

For the same property, check-in and checkout, occupancy (including child ages), room and rate terms, currency, point of sale, taxes/fees and booking provider:

1. On an owned or authorized property, record the source quote and feed mode, send and accepted times, transport and processing outcomes, and any known expiration. Keep these timestamps distinct from the moment a traveler can see a rate.
2. Record the public observation and the final matched landing-page observation. The [TubeText Google Hotels Scraper](https://apify.com/tubetext/google-hotels-scraper) [output schema](https://apify.com/tubetext/google-hotels-scraper/output-schema) documents displayed stay/night prices and optional vendor offers, including official-site indicators and rooms when available. Capture observation times yourself; the API is not the property's private feed log or guaranteed fresh booking inventory. Treat missing/error results explicitly.
3. For a matched mismatch or missing price, choose a small authorized follow-up window and record the next observation as a new row. Do not overwrite the earlier evidence or repeatedly query without limits. If the property feed is private or you do not manage it, leave feed state unknown. Check the booking provider's current terms before relying on any displayed quote.

## Static example

All prices and times are fictional UTC observations of one identical stay, including all mandatory charges. Assume the owner verified the booking-engine price change and the feed body acceptance at 10:00, not actual public visibility.

| Observation | Google official-site offer | Matching provider | What can be concluded |
| --- | ---: | ---: | --- |
| 10:05 | $220 | $260 | Observed $40 mismatch at these times; propagation or another cause unknown |
| 10:18 | Not shown; OTA $275 observed | $260 | Direct offer not observed, not sold out; cannot claim OTA is cheapest |
| 10:25 | $260 | $260 | Matching observation; not proof it updated at exactly 10:25 |
| 10:30, collection error | Unknown | $260 | Collection failure, not zero price or no direct inventory |

The owner's acceptance at 10:00 plus the 10:25 matching observation does not establish when the matching rate first became visible; between the discrete observations it might have appeared or disappeared. Do not treat a fresh scraper timestamp as proof of fresh partner data, or shift an older observed offer to the current row as though it were new. A missing public direct offer and a verified provider-side unavailability for that exact stay are separate states. Wrong occupancy or another nonmatching itinerary is not a price mismatch. A current matching observation still is not a completed reservation.

Use the log to decide whether to investigate the feed, provider restrictions, context or the collection process. Missing direct rates and unknown processing should remain visible in the report instead of becoming fake lowest-price guarantees. Documentation checked December 28, 2026. This is a static diagnostic fixture, not a live test, feed-setting change, scrape or guarantee of a refresh interval.
