# Compare a per-item grocery price with a price per kilogram

When one shop prices produce per piece and another per kilogram, the piece price alone can't tell you which is cheaper by weight. Use the weight for that exact product or variant. If the shop gives a range, calculate a range and check whether the ranking can flip.

[Google Merchant Center's unit-pricing documentation](https://support.google.com/merchants/answer/6324455) distinguishes the measure in the offer from the [base used to display a unit price](https://support.google.com/merchants/answer/6324490). A count is not a weight. Changing the display base doesn't supply the missing conversion.

## Fictional example: same variety and destination

| Offer | Observed price | Weight evidence | Comparable unit price |
| --- | --- | --- | --- |
| A | $1.50 per piece | Seller says 110–140 g per piece | About $10.71–$13.64 per kg |
| B | $12 per kg | Sold by measured weight | $12 per kg |
| C | $1.35 per piece | No weight shown for this variant | Unknown |

For A: divide $1.50 by the weight in kilograms. The order reverses at **125 g**: below it B is cheaper per kg; above it A is cheaper. Don't rank A ahead of B using the best-case weight, and don't rank C first just because it has the lowest piece price.

Store the price and original unit, the weight evidence and its source, and the resulting range separately. Label seller estimates as estimates, not scale readings. If only the actual checkout weight answers your question, wait for it rather than calling a rough estimate the final price. Compare prices before delivery or include destination-specific delivery consistently; don't mix the two.

If both offers already specify fixed quantities in the same dimension, use [the fixed-volume comparison](google-shopping-normalize-volume-price.md). This is a static example, not a live checkout, scraped weight, or Actor run.
