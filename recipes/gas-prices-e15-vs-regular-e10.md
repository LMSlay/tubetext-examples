# Keep Unleaded 88 out of a regular-grade price comparison

A station can post more than one gasoline price. If you sort by the cheapest number in each row, you might compare Unleaded 88 at one station with regular at another. Pick the fuel you want before sorting, and keep unknown prices blank.

The [EPA E15 fuel reference](https://www.epa.gov/fuels-registration-reporting-and-compliance-help/e15-fuel-registration) defines E15 by ethanol content. A price service's display name is not a complete fuel specification. If the exact blend or vehicle compatibility matters, check the pump label and the vehicle manufacturer's guidance; don't infer that every regular price is E10 or that a lower price identifies the blend.

## Worked example: same day, same area, same payment method

Prices below are invented USD per US gallon. The two columns represent separately reported fuel categories.

| Station | Regular | Unleaded 88 |
| --- | ---: | ---: |
| A | $3.39 | $2.99 |
| B | $3.19 | Not reported |
| C | Not reported | $2.95 |

The cheapest **reported regular** price here is **$3.19 at B**, not the $2.95 shown at C. If you're specifically comparing Unleaded 88, the cheapest reported match is $2.95 at C. A missing report says nothing about availability at the pump.

1. Compare the same category, currency, volume unit, payment method and recent observation window. Keep the raw grade or blend label alongside any normalized label.
2. [TubeText's Gas Prices input schema](https://apify.com/tubetext/gas-prices-scraper/input-schema) documents separate `fuelType` values of `regular` and `unl88` and says this choice drives the main price field, filter and area summary. Station rows can still have prices for other fuels. Don't replace a missing selected-fuel price with the lowest other grade in the row.
3. Check the pump or seller if you will act on a price. This method ranks observed prices, not guaranteed inventory, current pump charges, or cost per mile.

The ranking was tested using the fictional table only. No live station, vehicle, or Actor run was tested. TubeText Labs maintains the Actor.
