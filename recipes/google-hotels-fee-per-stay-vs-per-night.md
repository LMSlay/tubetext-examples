# Check whether a hotel fee is per stay, per night, or per person

**Don't compare two headline nightly rates until you know how each mandatory charge is applied.** A fee quoted as $20 may mean $20 once, $20 for every night, or $20 per person per night. [Google's hotel tax and fee specification](https://developers.google.com/hotels/hotel-prices/dev-guide/ari-tax-message) separates the fee's basis (room or person), period (stay or night), and type (flat amount or percentage). It also distinguishes an applicable fee from when or where you pay it.

## Example: one room, two adults, three nights

These are fictional quotes in the same currency. Assume every fee shown is mandatory, none is already included, and no other taxes or charges apply.

| Offer | Room price | Fee | Three-night total |
| --- | ---: | --- | ---: |
| A | $100/night | $30 per room per stay | $330 |
| B | $98/night | $15 per room per night | $339 |
| C | $95/night | $10 per adult per night | $345 |

Offer C looks cheapest by room rate, but A is cheapest for this exact itinerary. These formulas apply to the stated flat amounts; use the seller's actual rules for percentage charges, age thresholds, exemptions or caps.

## Before comparing a search export and a booking page

- Match dates, room count, occupancy, currency, seller, and room/rate rules.
- Note whether each mandatory fee is already included in the displayed total, added at checkout, or collected at the property. Count it once. If the fee basis or inclusion is unclear, leave the total unverified rather than guessing.
- Keep the displayed stay total and any independently reconstructed estimate in different columns. Confirm the exact payable total with the booking provider.

[TubeText Google Hotels Scraper](https://apify.com/tubetext/google-hotels-scraper) can help shortlist price observations. Do not assume a price row contains the partner's full fee rules or validates a booking checkout. No hotel was searched or booked for this example.
