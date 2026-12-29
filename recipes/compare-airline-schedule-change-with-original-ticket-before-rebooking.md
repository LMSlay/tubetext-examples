# Compare an airline schedule change with the original ticket before rebooking

A flight search is useful for finding replacements, but a cheap new fare does not tell you whether you can recover the money from the old ticket. Keep these two questions separate.

## Start with the booking evidence

For itineraries subject to US Department of Transportation refund rules (to, from or within the US), compare your original ticketed itinerary with the airline's notified change, not two public search results. DOT's refund guidance identifies departures moved earlier by at least three hours (domestic) or six hours (international), and final arrivals postponed by the same respective thresholds. Other qualifying changes can include switching the origin or destination airport, adding connections or an involuntary cabin downgrade; additional accessibility protections apply. A cancellation is a separate qualifying event. Check the current guidance and the actual itinerary.

Record the original and revised:

- Airport codes, calendar dates and time zones at the trip endpoints.
- Original and replacement flight numbers and connection count.
- Ticketed cabin, accessibility needs, and the airline's specific offer.
- Whether the traveler accepted a replacement or compensation, or chose not to travel; do not assume a refund is automatic for all choices.

## Synthetic timing examples

Assume dates are unchanged and departure/arrival times are compared in each endpoint's local zone. All substitutions are airline-initiated for these examples, and no other qualifying changes are assumed unless listed.

| Trip | Original | New | Change | Timing screen |
|---|---|---|---|---|
| Domestic, departure | 10:00 | 07:00 | 180 min earlier | Meets threshold |
| Domestic, departure | 10:00 | 07:01 | 179 min earlier | Below threshold |
| Domestic, final arrival | 13:00 | 16:00 | 180 min later | Meets threshold |
| International, final arrival | 12:00 | 17:59 | 359 min later | Below threshold |
| International, final arrival | 12:00 | 18:00 | 360 min later | Meets threshold |
| Domestic, arrival | 13:00 | 14:00 | 60 min later, adds one connection | Separate change screen |

Compare full timestamps converted to the same time reference for each endpoint if the date, time zone or daylight-saving offset changes.

The screen is not a refund decision. A covered traveler who declines eligible altered transportation and compensation is in a different position from someone who travels on the substitute itinerary. Do not voluntarily cancel an old ticket for a new quote before confirming options, deadlines, and the appropriate refund issuer.

## Compare cash outcomes separately

Illustration: a wholly unused ticket cost $420 and a new matching replacement is quoted at $360 for the same traveler and comparable inclusions. If the full $420 refund is actually issued, the final ticket cost is $360, a $60 saving against the original ticket price. If no refund is due and the new one is purchased anyway, the total is $780. The new quote alone does not justify reporting a $60 saving.

Keep an expected refund distinct from a posted refund. For an agent-issued ticket, identify the merchant listed on the actual payment statement, and review the [official DOT refund guidance](https://www.transportation.gov/individuals/aviation-consumer-protection/refunds) before taking action. Rebooking deadlines and original ticket status matter.

[TubeText Google Flights Scraper](https://apify.com/tubetext/google-flights-scraper) documents publicly available flight search, route/date pricing and calendar insights. These can help shortlist alternatives; they cannot read private tickets, accept or decline an airline's rebooking offer, establish statutory refund entitlement, or confirm money received. This is a static illustrative comparison, not a live fare, booking test or legal determination.

Sources checked 2026-12-29: [US DOT refund guidance](https://www.transportation.gov/individuals/aviation-consumer-protection/refunds), [US DOT automatic refund overview](https://www.transportation.gov/briefing-room/what-airline-passengers-need-know-about-dots-automatic-refund-rule), and [TubeText documented API](https://apify.com/tubetext/google-flights-scraper/api/openapi).
