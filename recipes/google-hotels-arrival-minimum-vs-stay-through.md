# Check arrival-date and stay-through minimum nights before calling a hotel sold out

If a Thursday–Saturday search shows no rate but Thursday–Sunday shows a rate, the missing two-night quote is **not proof the hotel is sold out**. A rate can require a minimum number of nights, and the date to which that rule applies matters.

[Google's hotel availability documentation](https://developers.google.com/hotels/hotel-prices/dev-guide/ari-availability-message) separates two kinds of minimum:

- **Arrival-date minimum:** applies to stays that check in on the rule's date.
- **Stay-through minimum:** applies to stays that include the rule's night, even when check-in was earlier. Checking out Friday does not include Friday night.

Assume a fictional hotel, same room and rate plan, and only one rule: a three-night minimum on Friday. Assume inventory and all other conditions are unchanged.

| Search | If Friday is an arrival-date rule | If Friday is a stay-through rule |
| --- | --- | --- |
| Thu–Sat, 2 nights | Not blocked by this rule; check-in was Thursday | Blocked; the stay includes Friday night |
| Fri–Sun, 2 nights | Blocked | Blocked |
| Thu–Sun, 3 nights | Not blocked by this rule | Not blocked by this rule |

When checking a real missing rate, hold occupancy (including child ages), room count, currency, booking site, and rate plan constant where visible. First vary the departure date while holding check-in constant, then vary the arrival date to see which nights are included. Log the exact searched dates and when you observed the offers. Different date pairs can have different inventory, packages, or other restrictions, so the pattern is a clue, not a diagnosis.

Property operators can check the actual rate-plan restrictions and available inventory in their source system. If you only have public snapshots, write “no quote observed for those dates,” not “sold out” or “three-night minimum confirmed.” [TubeText Google Hotels](https://apify.com/tubetext/google-hotels-scraper) can collect observed hotel prices and optional booking-site quotes for supported searches. It does not establish which private restriction caused a missing quote. The table is synthetic; no Actor was run and no booking was made.
