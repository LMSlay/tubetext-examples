# When a hotel review disappears: age-related visibility versus an incomplete snapshot

A smaller displayed review count is not evidence that a hotel improved, that reviews were deliberately removed, or that your import failed. First reconcile what was observable on the same source at two points in time.

**Official rule to keep in mind:** [Booking.com's guest review standards](https://www.booking.com/content-moderation-policy/guest-reviews-standards.html) say older reviews can cease to be displayed after three years, and a change in ownership is another possible reason. This is a possibility, not a promise that every review vanishes at the same time. It does not establish Agoda's own retention rules or guarantee that Booking.com reviews displayed through Agoda follow the direct site's timing.

## Compare like-for-like exports

Use two authorized exports with collection timestamps, property identity, source, locale, filters, sort, review limits, and collection status. Preserve the raw records and match only when an existing stable, source-scoped review identity is available. Don't invent an ID from a reviewer name or a translated title. Track review publication date separately from stay month.

1. Verify that both snapshots represent the same property and intended source; note any mapping or ownership changes separately.
2. Do not use a new-only or date-restricted export to decide whether an older review remains visible. Unknown limits, failed requests, partial pagination or changed filters make the comparison inconclusive.
3. For a dated Booking.com review, compare its publication date with the calendar date three years later. If it crosses that date between observations and was not observed in the later comparable snapshot, mark **age-window candidate** rather than confirmed removal.
4. A missing recent review, unknown date, or source change has an unknown cause. A review present beyond the age window is not an error.
5. Compute observed review-cohort counts separately from the site's headline rating/count. Neither missing review text nor a count drop establishes sentiment change or deliberate deletion.

## Fictional two-snapshot example

Earlier observation: 2026-12-13. Later observation: 2026-12-27. A–E are from one fictional hotel and matched comparable review exports; F has a different or unidentified source in the second observation. No live data, reviews, personal identifiers or collection run were used.

| Local example key | Earlier source | Review publication date | Later observation | Classification |
| --- | --- | --- | --- | --- |
| A | Booking.com | 2023-12-20 | Not observed | Crossed 36 months; age-window candidate |
| B | Booking.com | 2024-01-10 | Not observed | Recent missing; cause unknown |
| C | Booking.com | 2023-12-19 | Observed | Older but still observed |
| D | Agoda | 2023-12-20 | Not observed | Other source; do not apply Booking rule |
| E | Booking.com | Unknown | Not observed | Publication date unknown |
| F | Booking.com | 2023-12-21 | Source changed/unclear | Comparison invalid |

Of these six example records, one is an age-window candidate, one is still observed, three are missing with no supported age-window explanation, and one is not comparable. The **candidate count is not a confirmed deletion count**. If the later export was incomplete, even A becomes unknown. A property-level count from either snapshot cannot reconcile these six examples to the full population.

## Field mapping for TubeText

[TubeText's Agoda & Booking.com Reviews API](https://apify.com/tubetext/agoda-reviews-scraper) works with Agoda listings, including Booking.com reviews where Agoda displays them. Its [output schema](https://apify.com/tubetext/agoda-reviews-scraper/output-schema) documents optional `hotelId`, `source`, `type`, `status`, `reviewDate`, `stayMonth`, `rating` and hotel-level `reviewsCount`. Missing optional fields stay unknown. An analyst must preserve the observation metadata and ensure stable matching outside a standalone dataset. See the [input schema](https://apify.com/tubetext/agoda-reviews-scraper/input-schema) for source selection, per-source limit, date filtering and new-only behavior. A new-only monitoring run answers a different question from a like-for-like snapshot.

Use authorized data only, with applicable platform terms and privacy restrictions. The Actor does not recover archived reviews, establish full direct Booking.com coverage, determine moderation reasons, or prove actual occupancy or guest satisfaction. Review, summary, AI and Actor Start charges are separate; check current Store pricing before use.

This is a static analytical checklist, not a live Actor test, a recommendation to bypass access controls, or a verified hotel incident.
