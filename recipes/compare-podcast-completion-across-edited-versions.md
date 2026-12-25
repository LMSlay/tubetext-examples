# Podcast edits: compare completion against actual listening time and the correct version

When a long interview feels slow, cutting the introduction or removing repetitive exchanges might improve the listening experience. But a shorter episode can also have a higher completion percentage without anyone consuming more minutes. Compare version-specific timelines before deciding that an edit worked.

## Know which metric you are using

In the [Spotify for Creators analytics glossary](https://support.spotify.com/us/creators/article/analytics-glossary/), episode completion during the first seven days uses a 95% progress threshold. Its three intermediate checkpoints describe audience reach at quarter, half and three-quarter progress. Weekly retention is a separate returning-audience metric. Average consumption time is time spent, rather than the completion percentage.

[Apple Podcasts analytics](https://podcasters.apple.com/support/5392-listener-analytics) separately defines engaged listeners using 20 minutes or 40% of the episode. Average consumption is calculated relative to duration and can exceed 100% with replay. Apple also applies a minimum audience threshold for showing data and offers age-aligned performance comparisons.

Do not equate completion, engaged listeners, plays, total listening time and weekly return rate, or combine counts across platforms as though the audiences were deduplicated.

## Static example: same listening minutes, different progress

Assume one fictional uninterrupted playback from the start, with no seeking or replay.

| Metric | Original cut (60 min) | Edited cut (40 min) |
|---|---:|---:|
| Playback time | 30 min | 30 min |
| Position relative to duration | 50% | 75% |
| Quarter checkpoints | 15 / 30 / 45 min | 10 / 20 / 30 min |
| 95% progress checkpoint | 57 min | 38 min |
| Apple engagement threshold in this example | 20 min | 16 min |

The listener's relative progress rises from 50% to 75%, with a zero-minute change in listening time. Neither playback reaches the Spotify completion threshold. These are individual illustrations, not measured audience-level rates or a prediction of an edit's effect.

## Map time to the actual cut

Suppose the editor keeps original minutes 0–10 and 20–50. That is a 40-minute edited cut. The old 40-minute position maps to edited minute 30; the deleted 10–20 segment has no edited timestamp. Keep the source version, edited version, duration and cut list separate. If ads, inserted content or other changes alter the delivered audio, verify the actual playback version before using the mapping.

With only aggregate quarter checkpoints, it is not possible to locate an exact second where people left. Use a publisher-provided, authorized analytics export of suitable granularity and compare the same observation age, audience definition and platform. An uncontrolled comparison across two release windows cannot establish the causal effect of an edit. If version, cohort, denominator or analytics data is missing, label it unknown.

## Where TubeText fits

The [Podcast Transcript Actor](https://apify.com/tubetext/podcast-transcript/output-schema) documents `episodeUrl`, `feedUrl`, `durationSeconds`, transcript and time-marked text. Using an authorized feed or supported media source, these fields can give an editor a time-indexed text draft to plan cuts and align notes to the version. They are not listener telemetry, a cut recommendation engine, or an authenticated Spotify/Apple analytics export. Check [current pricing](https://apify.com/tubetext/podcast-transcript/pricing) before running it.

No podcast audio was retrieved, edited or transcribed for this illustrative example, and no analytics account was accessed. Official metric definitions checked December 25, 2026.
