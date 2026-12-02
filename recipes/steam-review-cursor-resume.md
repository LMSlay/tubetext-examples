# Resume a Steam review export without skipping a page

Valve's [GetAppReviews documentation](https://partner.steamgames.com/doc/webapi/IUserReviewsService?l=english#GetAppReviews) describes an opaque cursor: begin with `*` or omit it, then pass the cursor returned by the previous response. Keep the entire query with that cursor, including app ID, filters, languages, sort and any date boundaries. If the query changes, start a new export. Valve recommends Recent or Updated for paging to an empty list; Helpful can widen its time window.

| Synthetic event | Checkpoint |
| --- | --- |
| Page 1 (reviews A and B) is stored, Steam returns cursor C1 | Save C1 as the next request. |
| Page 2 (B and C) arrives, but storing it fails | Keep C1. Advancing now would lose C. |
| Page 2 is replayed and stored | Merge B by stable ID, preserve any revision, then save the next cursor. Count three distinct reviews across both pages. |

Save the rows and the checkpoint together where possible. If not, save rows first and make replay safe. Preserve the exact `recommendationid` as text and the update timestamp, rather than using a review's position or its text as an ID. Use a repeat cursor or unexpected empty/error payload as a diagnostic when appropriate; do not label a transport error or your page budget as successful completion. The docs do not promise a frozen snapshot while reviews change, so record the observed interval and reconcile overlaps.

[TubeText's Steam Reviews Scraper](https://apify.com/tubetext/steam-reviews-scraper/input-schema) documents capped exports with separate Recent and Helpful options. This checkpoint is for a client of Valve's API, not an Actor resume feature. If importing an existing Actor export, verify whether the needed identity and update fields are present before deduplicating exactly. The example is synthetic; no Steam request or Actor run was made. TubeText Labs maintains the Actor.
