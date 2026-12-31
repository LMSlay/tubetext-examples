# Check Air Canada's one-wallet-per-reservation rule before comparing fares

Two travelers may have credits in two different AC Wallets. Adding both balances and subtracting the sum from one two-passenger fare can understate the money due at booking.

Air Canada's [credit options and AC Wallet terms](https://www.aircanada.com/ca/en/aco/home/book/payment-methods/credit-options.html) distinguish the wallet from vouchers and gift cards. An eligible wallet holder can purchase travel for another person, but the balance cannot be moved into the other person's wallet. One reservation can use credit from only one wallet, in combination with an accepted additional payment method. Credits must be applied before expiration; the flight may take place later. Earlier-expiring available credits are applied first.

## Synthetic two-person comparison in CAD

Both people intend to travel together on the same eligible Air Canada flights. Assume traveler A has $150 available (including $120 that expires soon); traveler B has $100 available in a separate wallet. The purchase is before the expiry. Prices below are invented, and all booking paths are assumed to have the shown ticket terms except where noted.

| Option | Total quoted fare | Wallet applied | Cash due now |
| --- | ---: | ---: | ---: |
| Direct, one reservation, A's wallet | $400 | $150 | $250 |
| Direct, one reservation, B's wallet | $400 | $100 | $300 |
| Agency quote, assume AC Wallet unavailable | $370 | $0 | $370 |
| Separate direct quotes, independently verified at $205 each | $410 | $150 + $100 on separate reservations | $160 |

The first option does not cost $150 in new cash, because it cannot combine both wallet balances. The fourth option is not automatically preferable: the total airfare is $10 higher, it consumes $100 more existing credit, and separate reservations can complicate group servicing and disruption handling. Verify both quotes and the implications of splitting before changing the booking structure.

If A's $120 expires before the purchase, A's remaining $30 would leave $370 cash on the same $400 eligible reservation. If A buys before expiry for an available later flight, the travel date itself does not invalidate the credit. Do not infer from the amount alone whether a credit expires; eligible regulatory compensation and some credited taxes or charges may have different validity.

## Keep restricted purchases and cancellation consequences visible

- Wallet credits cannot cover the cash component of an Aeroplan flight reward or partner products such as travel insurance. Air Canada documents eligible direct flight and some ancillary purchases, including eligible seat selection; verify the exact channel, itinerary and service.
- Don't assume a cheaper agency fare can use the wallet. Air Canada's terms list eligible channels and restrictions including package bookings and certain group bookings.
- A booking paid with AC Wallet and another payment method can have an important cancellation consequence: the credit-option terms say the canceled eligible value goes back into the wallet used, not split into a cash refund to the alternate payment method. For a fictional $400 eligible ticket with $150 wallet and $250 card, and assumed no deductions under the applicable cancellation terms, all $400 can become wallet credit. Check the actual fare and any applicable refund rights before deciding; this is not a general rule for every cancellation or airline disruption.
- Keep the purchase time, available balance and expiry, booker/payment wallet, passenger count, currency, seller, applicable fare and refund terms, and amount of existing credit used separate from the new cash cost. Do not log wallet credentials.

Use the [TubeText Google Flights Scraper](https://apify.com/tubetext/google-flights-scraper) for comparative public fare observations at the intended party size, then verify a private wallet and a direct payable quote independently. It cannot report a traveler's private credits, final payment eligibility, refund rights or separate-reservation protection.

This is a static financial comparison, not a verified account balance, live quote, booking, cancellation or redemption.
