# Diagnose missing family and premium-cabin flight quotes

An empty flight export does not necessarily mean no flights operate on the route, or that a family cannot travel. A fare search can fail to return prices for a particular passenger mix or cabin even when airline schedules exist.

The [fli-js maintainer's documented observations](https://github.com/TheBoroer/google-flights-mcp/blob/main/fli-js/README.md#search-transport) from September 2026 include fewer rows for a traveller with an infant than for one adult, and a business-class search with a child that produced no rows while adult-only searches produced rows. These are reports for that implementation, not today's fares or results for TubeText. An earlier [fli issue](https://github.com/punitarani/fli/issues/165) also describes premium-cabin round-trip results missing in a specific client, with a linked fix in May 2026.

## Preserve the passenger mix in the search key

For a family pricing workflow, keep the following with every observation:

- Exact route and trip dates, round-trip versus one-way, cabin, stops and market/currency.
- Adults, children, lap infants and seat infants separately, as supported by the search source.
- Observation time, whether the request actually applied those settings, and retrieval state.
- Whether the amount is for the whole party or per person; never assume a missing party price can be derived from the adult price.

If the source cannot accept the exact party composition, label that query unsupported rather than silently replacing a child or infant with another adult.

## Example: missing does not mean sold out

Fictional records below are for the same route/date/market, not live prices or the output schema of an Actor.

| Search | Result | Valid statement |
|---|---:|---|
| 1 adult, business | $1,200 | One adult's observed fare |
| 2 adults, business | $2,550 | Separate two-adult observation |
| 2 adults + 1 child, business | Missing; extraction failed | Unknown family price, not sold out |
| 2 adults + 1 child, economy | $1,800 | Different cabin; not a business-class substitute |
| 2 adults + 1 child, business | Source confirms zero matching offers | No matching offers in that source at that time; not proof of all-airline availability |
| 2 adults + 1 child, business | $4,200 party total | First usable price for the exact request in this example |

The adults-only result is useful as a schedule or investigation reference, not proof that the exact party is bookable at that price. An extraction failure, a verified empty response, a filtered-out result and an unsupported passenger composition are different outcomes. On price alerts, keep the last usable exact-party observation separate from the most recent failed attempt; do not encode a missing price as zero.

## Using fare snapshots

[TubeText Google Flights](https://apify.com/tubetext/google-flights-scraper/input-schema) describes route/date fare snapshots, optional date calendars and price insights. It is not a booking service. Check whether the current interface supports your exact passenger mix before paying for a search; this example does not establish that it does. Confirm the quote at the booking provider before making any purchase, and check the current Actor pricing for all billed result types and start fees.

Published by TubeText Labs. This is a static diagnostic example, not an Actor run, availability guarantee, airline fare quote or booking test.
