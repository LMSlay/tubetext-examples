# Count hotel nights by local dates, not hours across a clock change

Bookable hotel nights are calendar dates. An elapsed-time calculation can turn a one-night offer into a zero-night result on the weekend when clocks move forward.

[Google's hotel pricing docs](https://developers.google.com/hotels/hotel-prices/dev-guide/transaction-overview) describe the booked itinerary as check-in date plus number of nights. The check-out date is not another booked night. Keep arrival and departure as date-only values in the property's calendar, not timestamps on the traveler's device.

## Synthetic Los Angeles examples

[NIST's 2026 clock-change dates](https://www.nist.gov/pml/time-and-frequency-division/popular-links/daylight-saving-time-dst) are March 8 and November 1 in places that observe that schedule. The elapsed hours below compare **local midnights** for illustration, not any property's actual check-in/check-out times.

| Check-in through check-out | Property nights | Elapsed hours between local midnights |
| --- | ---: | ---: |
| March 8 → March 9 | 1 | 23 |
| November 1 → November 2 | 1 | 25 |

If the first itinerary has a $180 total, the denominator is **one**, not `floor(23 / 24) = 0`. For a March 7 → March 9 booking, March 7 and March 8 are the two priced nights; March 9 is departure. Other regions can use different clock changes or none at all.

**Implementation check:** subtract the two civil dates using a date-only library. In JavaScript, when the inputs are already validated `YYYY-MM-DD` dates, you can map both dates to synthetic UTC midnights and divide that date difference by 86,400,000. That is calendar arithmetic, not the actual booking instant. If you also calculate a deadline or physical elapsed time, store that separately with its real timezone and time of day. Reject a missing date or a check-out on/before check-in instead of converting it into a one-night quote.

[TubeText Google Hotels](https://apify.com/tubetext/google-hotels-scraper/input-schema) accepts check-in and check-out dates for public offer comparisons. Match both dates, occupancy, rate plan and included fees before comparing totals. No hotel was queried or booked; the examples use synthetic dates and prices only.
