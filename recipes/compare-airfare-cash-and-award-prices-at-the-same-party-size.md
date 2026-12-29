# Compare airfare cash and award prices at the same party size

The cheapest cash fare in a flight calendar and the cheapest miles redemption are not interchangeable results. Compare an exact flight, cabin, party size, and applicable conditions at a common observation time before calculating the cash saved by an award. A one-passenger award result is not evidence that a whole party can book that award at the same price.

[American Airlines' award travel page](https://www.aa.com/pubcontent/en_US/aadvantage-program/use-miles/american-airlines-flights.html) explains that its awards require miles plus applicable taxes and airline-imposed fees and that the actual fee appears when searching an itinerary. Its [AAdvantage FAQ](https://www.aa.com/pubcontent/en_US/aadvantage-program/answers-support/aadvantage-faq.html) describes partner fee differences, eligible cash-and-miles travel and arranging awards for multiple passengers. These are examples of program-specific conditions, not universal rules.

## Fictional matched-party example

Assume two adults, identical date/flight/cabin, equivalent checked-bag inclusion and comparable restrictions. These are made-up snapshots, not bookable quotes or valuations recommended by a loyalty program.

| Search | Full-party result | Cash component | Status |
|---|---:|---:|---|
| Public cash fare for two | $620 | $620 | Example cash quote |
| One-passenger award search | 15,000 miles | $35 | One traveler only; does not establish two awards |
| Two-passenger award search | 44,000 miles | $90 | Example matched award quote |

Doubling the solo award gives 30,000 miles + $70, but that is not the separately observed two-person result. Where the full-party award is missing or not eligible, keep it unknown rather than multiplying one result. Record the award program as well: different mileage currencies are not automatically interchangeable.

For the fictional two-passenger award, the cash avoided is $620 − $90 = $530. The break-even value of surrendering 44,000 miles is $530 / 44,000 = about **1.20 cents per mile**. Cash outlay remains $90, not $0.

If a traveler uses an illustrative opportunity-cost assumption of 1 cent per mile, the award's cash-equivalent cost is $90 + $440 = $530, $90 below the cash fare. At 1.4 cents per mile, it becomes $90 + $616 = $706, $86 above the cash fare. Do not treat those assumptions as a point-market price, cash refund value or recommendation to buy miles. Taxes and carrier surcharges already in the cash component must not be added twice.

## Comparison workflow

1. Keep the exact route/date/flight numbers, cabin per segment, seller, passenger count/ages, currency and observation timestamp. Save the matched full-party quote, not the cheapest single-seat row.
2. Record the award program, required miles, all cash fees and separately verified eligibility and availability. Compare change/cancellation, baggage, seat and rebooking conditions as applicable.
3. For comparisons involving multiple award bookings or transferring points, check the actual availability, program terms, transfer rules and complete party price. Do not assume that a seat is held or a transfer can be reversed.
4. If relevant, keep mileage earning on a cash fare and other loyalty effects separate, using verified eligibility and a declared assumption. No unknown value is zero by default.
5. Recheck the final seller/program quote before purchase; a snapshot does not reserve anything.

[TubeText Google Flights Scraper](https://apify.com/tubetext/google-flights-scraper) documents publicly displayed flight prices, route/date comparisons and calendars; its [output schema](https://apify.com/tubetext/google-flights-scraper/output-schema) describes party-level totals and booking options. Use that as a cash-fare baseline, not evidence that airline-specific award seats, a member's miles balance, private eligibility or award fees are returned. Bring a separately verified program quote into your own comparison.

**Scope:** Static synthetic example only. Twelve arithmetic assertions checked party-size mismatch and break-even comparisons. No account, award availability, point transfer, fare purchase, Actor run or actual redemption was tested.
