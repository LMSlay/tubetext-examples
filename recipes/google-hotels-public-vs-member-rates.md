# Compare public hotel rates without treating member rates as public

A cheaper hotel quote may be conditional rather than universally bookable. [Google's hotel rate rules](https://developers.google.com/hotels/hotel-prices/dev-guide/fenced-rates) allow offers conditioned on factors such as country, device or Google sign-in. [Private rates](https://developers.google.com/hotels/hotel-prices/dev-guide/qualified-rates) are a separate way for partners to show discounts such as member rates. Signing in to Google does not by itself establish a seller's loyalty eligibility.

| Fictional quote for one two-night stay | Displayed total | Comparison group |
| --- | ---: | --- |
| Seller A, no eligibility restriction shown; checked signed out | $240 | Public snapshot |
| Seller B, member-only | $213 | Member snapshot; verify the guest qualifies |
| Seller C, no eligibility details preserved in the export | $208 | Unknown; hold out of public ranking |

For a traveler without the membership, the example's lowest verified public offer is $240, not $208 or $213. If the traveler qualifies, compare the $213 offer on the same room terms and final total.

- Match property, dates, room/rate, occupancy, currency, taxes and cancellation terms before comparing eligibility.
- Record seller, quote time, booking market, device or account state when relevant, and any visible eligibility label. Keep public and member results separate; missing means unknown, not public.
- Reopen the seller's exact offer in the appropriate state and check the final stay total before relying on it. Do not include a loyalty number in a shared export.

The [TubeText Google Hotels Scraper](https://apify.com/tubetext/google-hotels-scraper) documents observed nightly/stay prices and optional per-site prices. Its documented snapshots are not evidence of membership eligibility or checkout availability. Review [current pricing](https://apify.com/tubetext/google-hotels-scraper/pricing) before running. TubeText Labs maintains the Actor. All figures here are fictional; no Actor run or booking.
