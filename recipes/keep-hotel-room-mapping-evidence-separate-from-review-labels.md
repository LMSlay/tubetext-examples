# Audit partner hotel-room mappings before grouping review complaints

A guest sees one room label on a booking channel and another at reception. That is a reason to investigate, not proof that a booking was mapped incorrectly. A hotel operator [reported this problem in December 2026](https://www.reddit.com/r/askhotels/comments/1yqma1h/weirdwrong_reservations_from_expediaagoda_b2b/). The operator suspected third-party mapping and said staff had submitted reports; the cause and final resolution were not independently verified.

[Agoda's partner guidance](https://partnerhub.agoda.com/how-do-i-map-my-propertys-rooms-on-ycs/) describes a property-side process for comparing partner rooms, remapping and reporting incorrect or nonexistent rooms. [Booking.com's Demand API v3.2 migration guide](https://developers.booking.com/demand/docs/migration-guide/v3.2/accommodations/intro) allows string room identifiers, including nonnumeric identifiers for wholesaler inventory not yet mapped to its own rooms. Store these identifiers as opaque strings; a numerically similar ID or a matching room name is not a mapping.

## Build an evidence ledger

1. Preserve an observed review's source, Agoda property ID, room label, stay month and complaint. A label is not a native room ID.
2. Separately obtain the authorized property catalogue and partner-room mapping export, with its retrieval date and scope. Retain the partner identifier, property identifier, exact room identifier, canonical property room ID and the bed/occupancy details if available.
3. Compare within the same property and partner namespace. Require one verified mapping to the canonical room, not a fuzzy name match. Compare known physical attributes and flag inconsistencies; do not invent missing attributes.
4. Keep unresolved cases outside room-specific complaint totals until the property or partner verifies the mapping. A mapping export is a snapshot, not historical proof for an earlier stay. Compare the effective date to the booking when investigating a historical incident.

### Fictional mapping audit

All identifiers and attributes below are synthetic. Assume each row represents a partner-catalogue record from an authorized current export, not a review row.

| Partner / property / room ID | Candidate canonical IDs | Known attributes agree? | Result |
| --- | --- | --- | --- |
| A / H1 / 007 | Q1 | yes | verified unique mapping |
| A / H1 / 7 | none | unknown | unmapped, not the same as 007 |
| B / H1 / 007 | D1 | yes | verified unique mapping in B only |
| A / H2 / 007 | K2 | yes | verified unique mapping in H2 only |
| A / H1 / X-4 | Q1, D1 | unknown | ambiguous |
| A / H1 / X-5 | Q1 | no | attribute conflict |
| A / H1 / X-6 | Q1 | unknown | needs attribute review |

If the property catalogue distinguishes queen and double, a known bed-size mismatch warrants investigation. If a partner uses "double" to describe occupancy rather than bed size, the wording alone is not a conflict. Keep the regional terminology and evidence rather than guessing.

[TubeText's Agoda reviews output](https://apify.com/tubetext/agoda-reviews-scraper/output-schema) exposes optional `hotelId`, `source`, `roomType`, `stayMonth`, and review text. It does not document a native partner-room ID or reservation-level mapping. Use authorized review samples to flag possible inconsistencies for hotel staff, then use the separate property-side records to investigate. Never infer the share of bookings affected from a review sample or expose guest booking references in a public report.

This is a static audit example, not a live Actor run, a booking-system integration, or evidence that any supplier has a specific error rate.
