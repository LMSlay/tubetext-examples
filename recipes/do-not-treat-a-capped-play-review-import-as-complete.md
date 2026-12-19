# Do not treat a capped Play review import as complete

A weekly app-review digest that imports exactly 200 reviews may have captured every review it asked for while still missing part of the week. A successful dataset is not proof of source coverage.

## Pick the window before the run

Record the app package, country and language inputs, sort, time window, and row limit. Keep the actual output count next to the requested limit. For the [TubeText reviews Actor](https://apify.com/tubetext/google-play-reviews-ai/input-schema), review `maxReviewsPerApp` and `sort` in the published schema. A configured maximum is not a promise that a dataset can enumerate the entire source or that an upstream continuation token is exposed.

- **Limit reached:** if the result hits its cap before crossing the start of the target window, label coverage **capped / unknown**; do not advance a weekly completion marker. If there is no evidence whether more rows exist, say so.
- **Zero or partial:** successful exhaustion, a request error, and a deliberately disabled review export are different. If the output does not distinguish them, mark coverage unknown. Never substitute a blank digest for a failed or unverified import.
- **Reached the time boundary:** only consider the window covered if ordering and the time field are known for the source, the rows reach past the boundary, and the run has no unresolved page or scope failures. Exporting an older row alone is insufficient on a ranked feed.
- **Safe retry:** keep the last durable checkpoint. Resume only with a continuation token the source actually provides and still accepts for the same request. Otherwise restart an overlapping window. Use an available verified native review ID with the app identity for idempotency; without it, keep uncertain matches separate rather than silently collapsing two people into one.

Google's [authorized developer Reviews API](https://developers.google.com/android-publisher/reply-to-reviews) is a different source from a public scraper. Its list contains reviews created **or modified** within the previous week and exposes native IDs. Don't apply that window, new-review definition, or token contract to another source. Keep newly observed reviews separate from edits and developer replies.

## Five synthetic checks

| Run | Expected coverage decision |
| --- | --- |
| Cap 200, 200 rows, oldest is midweek | Capped; no completion marker |
| Cap 200, 120 rows, one page failed | Partial; no completion marker |
| 0 rows with review export deliberately off | Not attempted |
| Newest-first, verified ordering, crossed start of window, all pages accounted for | Covered for that app and feed scope only |
| Retried overlap contains old native ID with newer user timestamp | Update the review; don't count a second new review |

These examples are a static QA checklist. They are not a live Actor run, completeness claim, or proof that the Actor exposes the native ID or continuation token.
