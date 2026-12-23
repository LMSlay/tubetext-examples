# Hotel rate drops: estimate net rebooking savings, not just the displayed discount

A lower nightly price is a useful lead, not a reason to cancel a confirmed hotel reservation. For a corporate travel coordinator, the question is whether retaining the original booking or switching to an equivalent booking costs less, after all remaining financial obligations.

## 1. Start with a comparable stay

Keep the original confirmation in your authorized booking system; no traveler names, card details or booking credentials are needed in a public-price export. Compare the exact property, arrival and departure dates, number of rooms and guests, bed/room guarantee, meal inclusion, currency, taxes, payment schedule, cancellation rules and eligibility for the offered rate. Record a retrieval time and a source link. A different room or missing cancellation policy is not an equivalent offer.

[TubeText Google Hotels](https://apify.com/tubetext/google-hotels-scraper) publishes market-price observations. Its [output schema](https://apify.com/tubetext/google-hotels-scraper/output-schema) documents `checkIn`, `checkOut`, `nights`, `adults`, `currency`, `pricePerNight`, `totalPriceText`, `priceIncludesTaxesAndFees` and optional `bookingOffers` (vendor, prices and room types). Use these to shortlist offers, not to assert equivalent eligibility or all cancellation obligations. The calendar's individual date minima do not establish that the same bookable room is available for the entire stay. Check the vendor's current complete checkout quote and the original confirmation directly. No-results, missing prices and partial stays are unknown, not zero.

## 2. Keep the calculation on the same basis

Compare lifetime cash cost assuming the same currency and confirmed terms. The original total includes amounts already paid and payable later; the cancellation loss is the total original-booking cost you would still incur after a switch, including retained deposits, penalties and any unrecoverable extras. Do not subtract the same deposit twice. Add replacement total and incremental switching costs (transaction/administration fees, known nonrefundable charges not already included, etc.). 

`estimated net savings = original stay total - replacement stay total - original cancellation loss - incremental switching costs`

For a partially paid reservation, separately track cash already paid, additional payment needed and refund timing; a forecast saving does not make cash available immediately. A positive estimate is only a candidate requiring human confirmation; zero or negative is not an economic improvement. If equivalence, currency, actual payable total or cancellation loss is unresolved, leave net savings unknown.

## 3. Fictional example, not real hotel prices

Original confirmed stay: USD 360 total. Each hypothetical replacement quote is for the same dates; all figures are USD. "Unknown" means no comparable total can be established.

| Offer | Equivalent verified? | Replacement payable total | Original cancellation loss | Other switching cost | Estimated net saving |
|---|---|---:|---:|---:|---:|
| A | Yes | 285 | 0 | 5 | 70 |
| B | Yes | 285 | 90 | 5 | -20 |
| C | Unknown room guarantee | 240 | 0 | 5 | Unknown |
| D | Yes | 285 | Unknown | 5 | Unknown |
| E | No, breakfast removed | 210 | 0 | 5 | Not comparable |
| F | Yes | 320 | 25 | 15 | 0 |

The first two quotes have the same USD 75 display difference but opposite net results. Never rank C or D as the best saving simply because their advertised prices are low. In this table the switching costs are illustrative, not rates from any real provider.

## 4. Keep evidence and decisions separate

Maintain `original_booking_reference` (a local opaque reference), `observation_time`, `property_id`, `source_url`, `stay_scope`, `replacement_total`, `equivalence_status`, `cancellation_loss`, `switching_cost`, `estimated_savings` and `decision_status` in your own authorized ledger. These are proposed ledger columns, **not** claims that the Actor returns all of them. Reconfirm availability and refund terms before deciding. Record actual settlement from your own payment and booking records separately; do not report forecasts as realized savings. Do not cancel or place reservations from a scrape.

Commercial context: [GlobalStar's 2023 announcement](https://globalstartravel.com/globalstar-travel-management-signs-agreement-with-tripbam-to-provide-hotel-and-air-reshopping/) describes an enterprise agreement for monitoring existing reservations, distinct from public rate monitoring. [Direct Travel's price-assurance terms](https://2756816.fs1.hubspotusercontent-na2.net/hubfs/2756816/Direct%20Price%20Assurance%20-%20Hotel%20Terms%20Conditions.pdf) describe a historical example of gain-sharing linked to net incremental savings. Neither is evidence of TubeText adoption, an invoice, or measured savings from this workflow.

Static educational example only; no Actor run, booking, cancellation, refund or live checkout was performed. See [current Actor pricing](https://apify.com/tubetext/google-hotels-scraper/pricing) for applicable billed events. Use data only with appropriate authorization and source terms.
