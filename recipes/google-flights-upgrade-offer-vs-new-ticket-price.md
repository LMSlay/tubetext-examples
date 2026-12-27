# Compare a post-booking cabin upgrade with a new flight quote

A cabin can appear as an offer for an existing ticket without appearing in a new-ticket search for the same journey. This is not proof that a fare scraper is missing a purchasable ticket.

In a [December 2025 traveler discussion](https://www.reddit.com/r/Flights/comments/1px4rvn/), a family reported that Lufthansa offered a Premium Economy upgrade after an Economy booking, even though they could not find Premium Economy as a new booking for their multi-leg journey. The actual inventory, fare rules and eventual purchase were not verified. Do not diagnose a specific booking-class restriction from this report.

## Two different products

- **New ticket quote:** a fare for a passenger count, routes, dates, cabin request, fare conditions and seller at the time of search. [Google Flights](https://support.google.com/travel/answer/2475306?hl=en) sends travelers to the airline or travel agent for the transaction.
- **Upgrade offer:** a separate offer attached to an existing ticket. [Lufthansa's Premium Economy upgrade page](https://www.lufthansa.com/ie/en/upgrade-premium-economy-class) says its fixed-price offer is conditional on availability, a confirmed booking and issued ticket, qualifying flight(s) and other conditions. It checks the existing booking; the original ticket's rebooking, refund and baggage terms generally remain. An upgrade offer may cover selected flights rather than the whole trip.

A missing new-ticket quote means **not observed with this search**, not zero price, guaranteed sold-out cabin or a promise that an upgrade is available.

## Compare the cash you would spend from today

Use your own booking information and the actual seller's confirmation. These amounts are **fictional group totals in USD**, not real airline prices.

| Item | Example A | Example B |
|---|---:|---:|
| Economy already paid | 1,200 | 1,200 |
| Confirmed extra upgrade cost | 350 | 350 |
| New Premium Economy ticket price | 1,400 | 1,400 |
| Confirmed net refund on cancellation of old ticket | 800 | 1,100 |
| Additional cash to upgrade | 350 | 350 |
| Additional cash to replace old ticket (new ticket minus net refund) | 600 | 300 |
| Total net trip spend if upgraded | 1,550 | 1,550 |
| Total net trip spend if replaced | 1,800 | 1,500 |

In A, upgrading costs $250 less additional cash. In B, replacing costs $50 less additional cash **only if** the new quote and net refund are actually available and the two options cover the same passengers, itinerary, fare conditions and desired cabins. If the refund is unknown, do not assume it equals the original price. If no new fare is observed, leave the replacement total unknown. If the airline lists *total after upgrade* rather than the additional fee, do not add the original fare a second time.

Before any change, compare the cabin on each flight segment, seller, fees and baggage; see the [mixed-cabin checklist](google-flights-mixed-cabin-vs-longest-segment.md). Verify whether the original ticket's separate conditions remain and whether the quoted refund is cash or credit; only confirmed usable value belongs in a comparison, and keep credit separate from cash. Do not cancel an existing ticket solely because a public search returned a lower price.

## Where public fare data helps

[TubeText Google Flights Scraper](https://apify.com/tubetext/google-flights-scraper) can compare public new-ticket fare snapshots. Its [input options](https://apify.com/tubetext/google-flights-scraper/input-schema) include route, dates, adults, currency and `cabin` (including `premium_economy`). Match all of those inputs, preserve the observation time, and record an empty result as unknown. One-way `bookingOptionsForTop` can optionally return sellers for a limited subset. Multi-city results show first-leg options with whole-trip prices; they are not verified per-leg cabin inventories.

The Actor does not access a private reservation, determine upgrade eligibility, establish a cancellation refund or book flights. Enter booking references only in an authorized airline or agent channel, not in a public dataset. Check [current Actor pricing](https://apify.com/tubetext/google-flights-scraper/pricing) before using it.

This is a static comparison worksheet, not a live fare lookup or an actual ticket change.
