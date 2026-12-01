# Hotel rate comparison: price mismatch or wrong itinerary?

Before subtracting two hotel prices, confirm that both quotes are for the same stay and rate. [Google Hotel Center's price accuracy report](https://support.google.com/hotelprices/answer/6318506?hl=en) treats a wrong itinerary separately from a price mismatch. For your own property or feed, that report is the place to start. A public offer snapshot is useful for finding rows to check, not for reconstructing the private report.

## Check the itinerary before comparing totals

Record property, check-in and check-out dates, rooms, occupancy, bed/room category, currency and observation time. Verify meals, member eligibility, payment timing, and whether the offers have equivalent cancellation terms. Unknown terms are not free cancellation. For example, the [Booking.com partner API](https://developers.booking.com/demand/docs/orders-api/cancellation-policies) distinguishes preliminary availability from the cancellation schedule exposed in a pre-confirmation preview.

| Fictional case | Displayed stay total | What the verifier saw | Record |
| --- | ---: | --- | --- |
| A: same room, dates and two adults | $360 | $390 including a mandatory $30 fee payable at the hotel | $30 difference for the verified matching stay |
| B: intended two adults | $360 | $330, but the destination quote is for one adult | Wrong itinerary; no comparable price difference |
| C: same room and dates | $360 | $345, but cancellation terms cannot be checked | Rate terms unknown; don't declare it cheaper on equal terms |

[Google's hotel taxes and fees policy](https://support.google.com/hotelprices/answer/6064432?hl=en) includes mandatory charges collected at the property. Do not add them twice if the final total already includes them. Compare stay total with stay total, not a nightly rate with the whole bill. Keep optional extras separate.

[TubeText Google Hotels](https://apify.com/tubetext/google-hotels-scraper) documents observed nightly and stay prices and optional per-site offers. The [input schema](https://apify.com/tubetext/google-hotels-scraper/input-schema) describes the optional offer collection and the [pricing page](https://apify.com/tubetext/google-hotels-scraper/pricing) describes its charges. These observed offers do not by themselves verify the booking page, fee breakdown, cancellation policy or actual availability. This is a synthetic walkthrough; no account report, checkout or Actor run was used.
