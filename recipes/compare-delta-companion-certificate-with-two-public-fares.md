# Compare a Delta Companion Certificate with two public fares

A low public fare for two people is the cash baseline, not a quote for a companion certificate. A certificate can require a different primary fare, taxes for the companion, and inventory in specific booking classes. Compare both actual totals before calling the second ticket free.

## 1. Establish the same public itinerary

For example, the [TubeText Google Flights input](https://apify.com/tubetext/google-flights-scraper/input-schema) supports:

```json
{
  "routes": ["JFK-MIA"],
  "departureDate": "2027-03-12",
  "returnDate": "2027-03-16",
  "adults": 2,
  "cabin": "economy",
  "maxStops": "nonstop",
  "currency": "USD",
  "maxFlightsPerSearch": 10,
  "includePriceInsights": false
}
```

This is an illustrative input, not a live run or a fare quote. The documented price covers the entire party; do not multiply it by two. Match both legs, operating airline, local travel dates, cabin/fare conditions and currency before comparing. The public [output schema](https://apify.com/tubetext/google-flights-scraper/output-schema) gives fare snapshots, not private certificate inventory or eligibility; the optional booking-seller lookup is documented for one-way searches only. Actor start and result charges may apply.

## 2. Check the certificate separately

As of December 31, 2026, [Delta's current US certificate terms](https://www.delta.com/us/en/booking-information/companion-certificates) specify eligible new round trips, with cabin eligibility depending on the card: Platinum covers Main; Reserve also covers qualifying Comfort, Premium Select and First. Basic fares are excluded. Verify eligible operated flights, destination, booking-class inventory and card-specific conditions in the certificate redemption flow. Both travelers must be on the same eligible reservation. The trip must finish by the certificate's own expiry, not just be booked before it.

The published companion government-tax ceiling is $80 for qualifying domestic round trips of up to four segments, or $250 for qualifying international round trips of up to four segments. This is a ceiling, not the actual quote; other extras may apply. The terms also restrict certain routings and promotions. A public fare label does not establish that an actual booking class is eligible.

Record the certificate's availability, matched itinerary, fully priced primary ticket and companion taxes from the airline's own redemption summary. Never collect certificate codes or credentials in a public snapshot.

## 3. Compare all-in costs (fictional USD examples)

Assume identical round-trip flights and baggage needs, no card fee incremental to this decision, and no other payable extras. These are invented prices, not sampled Delta fares.

| Case | Public fare total for two | Eligible primary ticket | Companion taxes | Extras for both on certificate quote | Certificate total | Result |
|---|---:|---:|---:|---:|---:|---|
| A | 480 | 300 | 36 | 0 | 336 | 144 lower |
| B | 420 | 390 | 42 | 0 | 432 | 12 higher |
| C | 500 | unknown | unknown | unknown | unknown | Eligibility not verified |

If both options have different required extras, add each side's own extras before comparing. For public total P, verified primary fare F, quoted taxes T, and respective incremental extras E_public and E_cert:

- Public all-in = P + E_public
- Certificate all-in = F + T + E_cert
- Cash savings = Public all-in minus Certificate all-in (only when eligibility and quote are confirmed).
- Track any incremental annual cost of obtaining the card separately from the marginal trip cost; do not subtract the full card fee twice or assume a certificate is guaranteed.

A redemption checkout that does not show an eligible pair leaves the certificate comparison unknown, even when public fares exist. An expensive eligible fare can make cash tickets the cheaper option. Use the public fare data as a baseline, then verify the private redemption quote yourself before buying. No itinerary, inventory, payment or redemption was tested.

Source: [Delta Companion Certificates, US terms](https://www.delta.com/us/en/booking-information/companion-certificates), [TubeText Google Flights](https://apify.com/tubetext/google-flights-scraper). Check the terms and your specific certificate again when purchasing.
