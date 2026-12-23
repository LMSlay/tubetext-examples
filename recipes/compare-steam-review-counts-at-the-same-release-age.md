# Compare Steam review counts at the same release age

Lifetime review totals are useful, but they are not a fair comparison of the first month of a two-year-old game and a game released last week. Match the age of each title at observation before comparing release cohorts.

## Choose one release anchor

Use the same meaning of release for every title: first public launch or full 1.0 launch. [Steamworks release options](https://partner.steamgames.com/doc/store/types) describe Early Access separately from full release. A game can have pre-existing reviews when it exits Early Access; do not silently add those to its post-1.0 new-review count.

Keep the exact app ID, release source, release date (and time zone or exact timestamp if known), product type and observation date. Separate demos and DLC from full games.

## A small fictional example

As of 2026-12-23 UTC, suppose these six titles have the following **invented** data. All dates represent UTC midnight for this illustration. Count reviews created in the half-open window from the chosen launch date through, but not including, launch plus 30 days.

| Game | Release anchor | Lifetime reviews now | Retained reviews created in first 30 days | Coverage |
|---|---|---:|---:|---|
| A | 2025-01-01 | 500 | 40 | Complete window |
| B | 2026-11-01 | 100 | 70 | Complete window |
| C | 2026-12-10 | 12 | 12 so far | Window still open: exclude |
| D | 2026-10-01 | 0 | 0 | Successful complete query |
| E | 2026-09-01 | 240 | at least 20 | Collection capped: exclude from exact comparison |
| F | Unknown | 80 | Unknown | Release date missing: exclude |

A has more lifetime reviews than B; B has more first-month reviews than A. Only A, B and D are eligible for the exact-window comparison shown here. Their mean first-month count is (40 + 70 + 0) / 3 = 36.67, and the median is 40. Treat C as unfinished, E as incomplete, and F as unknown, rather than counting all three as zero. D is a legitimate zero because coverage was checked.

This is still a count of **currently retained reviews created in the interval**, not necessarily the exact number visible on day 30. A later deletion or moderation decision can alter historical coverage. Reconstructing the actual day-30 view requires a reliable archived snapshot or event history.

## Collection checklist

- Choose one app ID and a consistent filter policy for language, purchase source, review recommendation and off-topic exclusions. Record these with each result.
- Compute release-specific absolute bounds. Use creation timestamp, not most recent edit, response or scrape date. [Steamworks' current IUserReviewsService](https://partner.steamgames.com/doc/webapi/IUserReviewsService?language=english) distinguishes creation and update timestamps and documents query totals and cursor paging.
- If the exact release hour is unknown, label the comparison a calendar-day approximation instead of pretending it measures exact 720-hour intervals. Keep the same convention across titles.
- Check stable review identity where available, page coverage and errors. Report the sample cap, partial delivery and ambiguous identities. Do not count duplicates or equate an empty error response with zero reviews.
- For a 1.0 launch after Early Access, filter by actual creation time, not just the current review's Early Access label. Steam's [user review documentation](https://partner.steamgames.com/doc/store/reviews) notes that this label can change after release if a user edits the review.
- Compare the distribution across eligible titles with the same rules and disclose excluded rows. Review count is neither sales, profit, audience size nor game quality.

[TubeText Steam Reviews](https://apify.com/tubetext/steam-reviews-scraper/input-schema) documents absolute date filters and a maximum review count per game. You can plan one correctly scoped query per app and combine the resulting records in a separate analysis when using authorized data. The public [output schema](https://apify.com/tubetext/steam-reviews-scraper/output-schema) is not a guarantee of complete historical reconstruction, stable native IDs, release timestamps or an automatic per-game relative-age query. Verify the actual outputs and collection coverage before treating a count as exact.

Static example only. No live review collection, game data, Actor run or sales estimate was produced.
