# Merge overlapping Social Blade snapshots without counting days twice

With weekly pulls of a roughly two-week history, the same creator-date can be present in two exports. Summing both rolling totals double-counts the overlap. If a later export shows a different value for the same date, that is a revised observation, not a second day of growth.

The [TubeText Social Blade Scraper](https://apify.com/tubetext/socialblade-scraper) documents optional `includeDailyHistory`. Its YouTube example shows a dated `daily` row with cumulative `views`, `subscribers`, and `videos`. The documentation describes a short history where available, not an unlimited archive; it does not offer that daily history for Instagram. This recipe is downstream bookkeeping, not an Actor feature or a live run.

1. Keep immutable raw exports. In the reporting table, key each observation by source, platform, validated profile, source date, and metric. Add the actual export capture time separately. Do not merge handles across platforms or assume renamed handles belong to the same profile.
2. Keep one comparable value per creator-date for the current report. If a valid later observation supersedes an earlier one, mark the revision and keep the earlier value for an as-of report. Don't let a failed pull or absent field overwrite a known value.
3. Compute cumulative change from comparable endpoints rather than adding overlapping `viewsGained` summaries. A gap permits an interval change if both endpoints are valid, not a daily breakdown for the missing dates. Flag negative changes for review instead of interpreting them as negative watch events.

## Fictional YouTube example

| Source date | Dec 5 export | Dec 8 export | Current record |
| --- | ---: | ---: | ---: |
| Dec 3 | 1,000 | — | 1,000, carried forward |
| Dec 4 | 1,090 | 1,100 | 1,100, revised |
| Dec 5 | 1,180 | 1,180 | 1,180, same date counted once |
| Dec 6 | — | — | Missing |
| Dec 7 | — | 1,350 | 1,350 |

Dec 3–7 increased by 350 cumulative views in the latest view of the data. Dec 5–7 increased by 170 across the interval; the export does not reveal the Dec 6 split. A report frozen on Dec 5 still shows 1,090 for Dec 4.

These are public channel observations, not a single video's first-28-day engaged views, sponsorship conversions, or campaign ROI. Use the creator's own authorized [YouTube Analytics report](https://developers.google.com/youtube/analytics/channel_reports) for metrics that require owner access, and preserve its separate definitions and time windows.
