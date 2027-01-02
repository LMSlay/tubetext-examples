# Check Expedia OneKeyCash flight redemption before comparing cash prices

A reward balance is not automatically a discount on every airfare shown by a metasearch engine. If you have $200 in OneKeyCash and see a $240 Expedia fare, subtracting $200 and ranking it as a $40 ticket is incorrect.

The US [Expedia One Key terms](https://www.expedia.com/one-key-terms), sections 18.5.1–18.5.2 and 18.5.6, distinguish eligible air bookings from prepaid hotel bookings. To redeem for a flight, your available balance needs to cover the total ticket cost including mandatory fees and tax, the airline and offer must qualify, and add-ons outside the fare (including paid seats and luggage) are not covered. An eligible prepaid hotel can use a smaller balance as part payment. Other rules apply to packages and pay-at-property offers. Check eligibility for the specific booking, not just the brand or headline price.

## Example: same trip, same traveler, hypothetical USD prices

Suppose the traveler already has $200 of available OneKeyCash and needs one checked bag. These are independent alternatives, not simultaneous uses of the same balance:

| Alternative | Ticket or stay total | Extra cost | OneKeyCash applied | Cash due across booking and extras | Remaining balance |
|---|---:|---:|---:|---:|---:|
| Expedia eligible flight A | $240 | $35 bag | $0 | $275 | $200 |
| Expedia eligible flight B | $195 | $45 bag | $195 | $45 | $5 |
| Other seller C, same dates | $185 | $35 bag | $0 | $220 | $200 |
| Expedia eligible prepaid hotel | $240 | $0 | $200 | $40 | $0 |
| Same hotel pay at property | $240 | $0 | $0 | $240 | $200 |

For flight B, the example assumes the bag can be purchased separately after booking, at the quoted $45. Check carrier baggage rules and the later purchase price; including that optional item in the redemption checkout may block redemption. The traveler needs $195 available for the ticket, not $240 including the optional bag. If $195 is still pending or the carrier does not qualify, the $45 cash scenario is not available.

The rewards used are not free cash. If you personally value each reward dollar at $0.80 because you expect to use it on a future eligible trip, B's illustrative economic cost is $45 + $195 × 0.8 = $201. If you value it at face value, B costs $240 economically, making C's $220 cheaper. Compare cash due and reward consumption separately. The choice also depends on dates, fare conditions, cancellation rules and service.

## Check before trusting a fare alert

- Match origin, destination, actual itinerary, dates, party size and fare terms. Capture the full ticket amount, bag cost, currency, provider, and timestamp.
- Check signed-in checkout eligibility and available balance, not earned/pending credit or a screenshot of a generic rewards offer. If payment with OneKeyCash is absent, retain the cash price and mark redemption unverified.
- Don't count future hotel earnings as a balance available for a flight today. Under the US rules ordinary flight bookings do not themselves earn OneKeyCash; eligible completed flights can count toward tier progress separately.
- For a package, confirm the actual redemption on each eligible portion at checkout. Don't assume an eligible hotel portion unlocks partial redemption for the flight.

[TubeText Google Flights](https://apify.com/tubetext/google-flights-scraper) documents public route/date fare snapshots; [Google Hotels](https://apify.com/tubetext/google-hotels-scraper) documents hotel price snapshots and optional booking-site rates. They can supply cash-price candidates, not private rewards balances, account eligibility, add-on prices, confirmed fares or the merchant's actual checkout.

Illustrative arithmetic only: no actor run, login, balance inspection, redemption or booking was performed.
