# Compare Hyatt hotel rates when a partner property does not waive resort fees

A public hotel-price feed and a loyalty-program checkout answer different questions. A Globalist may receive a resort-fee benefit at an ordinary participating Hyatt while still paying the fee on a cash stay at a participating Mr & Mrs Smith property. Applying the same discount to both can select the wrong hotel.

Checked 2026-12-31. These are illustrative comparisons, not actual rates, booking offers, reservations or verified account benefits.

## Check the program and the booking mode

- Hyatt's [membership comparison](https://world.hyatt.com/content/gp/en/tiers-and-benefits.html) distinguishes points-based free nights from eligible paid rates. The resort-fee benefit on eligible paid rates is for Globalists; lower tiers generally receive it on eligible free night awards.
- The [participating Mr & Mrs Smith FAQ](https://world.hyatt.com/content/gp/en/landing/mr-and-mrs-smith.html?trk=test) is a specific exception: even a Globalist's cash stay does not get the resort-fee waiver there. For a points redemption at a participating property, the resort fee is already reflected in the required points, not a separate charge. Promotional free-night certificates, standard award categories and Points + Cash cannot be assumed usable there. Redeem through Hyatt, subject to availability, for the points-account holder.
- The [Hyatt Regency Maui FAQ](https://www.hyatt.com/hyatt-regency/en-US/oggrm-hyatt-regency-maui-resort-and-spa/faqs) distinguishes resort fees from parking. Do not assume one fee benefit removes unrelated charges.
- Confirm the exact property, stay dates, occupancy, tier at travel time, booking channel, rate and fee breakdown. If program eligibility or the checkout composition is unknown, mark the adjustment unknown instead of subtracting an estimated fee.

## Three-night worked example

Hypothetical USD, identical occupancy and dates. Ignore all other charges only for this fixture; real comparisons must include tax, parking and other required amounts.

| Candidate | Room subtotal | Resort fees shown separately | Confirmed Globalist paid-rate waiver | Modeled cash due |
|---|---:|---:|---:|---:|
| A: ordinary participating Hyatt, eligible rate | 810 | 120 | 120 | 810 |
| B: participating Mr & Mrs Smith, Hyatt-channel eligible rate | 750 | 135 | 0 | 885 |

The unadjusted public totals are 930 and 885, which favor B by 45. After confirmed benefits, A is cheaper by 75. Incorrectly applying the Globalist waiver to both would report B at 750 and reverse the decision.

If A's source total already reflects the waiver, keep 810: subtracting 120 again would manufacture a 690 rate. If B offers a points award requiring 60,000 points for the full stay, a traveler-selected points opportunity cost of 1.4 cents/point yields a modeled value of 840 before other charges. Do not add another 135 cash resort fee to that award, or pretend the 840 is a cash payment. Compare with A's 810 cash total only if award availability, cancellation/refund conditions, dates, room and occupancy actually match. Changing the point value changes the ranking; 810/60,000 = 1.35 cents per point is the illustrative tie.

## Data boundaries

[TubeText Google Hotels](https://apify.com/tubetext/google-hotels-scraper) can provide public nightly/total quotes, currency, dates, occupancy, hotel details, optional booking-site offers and the documented `priceIncludesTaxesAndFees` indicator. Capture the raw quote, source site, retrieval time, offer type and expiry separately. The aggregate tax/fee flag alone does not identify the amount of any particular resort fee or establish a member's waiver, benefit, points requirement, account balance, availability, or final checkout. The price feed is not a private loyalty account or a booking service. Optional offers/calendar results and starts can incur fees; check the current Actor pricing before running it.

A consumer-owned comparison table may retain these independent audit fields:

- public quote and its currency/party/stay basis;
- independently verified resort-fee amount and whether it is already included in the quoted total;
- booking channel, paid/free-night/points-plus-cash mode, property-program classification, traveler eligibility and benefit verification time;
- actual checkout payable cash and points (separate columns);
- optional user-supplied point opportunity cost, clearly labeled as a modeled noncash value.

For a cash quote with a confirmed separately charged fee, add it only when it is not already included, then subtract it once only if the specific waiver applies and has not been reflected at checkout. Neither a missing fee nor a missing eligibility flag is a known zero. Never convert a promotional certificate into points or rank an unavailable award as bookable.

## Static acceptance checklist

1. Match dates, occupancy, currency, rate restrictions and room before comparing.
2. A's unadjusted total is 930.
3. B's unadjusted total is 885.
4. Verified A paid-rate waiver makes total 810.
5. B's Globalist cash waiver is zero under the partner exception; total stays 885.
6. Adjusted A wins by 75; unadjusted B wins by 45.
7. If A already shows 810 after waiver, the adjusted value stays 810.
8. If A is not on an eligible rate, don't apply the paid-rate waiver.
9. If A's tier or eligibility is unknown, hold the adjusted rank.
10. If the fee is known but inclusion in the raw total is unknown, hold the adjusted rank.
11. B's 60,000-point award at 1.4 cents/point values to 840, without a separate resort fee.
12. At 1.35 cents/point, the 60,000-point award and 810 cash candidate tie in the simplified model.
13. Do not assume a Mr & Mrs Smith promotional certificate or Points + Cash offer can be redeemed there.
14. Parking and other charges remain separate from the resort-fee adjustment.
15. Unknown award availability is not a confirmed booking or a payable rate.
16. The public rate feed cannot establish the traveler’s private eligibility; no API, Actor or booking was executed for this example.

The check helps travel analysts avoid a double-counted fee or a misapplied loyalty discount. Confirm current program terms and the final quote before making a purchase.
