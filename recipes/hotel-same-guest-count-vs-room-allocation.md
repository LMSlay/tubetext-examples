# Compare hotel quotes with the same room-by-room guest allocation

“Two adults, two children, two rooms” can describe different sleeping arrangements. If a seller changes which guests share a room, a lower price may be for an arrangement that won't work for the group.

[Booking.com's Demand API search guide](https://developers.booking.com/demand/docs/accommodations/search-for-available-properties) separates total guests and room count from optional room-level allocation. Each room can have its own adult count and child ages. The allocated adult count, child ages (including repeats) and room count must match the request totals. [The occupancy guide](https://developers.booking.com/demand/docs/accommodations/v3.2/occupancy-allocation) also distinguishes search availability from validation of the exact products and guests.

## Check a fictional two-room stay

The party is two adults and two children, ages 8 and 12, and two identical rooms are offered. For this example only, each room accepts one adult plus up to one child.

| Room 1 | Room 2 | Allocation matches the party? | Fits these two rooms? |
| --- | --- | --- | --- |
| Adult + age 8 | Adult + age 12 | Yes | Yes |
| Adult + ages 8 and 12 | Adult | Yes | No: room 1 exceeds its child limit |
| Adult + age 8 | Adult + age 8 | No: age 12 was lost | No: correct the request first |

Compare both quotes on identical dates, currency, room products and allocation. If one seller can quote only a pooled guest count and doesn't show the final layout, treat the layout as unverified. Check the selected room products on the seller page before relying on the total. Keep each allocation attached to its room product; do not freely swap assignments between different room types.

[TubeText Google Hotels Scraper](https://apify.com/tubetext/google-hotels-scraper) documents observed hotel prices. This example does not claim that the Actor exposes Booking.com's private allocation API or validates a booking. The three fictional rows were checked locally; no live booking or Actor was run.
