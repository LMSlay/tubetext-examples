# Separate hotel review replies from resolved cases

A public reply establishes what the property said. It doesn't establish that a room was repaired, a refund went through, or the guest agreed the issue was resolved. [Agoda's Partner Hub](https://partnerhub.agoda.com/how-to-best-respond-to-guest-reviews/) treats replying as a separate action in the partner portal.

## Keep public evidence and internal follow-up separate

- **Public export:** Keep the property identifier, source, review identifier if available, capture time in UTC, and whether a reply was observed. If the source doesn't expose the field or the row is missing, record coverage as unknown. Don't silently convert missing data into “the hotel did not reply.”
- **Authorized internal case:** Assign an owner, a corrective action, and a closure date only once the action is verified. Use an internal case reference; don't place private booking details or guest contact information in a shared export.
- **Benchmark:** If you compute a reply rate, divide observed replies by the review rows with known reply visibility for the same source and period. Also report excluded rows. Compute case closure separately among eligible internal cases, never from public reviews alone.

| Fictional input | Label it |
| --- | --- |
| Agoda reply says the AC was fixed, but there's no work-order evidence. | Public reply observed; internal closure unverified. |
| A Booking.com review shown on Agoda has no reply field. | Coverage unknown, not an unanswered case. |
| Facilities verifies the repair, but the public review still has no visible reply. | Internal action verified; public reply not observed. Guest confirmation is a separate fact. |

[TubeText's Agoda Reviews Actor](https://apify.com/tubetext/agoda-reviews-scraper) documents `hotelResponse`; its example has a null value for an Agoda row and no such field on the example Booking.com row surfaced through Agoda. Those examples don't prove either source's reply coverage is complete. This worksheet uses fictional data; no Actor was run and it does not post replies, contact guests, or close cases.
