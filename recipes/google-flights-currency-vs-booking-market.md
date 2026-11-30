# Compare Google Flights quotes in the same currency and booking market

Two fares shown in USD can come from different booking markets. [Google Flights](https://support.google.com/travel/answer/7378789?hl=en) treats currency and location as separate settings. The selected location can affect which booking partners, payment methods and refund policies appear. Converting the numbers to one currency does not align those options.

| Synthetic observation | Display currency | Verified Google Flights location | Price |
| --- | --- | --- | ---: |
| Exported fare | USD | Unknown | $389 |
| Browser observation of the same flight | USD | United States | $420 |

Record these as two observations. Before treating the $31 difference as a market effect or fare change, check the observation time, exact flight segments, passengers, cabin and fare terms. An unknown market is not a US quote simply because the number is in USD. If checking a specific seller, open its offer and compare the checkout terms rather than assuming the displayed search fare will remain available.

## Keep these columns in a comparison sheet

- **Search identity:** flight segments and dates, passenger count, cabin and capture time.
- **Market and currency:** store both independently; record unknown where a display location was not verified.
- **Offer:** displayed amount, seller if observed and fare attributes. Do not treat a later checkout total as the original search quote.

The [TubeText Google Flights input](https://apify.com/tubetext/google-flights-scraper/input-schema) documents a currency option and booking choices for top one-way results, but no independent user-facing market selector. Do not infer a country from the currency field or from a flight's origin. Use the [Google Flights location control](https://support.google.com/travel/answer/7378789?hl=en#zippy=%2Ccomputer) for a matched browser check when market matters.

Static example only; no routes, prices, or booking conditions were tested.
