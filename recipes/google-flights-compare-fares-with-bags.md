# Compare one-way flight fares with the same bags

The cheapest fare before bags may not be the cheapest for your trip. Compare the price for the **same traveler, flight and baggage needs**, not just two fares labeled “economy.”

1. Match the itinerary, date, passenger count and currency, then identify the seller and exact fare name. Two economy offers for the same flight can have different rules.
2. In Google Flights, select the Bags filter for the bags you plan to bring. Check whether a carry-on means an overhead bag rather than just a personal item. [Google's bag-fee help](https://support.google.com/travel/answer/9074247) explains that its prices use partner data and that estimated fees may be subject to additional taxes.
3. If you start from an export, keep the fare and required bag cost separate. Mark a bag fee as zero only if you confirmed that the fare includes that bag for this traveler. Leave missing amounts unknown, and don't add the fee a second time if the displayed price already includes the bag.
4. Confirm the final amount and the bag's size and weight limits on the seller's page before booking. If changing or canceling the ticket matters, compare those terms separately.

## Example: one adult, one checked bag (fictional)

| Offer | Fare before checked bag | First checked bag | Comparable subtotal |
| --- | ---: | ---: | ---: |
| Economy Light | $118 | $45 | $163 |
| Economy Plus | $149 | Included | $149 |
| Agency Economy | $114 | Unknown | Not comparable yet |

Of the offers with known bag terms, Economy Plus costs $14 less. The $114 offer may still be cheapest, but the example doesn't give enough information to rank it.

The [TubeText Google Flights Scraper documentation](https://apify.com/tubetext/google-flights-scraper#output-example) distinguishes a flight-price row from optional booking details. Its Store page describes vendor, fare name and checked-bag fees for the selected top one-way flights when booking options are requested. Don't assume a missing fee is zero, that all flights have vendor details, or that a snapshot guarantees the final checkout price.

This is a worked example, not a live fare quote, booking or Actor run.
