# Check the hotel's minimum check-in age separately from the adult guest count

A hotel search for “1 adult” answers a pricing and occupancy question. It does not tell you whether a particular traveler can check in alone. Keep age eligibility separate from the price, especially when one quote is nonrefundable.

## The rule belongs to the individual hotel

Two hotels under the same brand illustrate the difference. Marriott's official pages list minimum check-in ages of **21** at [New York Marriott Marquis](https://www.marriott.com/en-us/hotels/nycmq-new-york-marriott-marquis/overview/) and **18** at [New York Marriott at the Brooklyn Bridge](https://www.marriott.com/en-us/hotels/nycbk-new-york-marriott-at-the-brooklyn-bridge/overview/). Check the exact property's current policy, not a brand-wide assumption. A minimum age to check in does not by itself mean younger people cannot stay with an eligible guest.

## Apply the check before ranking prices

Use the same dates, occupancy and currency for every quote. In this **fictional** example, a 19-year-old will be the only guest checking in:

| Candidate | One-adult stay total | Hotel check-in minimum | Status |
| --- | ---: | ---: | --- |
| A | $140 | 21 | Below the stated minimum |
| B | $155 | 18 | Meets the stated age minimum |
| C | $145 | Not published | Verify before paying |

B is the cheapest **age-verified** option in this example, not necessarily the only eligible option. For C, verify the terms for the actual rate and ask the hotel if its page is silent or conflicts with the reseller. If someone else will be checking in, confirm whether that person must be named on the booking and present. Keep an unknown policy unknown rather than defaulting it to 18.

[Booking.com's property API](https://developers.booking.com/connectivity/docs/content-api-modules/property-details-api/implementing-property-api-settings) likewise treats the check-in-age restriction as a distinct policy. The [TubeText Google Hotels Scraper input](https://apify.com/tubetext/google-hotels-scraper/input-schema) documents `adults` as a guest count, not a check-in-age filter. Use it for the price shortlist, then verify hotel policy separately. These are illustrative prices, not observed quotes; no Actor was run or room reserved.
