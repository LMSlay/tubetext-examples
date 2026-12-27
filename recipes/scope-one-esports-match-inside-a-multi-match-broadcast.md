# Scope one esports match inside a multi-match broadcast

A single public, authorized tournament VOD may contain a pre-show, another match, intermissions and the target match. If your assignment is a specific match rather than the whole program, first establish its source-video boundaries. A score reset alone is not proof of a new match.

The [TubeText Valorant and CS2 timeline Actor](https://apify.com/tubetext/esports-match-timeline) documents one timeline per source VOD and round/map evidence from broadcast footage. Its [input schema](https://apify.com/tubetext/esports-match-timeline/input-schema) includes `videoUrls`, `game`, optional `teams`, `startSeconds`, `endSeconds`, and `sampleSeconds`. A bounded input is a scope selection, not an automatic guarantee that the interval contains exactly one match.

## Prepare a source-window manifest

- Record the authorized video identity, version, target tournament/match, game, two teams, and the start/end time on that exact source video.
- Verify the match identity and boundaries from the visible broadcast context or authorized match schedule plus source-video review. Do not infer the next match just because the score resets or a replay displays an earlier score.
- Keep source VOD time separate from any local clipped-media clock, match clock, and wall-clock broadcast time. If a clip's origin is known and it is an unchanged contiguous excerpt, add its source start offset when converting relative positions. If it is edited, interrupted, or its origin is unknown, do not use a single assumed offset.
- Review boundaries near the first and last observed round, including any cuts or uncertain map completion. Do not silently label a map complete if the scope stops before its ending.

## Fictional program and target

This example uses synthetic times for a made-up authorized tournament recording; no actual match, teams, game strategy or footage is reproduced.

| Program interval (source seconds) | Time | Identification |
| --- | --- | --- |
| 0–900 | 00:00:00–00:15:00 | Opening show |
| 900–3600 | 00:15:00–01:00:00 | Match A, outside requested scope |
| 3600–4200 | 01:00:00–01:10:00 | Break |
| 4200–7800 | 01:10:00–02:10:00 | Match B, target |
| 7800–8400 | 02:10:00–02:20:00 | Post-show |

A scope of `startSeconds: 4200`, `endSeconds: 7800` represents the selected 3,600-second source interval rather than all 8,400 seconds of the program. Confirm these times and teams before processing. The example has no real charge or measured result.

Suppose you also have an unchanged local excerpt of Match B beginning at source time 4,200. A local position at 120 seconds corresponds to source time 4,320 (01:12:00). A local extract that trims out a break, merges a replay, or changes speed no longer has this relationship globally; retain its edit mapping or mark the source location unknown.

## Review the delivered timeline

The Actor's published README describes `firstSeenAt`, `firstSeenAtHms`, `gapBefore`, `inferred`, and `evidenceFrames` at round level, as well as map completion/gap information. Check each returned match/map/round against the target, inspect that the timestamps refer to the source VOD, and retain uncertainty around missing/inferred rounds. Confirm the actual timestamp basis in representative delivered rows instead of automatically applying the clip offset twice. A source observation is not necessarily the exact instant an event occurred.

A window can reduce the duration requested, but the actual result, coverage and charge are unverified until measured. The current input description says the interval is processed and charged; consult the [pricing page](https://apify.com/tubetext/esports-match-timeline/pricing) for current applicable events and rates.

This guide concerns authorized public Valorant/CS2 broadcast review, not private team footage, automated replay identification, player-level scouting, betting, or official match adjudication. It is a synthetic editorial checklist, not a live Actor run or proof of coverage.
