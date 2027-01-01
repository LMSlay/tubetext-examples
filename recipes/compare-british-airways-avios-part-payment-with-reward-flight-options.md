# Compare British Airways Avios part payment with Reward Flight options

A checkout with both cash and Avios is not necessarily an award ticket. Classify the booking before comparing how much currency and how many points it consumes.

## Identify the booking type

British Airways describes [Avios part payment](https://www.britishairways.com/content/the-british-airways-club/avios/spending-avios/part-payment) as a reduction to an eligible regular ticket or holiday's cash price, with Avios and tier-point earning retained under the applicable rules. Its [earning guidance](https://www.britishairways.com/content/en/us/the-british-airways-club/avios/collecting-avios/flights) distinguishes part-paid eligible cash tickets, whose qualifying ticket price is evaluated before the Avios discount, from Reward Flights, which do not earn regular flight Avios.

[Reward Flights](https://www.britishairways.com/content/en/us/the-british-airways-club/avios/spending-avios/reward-flights) use an Avios redemption plus a currency amount for charges and may present alternative Avios-and-money choices when available. These alternative award choices are not a discount to a regular cash ticket. Award availability and program limits differ from ordinary public seat availability. The [Club conditions](https://www.britishairways.com/content/the-british-airways-club/about-the-club/conditions-of-use) also specify eligibility for Reward Flight Saver (including recent earning activity) and applicable cancellation terms.

## Synthetic worked example

Assume one traveler, identical flight/date/cabin, currencies USD, comparable baggage and all mandatory amounts. Assume an eligible cash booking would earn a hypothetical 3,000 Avios and both cash options have the same earnings, with no incremental bonus. Assume zero flight Avios on the award options. These invented quotes are not current BA pricing; ignore status earning value, refunds and other differences for the arithmetic only.

| Booking option | Cash outlay | Avios spent | Avios earned upon eligible completion | Modeled net Avios use |
|---|---:|---:|---:|---:|
| A: public cash fare | $500 | 0 | 3,000 | -3,000 |
| B: cash fare with part payment | $400 | 15,000 | 3,000 | 12,000 |
| C: Reward Flight | $200 | 40,000 | 0 | 40,000 |
| D: same Reward Flight, alternate Avios-and-money | $260 | 30,000 | 0 | 30,000 |

Cost equivalent under an explicit personal Avios opportunity-value assumption is cash outlay + (Avios spent − eligible earned Avios) × value per Avios. Actual outlay remains the cash column. Earnings are not an immediately redeemable payment at checkout.

| Opportunity value per Avios | A | B | C | D |
|---|---:|---:|---:|---:|
| $0.005 | $485 | $460 | $400 | $410 |
| $0.010 | $470 | $520 | $600 | $560 |
| $0.015 | $455 | $580 | $800 | $710 |

The marginal comparison A→B saves $100 and consumes 15,000 more points; break-even is about 0.667 US cents per point. D→C saves $60 for 10,000 extra points, or 0.60 cents. More points for less cash is not automatically a better redemption.

If the user has only 35,000 points available, C cannot be selected without additional eligible points even though it looks cheapest at half a cent. D is an available-balance candidate only if the award seat and terms are separately confirmed. Do not count the 3,000 expected future earnings toward today's payment.

## Twelve booking-level checks, plus cancellation

- [ ] Record origin, destination, flight numbers and dates.
- [ ] Match cabin and fare eligibility.
- [ ] Match traveler count and currency.
- [ ] Check baggage, fees and required extras on each quote.
- [ ] Label cash, cash part payment, and award options separately.
- [ ] Check full cash total rather than just the allocation for taxes.
- [ ] Capture each available award points/currency option separately.
- [ ] Check the actual redemption balance without assuming a transfer.
- [ ] Verify any Reward Flight Saver eligibility.
- [ ] Record the program's eligible earnings and tier-point rules.
- [ ] Keep projected earnings separate from points spendable today.
- [ ] Declare the value assumption and include a sensitivity comparison.
- [ ] Read route-specific change/cancellation conditions; don't transfer regular fare terms to the award or vice versa.

[TubeText Google Flights Scraper](https://apify.com/tubetext/google-flights-scraper) can provide public cash-fare snapshots to use as a baseline. It does not provide a member's private Avios balance, available reward seats, account-specific part-payment options, eligibility, final payment, or actual earned points. Verify those separately with the airline. This is a static comparison worksheet, not a booking or an Actor run.
