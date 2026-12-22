# Distinguish missing hot-search snapshots from a topic disappearing

A scheduled run is not an observation. If a Weibo hot-search collector misses an hour, or one board fails while the other boards succeed, a trend diary should preserve that gap instead of recording every missing topic as having fallen off the list.

[GitHub's scheduling documentation](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule) describes delays and occasionally dropped scheduled jobs. A separate [hot-search research project](https://github.com/solarhell/hot-search-crawler) reports that its hourly scheduling was unreliable and documents per-board success and fetch timestamps to support troubleshooting. Its published timings are that project's observations, not a benchmark for TubeText. No source data or code from that project is reproduced here.

## A six-slot example

All rows are invented for the same board, region and top-20 scope. The reporting window uses a predefined tolerance of 15 minutes after each intended hourly capture.

| Intended time | Actual successful observation | Topic rank | Coverage state |
| --- | --- | ---: | --- |
| 10:00 | 10:08 | 6 | observed |
| 11:00 | — | — | missed run |
| 12:00 | — | — | board error in multi-board run |
| 13:00 | 13:07 | — | complete top-20 observation, topic not present |
| 14:00 | 14:05 | 9 | observed |
| 15:00 | 15:02 | 4 | observed |

There are four usable board observations out of six expected slots (66.7% coverage). The topic is present in three of those four observations (75% of valid sampled boards), not a verified 75% of the six-hour interval. It could have fallen off and re-entered during an unobserved portion of that interval. At 13:07, all we know is that the topic was not in the observed top 20; we do not know its exact rank, search volume, or popularity beyond that scope.

A late run at 12:45 would not retroactively provide a 12:00 observation within the agreed tolerance. Keep the actual 12:45 observation as a separately timed record rather than silently filling the gap.

## Build a reliable trend diary using existing exports

1. Keep your intended schedule, a unique run identifier and a board-specific observation timestamp. Preserve actual fetch time rather than using the scheduled time or export time as the data timestamp.
2. Record board-level success, error, capped or not attempted states and the actual ranking depth. A successful multi-board run does not guarantee every board was read.
3. Compare rank only within matching boards, scopes and observation times; use an explicit null for unknown rank. Don't interpret an error or smaller-than-required dataset as an exit from the list.
4. Report snapshot coverage alongside rank changes, observed presence and first/last observed timestamps. Don't infer continuous duration or speed of rank change from missing intervals.
5. If running across UTC and Beijing time, store an unambiguous timestamp and choose the reporting timezone consistently.

[TubeText China Trending Topics](https://apify.com/tubetext/china-trending-topics) documents scheduled board snapshots with `fetchedAt`, rank and platform-specific heat values, plus an error row when a board is unreadable while other platforms can still be delivered. It does not promise full continuous historical coverage. Review the export and run metadata before calculating a daily trend report or paying for a larger collection.

This is a static data-quality example, not a live Actor run or a measured scheduler reliability result.
