# Separate hotel repricing from disputed confirmed rates

Hotel price monitors can help identify unusual public quotes. But an unusually low search result, a rechecked rate, and an already confirmed booking are three different kinds of evidence. Store and review them separately.

## Real-world motivation

In a [December 2026 traveler discussion](https://www.reddit.com/r/Hilton/comments/1yqs0ij/pricing_glitch_through_expedia_for_hilton/), someone reported reserving a five-night New York hotel stay at $75 per night, or $120 with breakfast. A later search showed over $700 per night without breakfast. The hotel reportedly raised a pricing concern while the booking platform told the traveler its record had no such flag. The original discussion does not establish the final payment, cancellation or stay outcome.

A large price difference is not enough to prove an error or a contractual entitlement. Rates can differ because of dates, occupancy, room and rate plan, meals, taxes, rate eligibility, cancellation terms, currency and availability.

## Four separate records

| Record | What it can establish | What it cannot establish |
|---|---|---|
| Public offer snapshot | A displayed amount at a specific observation time | Availability at checkout or contracted rate |
| Authorized pre-book price check | Whether a particular selected rate is currently matchable, changed or unavailable | That the traveler completed a booking |
| Booking confirmation | The stated booked service and amount at confirmation | That every later status or pricing concern is resolved |
| Subsequent reservation/financial status | Authorized current booking record, disclosed dispute and payment documents | A conclusion that the customer accepted a new amount without evidence |

For authorized booking partners, Expedia Group's [Rapid Shopping API Price Check](https://developers.expediagroup.com/rapid/lodging/shopping/about-shopping-api#price-check) separates matching the selected rate, returning a revised price, and offering a new search if the rate is unavailable. Pre-book tokenized links have limited lifetimes. The [Expedia terms](https://www.expedia.com/legal/terms), sections 3–4, distinguish ordinary price movement after accepted bookings from an exception for evident pricing errors. The latter can involve offering a corrected price or ending the booking without a penalty. This is a description of the platform terms; the facts and applicable terms/law of a specific booking determine the outcome, not a price-monitoring algorithm.

## Suggested comparison process

1. Capture an observation timestamp and source website, then resolve the property, stay dates, occupancy, room, rate eligibility, meal basis, refund terms, tax/fee basis and currency. If relevant information is missing, show that uncertainty.
2. Compare comparable offers only. Flag outliers for manual review, not as automatic purchases or claims.
3. If an authorized partner has a pre-book validation response, track its state separately. A revised rate does not retroactively change a different earlier booking.
4. If a booking is already confirmed but the hotel and booking platform disagree, retain the original confirmation and any revised records, including timestamped responses from both sources. Classify the case as disputed, not as guaranteed availability or canceled merely because a new search shows a higher quote.
5. Reconcile any new accepted booking terms, cancellations, refund confirmations, and actual payment separately using authorized records. Do not automatically cancel, rebook, charge or refund based on public prices.

## Fictional price comparison

A five-night snapshot at $75 per night for room only totals $375 before any unreported fees. A $120 breakfast-inclusive nightly amount totals $600 on the same assumed basis, an extra $225. A later $700 room-only quote totals $3,500 under the same simplifying assumption. The room-only values might be comparable if all other terms match; the breakfast-inclusive amount must retain its different rate basis. None of these calculations proves the final paid total.

For the illustrative state classifier, eight static checks passed: public-only, noncomparable, matched, changed, unavailable, confirmed without verified revision, confirmed and disputed, and the meal-basis arithmetic.

## Where TubeText fits

The [Google Hotels Scraper output documentation](https://apify.com/tubetext/google-hotels-scraper/output-schema) exposes property details, search stay dates, currency, occupancy, tax/fee display indicators and optional `bookingOffers` containing vendor and displayed prices, with room information when returned. Treat these as public observations with missing fields possible. Supplement them with the observation timestamp and any applicable conditions you can verify. The Actor does not supply private booking confirmation states, the authorized Rapid price-check token or internal hotel rate-error flags. Do not claim a real contract, guaranteed redemption, or payment from the public fields.

This is a static evidence-labeling workflow. No live booking, customer account, Actor run, or payment was used. Consult the [current Actor pricing](https://apify.com/tubetext/google-hotels-scraper/pricing) before collecting additional observations.
