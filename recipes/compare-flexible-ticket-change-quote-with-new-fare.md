# Compare a flexible-ticket change quote with today's new-ticket fare

A flexible-flight add-on can remove a change penalty without making a new public fare interchangeable with the fare available for an existing ticket. Compare the new purchase and the existing booking as two different offers.

## Capture two quotes, not one

1. Save a new-ticket price snapshot with observation time, currency, passenger count, airport pair, dates, flight numbers, cabin, fare bundle, seller and included options. Check the seller's current checkout offer; a search snapshot alone is not a bookable guarantee.
2. Separately, obtain the existing ticket's authorized change quotation from the original issuer. Record whether the itinerary is eligible, the original ticket value applied, new fare, fare difference, changes in taxes and extras, change penalty (including any waiver), processing fees, and the final additional amount due. Do not infer missing line items.
3. Confirm whether the fares match in all relevant respects, including inventory eligibility for exchanges. If you cannot verify this, label the comparison as a public-price benchmark, not a discrepancy in the same eligible fare.
4. Keep cancel-and-rebuy separate. Record only confirmed refundable cash or usable travel credit, its conditions, and any extra purchase cost. A voucher is not automatically equivalent to cash.

[Scoot's flexible-ticket policy](https://www.flyscoot.com/en/book/flying-with-us/flexible-tickets) distinguishes the add-on that waives date/time change fees from fare differences that can still be charged; it also describes deadlines, partner-flight exceptions and voucher-based cancellation terms. Rules vary by ticket and can change. Check the specific original booking, not just a general policy page.

## Worked example (fictional, USD, one traveler)

The original fare was 300; the flexibility add-on was 40. Assume both were already paid. The current new-ticket snapshot also shows 300, but the issuer quotes 125 extra to change the existing booking. Its itemized components have not been provided.

| Scenario | Additional cash now | Lifetime cash if completed |
|---|---:|---:|
| Keep existing ticket, if feasible | 0 | 340 |
| Accept the verified change quote | 125 | 465 |
| Purchase replacement and entirely forfeit original (illustrative only) | 300 | 640 |
| Purchase replacement with a verified 200 cash refund (hypothetical) | 100 net | 440 net |
| Replacement with a voucher whose eligibility or value is unknown | Unknown | Unknown |

The public benchmark implies a zero difference between old and new **public fare amounts**. That does not prove the exchange fare difference was zero. The 125 gap is a question for the issuer's itemized quote, not proof of a surcharge, personalization, or an improper charge. For the current decision, the 340 already paid is common to both choices; the verified change requires 125 more, versus 300 more if the old ticket is fully forfeited. The refund scenario is a different assumption, not a refund entitlement.

## Public-fare data

[TubeText Google Flights Scraper](https://apify.com/tubetext/google-flights-scraper) can return public fare snapshots for specified routes and dates. In the [output schema](https://apify.com/tubetext/google-flights-scraper/output-schema), flight rows can expose total price for the passenger party, currency, route, airline, flight numbers and times. Fields are optional; distinguish absent data, no flights and errors. Retain your own observation time and search settings.

It does not access a private booking, exchange inventory eligibility, original payment credit, issuer's itemized quote, refund approval or voucher terms. Treat these as separate, authorized inputs. Do not include names, booking references or payment details in public datasets.

This is a static illustration, not a live Actor run, a fare quotation or a booking service.
