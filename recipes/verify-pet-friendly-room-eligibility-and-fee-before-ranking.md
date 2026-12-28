# Verify pet-friendly room eligibility and pet fees before ranking hotels

When traveling with a pet, the lowest public hotel quote may not be a bookable option for your party. A property's general pet policy, the availability of an eligible room for the dates, and the fee for that specific stay are three different facts.

## 1. Keep the property flag separate from the actual room

Google's [lodging attribute schema](https://developers.google.com/hotels/hotel-content/proto-reference/lodging-schema) separates general pet acceptance, free pet acceptance, and whether dogs or cats are accepted. A general pet-friendly flag does not tell you which other species are allowed, whether there is a suitable available room or whether a particular quote includes pet charges.

Record the species, number, weight restrictions, dates, room/rate, advance confirmation requirement and fee terms. A missing species policy is unknown; do not convert it to allowed or prohibited. The hotel may restrict the pet to certain room categories or require advance arrangements.

These published property policies illustrate why the distinction matters (checked December 28, 2026):

- [Hilton Manila Newport World Resorts](https://www.hilton.com/en/hotels/mnlphhi-hilton-manila-newport-world-resorts/) limits eligible rooms and lists cats/dogs, two per room at most, a 30-pound weight limit, and PHP 7,500 per stay.
- [Spark by Hilton Athens I-65](https://www.hilton.com/en/hotels/hsvsppe-spark-athens-i-65/) lists cats/dogs and charges $25 per pet each night, capped at four nights ($100 per pet).
- [Aloft Silicon Valley](https://www.marriott.com/en-us/hotels/sjcal-aloft-silicon-valley/overview/) lists birds and fish as well as cats and dogs, with a published $30 nightly non-refundable fee and a maximum of two pets. Check how the fee applies to multiple animals.

These are policy observations, not reservations or live room availability. Recheck the policy before booking.

## 2. Compare the actual stay after eligibility

Fictional example: two adults and two small dogs, one room, five nights. All prices in USD. Assume quoted room totals already include the ordinary mandatory room fees, but exclude pet fees.

| Candidate | Room total | Pet terms for this example | Eligible room for dates | Comparable total |
| --- | ---: | --- | --- | ---: |
| A | $400 | $25 per pet per night, max $100 per pet per stay | confirmed | $600 |
| B | $480 | $75 per room per stay, two dogs permitted | confirmed | $555 |
| C | $350 | pets allowed at property; eligible room not confirmed | unknown | unknown |
| D | $300 | room only accepts cats | no | excluded |
| E | $530 | conflicting fee information | confirmed | unknown |

B is the cheapest **among eligible offers with known comparable totals**. A's two-pet cap matters; B does not charge the stated per-room fee twice. C's headline number is not the cheapest eligible hotel, and E cannot be ranked confidently while the fee is unresolved.

Do not add a fee if the confirmed quote already includes it. A refundable security deposit affects cash needed at check-in but is not an ordinary non-refundable cost. Keep any conditional damage charges separate.

## 3. Resolve contradictory terms rather than taking the lower figure

On the official [Hilton Garden Inn Montreal Airport page](https://www.hilton.com/en/hotels/yuldhgi-hilton-garden-inn-montreal-airport/?id=1), the hotel-policy area showed C$100 for up to four nights and C$175 for five or more, whereas the AI-organized FAQ reported C$75 and C$150 for those ranges. The difference is C$25 at either duration. The page by itself does not resolve which a specific booking will be charged. Capture both statements with date and source; verify the fee and eligible room with the hotel or booking channel rather than silently choosing the smaller amount.

## 4. Use a hotel-price export for the initial shortlist only

[TubeText's Google Hotels API](https://apify.com/tubetext/google-hotels-scraper/input-schema) accepts destination/date/adult-count/currency searches, including free-text destination searches, and optional booking offers. Its [output](https://apify.com/tubetext/google-hotels-scraper/output-schema) documents price snapshots, property identifiers, website links and optional vendor/room information. It does not document dedicated pet-species/count/weight eligibility, pet fee calculations, or confirmation of actual pet-room inventory. A free-text pet-friendly search is a discovery query, not proof of an enforced eligibility filter.

Maintain a separate source-backed eligibility and fee table keyed to the same property and specific room/rate. Compare the final stay quote with the pet fee included exactly once. Check [current Actor prices](https://apify.com/tubetext/google-hotels-scraper/pricing) before running.

*TubeText maintains this static guide. The policy examples are publicly documented; the price comparison uses fictional room quotes. No availability check, hotel contact, reservation or paid Actor run was performed.*
