# Check hotel review-list stability before applying a date cutoff

If a hotel has both written comments and rating-only entries, switching between those two populations mid-export can create duplicates or leave gaps. The last date seen may not prove that an entire date range was collected.

[Booking.com's review standards](https://www.booking.com/content-moderation-policy/guest-reviews-standards.en-us.html) describe sorting and filtering and explain that the presence of comment text can affect the order in which reviews are shown. That does not make every visible page a strictly chronological feed. A [public support issue for a Booking review exporter](https://apify.com/voyager/booking-reviews-scraper/issues/duplicated-and-missi-yIL2LyAHc7whGxZir) raises the specific question of duplicate and missing rows between different lists; its current resolution and reported run data have not been independently verified. It concerns a different product.

## Record the scope of a collection

Fix the hotel identifier, originating review source, collection surface, intended sort, locale, date window, and whether the population contains all rated entries or only those with written comments. Preserve the exact filter settings, observation time, page or cursor provenance when your authorized source provides it, and the delivery status.

- Match records using a verified stable, source-scoped review ID when supplied. An identical date, score or blank text is not enough to establish a duplicate; two guests can leave identical scores.
- Count successful raw rows, identified duplicate rows and confirmed unique identities separately. If there is no ID, retain the unidentified rows and the uncertainty instead of manufacturing one or calling every row unique.
- A page with a change in population, unknown scope, unresolved missing page, or non-chronological order is not proof of cutoff completion. Do not silently append a mismatched page to a chronological series.
- Stop at an inclusive review-date boundary only when the relevant continuation has been checked under a stable confirmed population and chronological ordering or a documented end condition. If reaching a limit or error came first, mark the requested window unverified. Preserve rows on the cutoff date.
- Track score-only reviews separately from rows with written evidence. An empty exported text field alone does not prove a guest left no comment. Do not infer complaints from a numeric score; see [textless review scores](triage-textless-booking-review-scores.md).

## Synthetic example: the same offset on two populations

Assume one source with a confirmed stable newest-first listing, and an inclusive cutoff of December 15. Letters are invented stable review IDs; there is no live run.

| Population | In order (review day in December) |
| --- | --- |
| Written only | A(20), B(19), D(17), E(16), G(15), H(14) |
| All ratings | A(20), B(19), C(18), D(17), E(16), F(16), G(15), H(14) |

Suppose the first page (three rows) comes from written only and the next uses offset 3 in all ratings. The two pages contain A, B, D, then D, E, F: six rows, one known duplicate, five distinct IDs. C is missing even though it is newer than the cutoff. G is within the target window but has not been reached. Deduplicating D alone cannot restore C or prove coverage.

If a complete stable all-ratings sequence is later verified through H and all tied December 15 entries, the example has seven eligible distinct IDs (A–G). Do not assume the real site will reproduce this fictional sequence. Restart or reconcile using a permitted source and a consistent filter rather than claiming a mixed sequence is complete.

## Use the output from TubeText with the correct limits

The [TubeText Agoda & Booking.com review input](https://apify.com/tubetext/agoda-reviews-scraper/input-schema) supports source selection, a per-hotel/per-source limit, recent sorting, an inclusive `startDate` by date written, and `onlyNew` to skip previously delivered review IDs. Its Booking.com data is **the portion displayed via Agoda**, not a direct Booking.com archive. The [published output schema](https://apify.com/tubetext/agoda-reviews-scraper/output-schema) documents `type`, `status`, `hotelId`, `source`, `rating`, `reviewDate`, `stayMonth`, `text`, `liked`, and `disliked`. It does not promise an exported stable review ID or page-continuation token; use authorized source metadata only where available. Never fill missing identifiers from guest names.

For a complaint report, count the rows that actually contain relevant written evidence, separately from the number of ratings. For finance, reconcile the run's actual billed review events with delivered rows; a duplicate count in a synthetic or downstream dataset does not prove that a charge occurred or was refundable. Check the [current pricing](https://apify.com/tubetext/agoda-reviews-scraper/pricing): review, summary, AI and Actor Start events have separate fees where applicable.

This is an external validation checklist with invented records and dates. It does not claim that any Actor has this defect, that TubeText exports all reviews, or that a successful run verifies the entire time window.
