# Hotel confirmation omits a child or extra bed: reconcile the booking before arrival

A hotel search can accept two adults and a child, yet the selected room or final confirmation may describe a different guest count. Even a correct guest count does not prove that a cot, an extra bed or breakfast has been reserved.

This checklist distinguishes the guest allocation and individual entitlements. It is not a booking engine, a way to bypass occupancy rules or a guarantee of refunds.

## Track four records, not one price

| Stage | What to retain (privately, where authorized) |
|---|---|
| Search | Property, check-in/out, exact adults and children's ages, rooms, occupancy request, currency and observation time |
| Selected offer / preview | Exact room and rate identifiers when available, allocated adults and child ages in each room, occupancy warnings, complete price and payment schedule |
| Booking confirmation | Same property, dates, room(s), actual confirmed guest mix, inclusions, requests and any amounts payable later |
| Property response | Written acceptance for the exact party and each required bed/cot/meal, updated confirmation if needed, costs, availability and cancellation terms |

Distinguish a missing field from a known empty allocation. Keep the private booking ID and correspondence out of public examples. If the confirmation omits a traveler, contact the booking provider/property through official channels to reconcile the true group before arrival. Don't change or omit ages to force a cheaper offer.

## Why these fields differ

[Agoda's partner documentation](https://partnerhub.agoda.com/how-do-i-set-up-room-occupancy-child-rate-and-age-groups-and-extra-beds/) distinguishes base occupancy, additional guests, room totals, adult/child combinations, extra beds, cots and breakfast charges. A cot allowance is not an actual confirmed cot reservation; its charge can be requested separately at check-in.

[Booking.com Demand API occupancy documentation](https://developers.booking.com/demand/docs/accommodations/occupancy-allocation) distinguishes static room limits, product-level availability and validation of the exact room allocation. Before a booking, the authorized API's preview can return an occupancy mismatch and identify guests who are not covered. [Child policy documentation](https://developers.booking.com/demand/docs/accommodations/child-policies) also separates age restrictions from child pricing. It says to preserve actual ages throughout the booking flow.

The property policy, quote and actual reservation must refer to the same room and dates. An age-based free-stay rule does not prove the room has capacity, includes breakfast or can accommodate another bed.

## Examples from public reports

- [One October 20 Agoda customer](https://www.reddit.com/r/FilipinoTravel/comments/1xara49/) reports entering a one-year-old infant but receiving a confirmation for two adults only, with a capacity-exceeded warning. The customer contacted the hotel; the final outcome is unknown. A [crosspost](https://www.reddit.com/r/hotels/comments/1xarhdj/) is the same case, not a second booking.
- [A May 8 Booking.com discussion](https://www.reddit.com/r/Bookingcom/comments/1t77wmn/) describes searching for two adults and a toddler and receiving a room option for only part of the party. The poster planned to check directly with the property; the final stay is unknown.
- In [UK Financial Ombudsman decision DRN-2138591](https://www.financial-ombudsman.org.uk/decision/DRN-2138591.pdf), a customer paid for a room with two queen beds and had a five-person party on the confirmation. The extra bed had not been confirmed or paid. The hotel could not provide another bed; the card dispute was declined. This illustrates why a request, the room type and an accepted entitlement need separate records; it does not establish the outcome of other disputes.

- [UK Financial Ombudsman decision DRN-3821142](https://www.financial-ombudsman.org.uk/decision/DRN-3821142.pdf) records a paid £230 four-person booking where a two-person room was supplied; the travel agent acknowledged a room-type mapping issue. A second room was supplied for the last two nights. The decision required a £115 refund plus applicable interest; actual refund receipt is not established here. The key operational issue is whether the booked product survived the provider-to-property handoff.

## Worked checks (synthetic, not actual hotels)

| Booking facts | Required classification |
|---|---|
| Requested 2 adults + child 1; confirmation explicitly 2 adults only, capacity warning | Guest mismatch; stop and reconcile |
| Requested 2 adults + child 5; confirmation has 3 guests but no ages or allocation | Not enough information; verify the actual group |
| Exact allocation confirmed, room sleeping capacity 3, 3 guests, child expressly free in existing bed | Guest allocation consistent; still check bed/meal terms |
| 5 guests listed, room has 4 sleeping places, extra bed requested only | Bed not confirmed; verify suitable arrangement |
| 3 guests confirmed, child stays free, breakfast includes 2 adults only | Child breakfast separate, not free by inference |
| 2 rooms, request ages 2 and 8; each room confirmation has only one adult and missing child ages | Missing per-room allocation; verify |
| 2 adults, hotel says one cot for child but confirmation marks cot subject to availability | Cot request only; not guaranteed |
| 2 adults + child; hotel gives revised written confirmation for full party, exact room and required bed | Reconciled on the provided evidence, still follow rate/inclusion terms |

For a toy price comparison, suppose two adults and one child have a two-night booking of $200 total. Child breakfast is separately confirmed to cost $8 per day and an accepted cot costs $10 per stay. If neither is included in the $200 and two breakfasts are actually used, the additional amount is $26 and the complete cost is $226. If breakfast is already included, do not add it again. If a required charge is unknown, leave the complete total unresolved.

## Use public data for discovery; validate with the booking provider

[TubeText Google Hotels](https://apify.com/tubetext/google-hotels-scraper/input-schema) supports dates, adult guest count and currency with public nightly/total rates and optional offers. The published input schema does not show a child-age array or room-level allocation. Do not enter children as adults merely to imitate a family search. Public price records cannot validate a private reservation or prove availability for the exact family.

[TubeText Agoda Reviews](https://apify.com/tubetext/agoda-reviews-scraper/output-schema) can help surface reported family-related room or meal issues using review text, traveler type, room and stay timing. Reports are not the current room policy, booking confirmations or a denominator of all reservations. Use them to inform questions, not to grant entitlement.

For reconciliation, use the actual booking confirmation, authorized transaction details, property confirmation and, when available through a permitted integration, the provider's official preview or modification procedures. Keep identifiers, dates, currency and exact party consistent; never label an unverified inclusion as booked.

This is a static checklist. No hotel booking, live Actor, private reservation, payment or accommodation modification was performed.
