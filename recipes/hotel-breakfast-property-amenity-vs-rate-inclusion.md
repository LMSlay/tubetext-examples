# Compare hotel breakfast prices without mistaking an amenity for an included meal

“Breakfast available” at a hotel doesn’t tell you whether the exact offer includes breakfast. Check the meal plan for the room and rate you’re comparing, and check whom it covers. [Booking.com’s partner API documentation](https://developers.booking.com/demand/docs/migration-guide/v3/migration-faqs) places this information under the bookable product’s `policies.meal_plan`, not in a property-wide breakfast flag.

## Work out the break-even price per meal

In this fictional example, two adults book two nights in the same room. Assume the rates have the same payment, cancellation and tax terms. The breakfast rate explicitly covers both adults on both mornings.

| Option | Stay cost | Four breakfasts |
| --- | ---: | ---: |
| Room only | $360 | $12 each, $48 total |
| Breakfast included | $394 | Included in the $394 |

The breakfast plan costs $34 extra, or **$8.50 per included meal**. If the two adults will have all four paid meals, the breakfast rate is $14 cheaper than room-only plus breakfast ($408). If they’ll only eat breakfast at the hotel on one morning, the room-only offer plus two meals totals $384 and is cheaper. There is no single winning room price without the meal assumption.

- Match dates, room, seller, currency and occupancy first. Verify meal coverage for adults and children and any taxes or service charges on the meal. If the rate doesn't say, leave coverage or price unknown, not zero.
- Keep “available at the hotel,” “can add at checkout,” and “included for these guests” separate in your notes.
- Use [TubeText Google Hotels snapshots](https://apify.com/tubetext/google-hotels-scraper/output-schema) as a shortlist when helpful. They don’t establish product-level meal coverage or final checkout terms. Follow the seller link for that exact rate. No checkout, partner API or Actor was used here.

See also [why two prices for the same room can be different offers](hotel-room-type-vs-rate-plan.md).
