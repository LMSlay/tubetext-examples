# A hotel's late-cancellation fee may not be its no-show fee

Free cancellation until a stated time answers one question. It does not tell you what will happen if you never arrive or if a late arrival is recorded as a no-show. Read the terms for the exact room and rate, and keep those conditions separate in a comparison.

[Booking.com's connectivity documentation](https://developers.booking.com/connectivity/docs/api-reference/noshowpolicy) shows that a property can set the no-show penalty to the total stay price or use the cancellation fee. For a reservation you already have, read the actual terms on the confirmation; [Booking's Demand API guide](https://developers.booking.com/demand/docs/orders-api/cancellation-policies) explains how the available details change through search and booking. Neither document makes one penalty universal.

## Compare the risk in the same scenario

These are invented two-night offers, with no other charges in the example:

| Quote | Late cancellation after the free deadline | No-show |
| --- | ---: | ---: |
| A, $240 total | $120 (one night) | $240 (whole stay) |
| B, $260 total | $130 (one night) | $130 (same as cancellation in this rate's terms) |
| C, $235 total, summary only | Unknown | Unknown |

A is cheaper if you stay and in this example costs less to cancel late. B exposes you to a smaller no-show charge. C cannot be called the cheapest under either penalty scenario. Missing terms aren't a zero fee. Do not infer the no-show amount by subtracting a deposit from the price or by applying a property's generic policy to every rate.

If your plans include arriving late, check the property's check-in instructions and contact the booking provider or property if necessary. For an existing reservation, check its current terms or the provider's fee preview before cancelling; do not treat a search snapshot as approval for a refund or a change.

[TubeText Google Hotels](https://apify.com/tubetext/google-hotels-scraper) can help shortlist public rate snapshots. This TubeText-maintained example does not claim those rows expose every no-show fee. No live booking or cancellation was made. For a separate check, see [matching cancellation deadlines for the exact rate](google-hotels-compare-cancellation-deadlines.md).
