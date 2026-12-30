# Compare a Marriott Free Night Award with cash and point top-up

A cheaper hotel cash quote and a hotel award certificate answer two different questions. A certificate is not a fixed amount of cash or a pool of transferable points. It may expire, and the room must be eligible for redemption.

## Check the certificate and the exact room

The [Marriott Bonvoy terms](https://www.marriott.com/loyalty/terms/default.mi), section 3.3.c, allow a Free Night Award to be supplemented with up to 25,000 points for an eligible standard room. Unused certificate capacity is lost rather than paid back in points. The account's expiry is specific to the award; the terms specify 11:59 p.m. Eastern US Time on that date and no extension. The [booking instructions](https://help.marriott.com/s/article/book-free-night-award) also require that an award remain valid at check-in; making a reservation before its expiry is not sufficient.

These awards have brand and room restrictions and cannot be treated as part of the separate five-night points-only discount. Confirm the precise award conditions in your own account before relying on a candidate.

## Compare matching stays

Use the same hotel, local check-in and check-out dates, occupants, room and cancellation terms, with cash totals in one currency. Check actual availability and extra charges for both offers. Look up the award rate for that exact standard room separately.

Fictional example: a member owns one 35,000-point Free Night Award and sufficient points for an eligible top-up. Assume the dates are within the award's validity, and the cash totals and remaining award charges shown here have already been matched. All figures below are invented for this calculation.

| Case | Award rate | Cash checkout | Cash due with award | Extra points needed | Result |
| --- | ---: | ---: | ---: | ---: | --- |
| A | 28,000 | $180 | $20 | 0 | Eligible if confirmed; 7,000 unused certificate capacity lost |
| B | 55,000 | $265 | $20 | 20,000 | Eligible if confirmed |
| C | 61,000 | $300 | $20 | 26,000 | Above the top-up ceiling |
| D | 35,000 | $220 | unknown | 0 | Do not rank until actual cash charges are known |
| E | 30,000 | $205 | $20 | 0 | Ineligible if only a premium room is available |

For a 35,000-point award, the highest eligible nightly point requirement under the 25,000-point limit is 60,000, subject to all other terms. A case with a room above that cap is not solved by having extra points. Likewise, an unavailable or ineligible room does not become eligible just because its point price fits.

## Keep the cash savings and point trade-off separate

If the certificate would otherwise expire unused, Case A avoids $160 in cash and consumes no extra points. Case B avoids $245 in cash but consumes 20,000 additional points. With an illustrative personal valuation of 0.6 cents per point, that top-up costs $120 in opportunity value, leaving $125 of cash-equivalent savings before assigning any value to the certificate itself. Case A's corresponding figure is $160. Thus B avoids more cash but A has greater illustrative net savings under that assumption.

The additional points might instead be purchased; if so, use the actual checkout cost rather than this hypothetical valuation. Do not use the number of certificate points as a cashback amount or as proof of what the certificate is worth elsewhere. If the award could be used on a better upcoming stay, include that alternative rather than considering it worthless.

A five-night points redemption is a different offer. Do not stack the Free Night Award with the separate Stay for 5, Pay for 4 calculation without an eligible rule; the published terms exclude Free Night Award stays from that offer.

## Use public pricing as a shortlist, not as a certificate check

The [TubeText Google Hotels scraper](https://apify.com/tubetext/google-hotels-scraper) documents date-scoped public hotel prices, nightly and total prices, and optional booking-site offers. Its [input schema](https://apify.com/tubetext/google-hotels-scraper/input-schema) allows explicit dates, adult count and currency, with optional offer details and a stay-length-aware calendar. It cannot see your award certificate, its expiry, your balance, private redemption availability, or actual card charges. Check those yourself through the authorized loyalty account and the final booking summary.

Before ranking, check: same property, identical stay, explicit award type, exact expiry and eligible stay date, standard-room availability, top-up cap, enough points, residual charges, actual cash checkout, and any better use for the certificate. Unknown eligibility stays unknown.

Static example only. No booking, award redemption, points purchase, live Actor run or account access was performed.
