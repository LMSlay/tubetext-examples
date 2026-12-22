# Keep repeated Bilibili board sightings when combining weekly snapshots

For creator research, a deduplicated video catalogue and a board-history table solve different problems. A video that appears on two snapshots is one video but two observed appearances.

One [public Bilibili analysis project](https://github.com/Yin1ng/bilibili_analysis) illustrates the distinction: it describes collecting the Popular board on three dates in July and August 2026, then merging to 1,926 unique videos for content analysis. It also preserves separate dated inputs. That is useful for a cross-sectional inventory; a different analysis, such as repeat appearances, needs those dated inputs.

## Keep two tables

1. A video catalogue keyed by `bvid`, with the source URL, title, creator and publication time.
2. An observations table keyed by board (or query), observation timestamp and `bvid`, with observed rank if available, metrics, and collection status.

[TubeText's Bilibili Scraper](https://apify.com/tubetext/bilibili-scraper) documents the Popular board (热门), site-wide Top 100 (排行榜), keyword and video-link inputs. These are different scopes. A weekly schedule reading the current Popular board is not a historical edition of a curated weekly board. Store your actual collection times; don't substitute the video's publication date or claim older observations you did not collect.

## Fictional example

| Board | Observation UTC | Video | Rank | Views |
|---|---|---|---:|---:|
| Popular | 2026-12-10 08:00 | A | 12 | 10,000 |
| Popular | 2026-12-17 08:00 | A | 5 | 18,000 |
| Popular | 2026-12-17 08:00 | B | 9 | 2,000 |
| Top 100 | 2026-12-17 08:00 | A | 23 | 18,000 |

There are two video identities, four observations, and three observations within the Popular scope. Video A was observed on both Popular snapshots. Its observed rank changed from 12 to 5, and its recorded view count rose by 8,000. Its separate Top 100 rank is not a continuation of its Popular rank history.

If the next Popular snapshot does not show A, record "not observed in this snapshot" after confirming the collection succeeded. If it failed or was capped before reaching A's likely position, the new state is unknown. Neither case proves deletion or a continuous period off the board.

## Before interpreting an apparent rise

- Keep duplicate sightings across dates; deduplicate accidental repeats within the same scope and observation only.
- Use observed ranks when present. Do not manufacture ranks from arbitrary export order.
- Compare cumulative metrics only for the same video identity and record the two actual observation times. A change is not proof that all views originated from that board.
- Do not infer all-site success rates, unique viewers, or causal effects from a sample of trending videos.

Start with one board and the same collection scope for each snapshot. Retain original exports and only then build the comparison table. For the final cost of recurring collection, consult the [current Actor pricing](https://apify.com/tubetext/bilibili-scraper/pricing), actual delivered rows and applicable fees.

The table above is illustrative, not Actor output or a live benchmark. The documented current-board mode is not a historical archive; this workflow does not promise uninterrupted or complete captures.
