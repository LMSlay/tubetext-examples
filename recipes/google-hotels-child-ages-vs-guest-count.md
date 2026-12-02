# Compare hotel rates with the same child ages, not just guest count

Three guests can mean three adults, or two adults and one child. The same room can have different eligible rates for those searches. [Google's hotel price feed reference](https://developers.google.com/hotels/hotel-prices/xml-reference/transaction-messages) distinguishes adults and child age limits in occupancy details. A room bundle can also set a minimum guest age. Do not confuse an age limit in a rate with the actual child's age entered on the booking page.

| Fictional quote for the same hotel, dates and currency | Occupancy shown | What to record |
| --- | --- | --- |
| $240 | Two adults, one child age 8, one room | Baseline family quote |
| $230 | Three adults, one room | Different guest mix; not a cheaper quote for that family |
| $210 | Three guests, minimum age 18 | Ineligible for the family |
| $220 | Three guests; no ages or room allocation visible | Eligibility unknown, not a verified lower rate |

Keep the number of adults, each child's age as entered, and guests per room alongside the price. At the seller page, check that the dates and guest mix survived the handoff, then verify rate terms and stay total. Report a price difference only for two offers eligible for the same group. Use invented ages in shared examples, not details about actual children.

[TubeText Google Hotels Scraper](https://apify.com/tubetext/google-hotels-scraper) documents observed hotel prices. Check its [current input schema](https://apify.com/tubetext/google-hotels-scraper/input-schema) before relying on any occupancy controls; an observed offer alone does not verify child-age eligibility at the seller. Review [pricing](https://apify.com/tubetext/google-hotels-scraper/pricing) before running. TubeText Labs maintains the Actor. This is a fictional comparison, not a booking or Actor run.
