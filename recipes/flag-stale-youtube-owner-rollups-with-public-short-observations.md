# Flag a stale YouTube analytics rollup without inventing views

A scheduled channel report can show a zero or omit recent posts even though the public Shorts page shows activity. A [September 2026 Postiz issue](https://github.com/gitroomhq/postiz-app/issues/2056) describes exactly this problem and asks for visible lag or error indicators. It was closed for inactivity in December, not documented as fixed.

For a reporting workflow, the goal is not to replace an authenticated analytics report with public counts. It is to distinguish a genuinely measured zero from a missing or stale report, and make follow-up possible.

## Record two sources separately

The [TubeText YouTube Shorts Scraper](https://apify.com/tubetext/youtube-shorts-scraper) documents publicly visible metrics, `shortId`, `publishedAt`, `scrapedAt`, and row status. It is useful for independently observing a known public Short. It does not provide a channel owner's private reporting window or access to their revenue data.

In an authorized owner report, keep the metric name, reporting interval and time zone, report completion/freshness information if available, and source status. Join the two records by verified video ID where an owner video-level record exists. A channel-level rollup is not a record for one Short.

## Fictional reconciliation

| Public observation | Owner report | Classification |
|---|---|---|
| Short A: 1,200 views at 10:00 UTC | Recent interval unavailable | Recent owner value unknown; retain public observation separately |
| Short B: 100 views | Completed interval, defined metric = 0 | Reported zero in that interval; not proof of lifetime inactivity |
| Short C: 800 views | Last completed date predates publication | Stale for this post; do not substitute 800 |
| Short D: retrieval failed | Available owner interval = 25 | Public observation unknown; retain the valid owner value |

The zero and the missing value are different states. Do not overwrite a prior valid snapshot with a failure or fill a missing timestamp with the scheduled collection time. If the current report has no trustworthy completion metadata, mark freshness unknown.

Before publishing the dashboard, verify channel identity, report dates, time zone, metric definition, whether the date series is complete, and whether a per-video measurement is being compared to a channel aggregate. [YouTube's official performance documentation](https://support.google.com/youtube/answer/12220281?hl=en-uk) describes distinct formats and metrics, including engaged and qualified Shorts views. A public total cannot be used as either of those metrics.

## Choose collection mode

For a one-time investigation of a known public Short, its link can serve as input. For repeated checks of an already-seen Short, don't rely on the new-only discovery mode: the documented `onlyNew` option excludes previously delivered Shorts. Keep each usable observation with its acquisition timestamp. Check [current pricing](https://apify.com/tubetext/youtube-shorts-scraper/pricing) and applicable charges before scheduling repeated observations.

The example table is synthetic, not a live test or a finding about the present condition of Postiz or TubeText. It provides a reconciliation procedure, not a guarantee of reporting timeliness, completeness, or paid conversions.
