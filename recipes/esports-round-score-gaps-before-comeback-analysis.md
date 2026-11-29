# Check missing rounds before reporting an esports comeback from a broadcast

A scoreboard export can show that two scores changed without showing the order of those changes. For a round-by-round recap, keep that uncertainty visible instead of drawing one possible sequence as fact.

## A two-round gap, worked through

The numbers below are fictional. The times are observations of the scoreboard in the same VOD, not round-end timestamps.

| First seen in footage | Score A–B | What you can say |
| --- | --- | --- |
| 00:37:00 | 5–7 | Team A was two rounds behind at this observed checkpoint. |
| 00:39:30 | 6–8 | Both teams added one round between checkpoints. The intermediate score could have been 6–7 or 5–8. |
| 00:42:00 | 8–8 | Team A reached a tie by this checkpoint. |

Keep the middle section of a chart marked as unobserved. The first two checkpoints do not establish which side scored first, and a line interpolated between them cannot establish a streak. “A recovered from an observed 5–7 deficit to tie 8–8” uses what the checkpoints support. For a precise winning streak or turning-point clip, check the original footage or an independent round log and label that source.

## Apply the check to a saved export

1. Separate round rows from map and match summaries. Group by specific video and map; never compare the score across a map reset, a reupload, or a replay cut.
2. Compare the score pair at each adjacent checkpoint. Highlight multi-round jumps, backward or otherwise inconsistent scores, and explicit gaps. Inspect `gapBefore` and `inferred`; keep missing values distinct from false or zero.
3. Use `firstSeenAt` to navigate back to the broadcast, not as a claim that a round started or ended at that second. If a score changes during a replay cut, preserve the review window and the original row. Record any independent correction separately instead of changing the export silently.

[TubeText’s Esports Match Timeline](https://apify.com/tubetext/esports-match-timeline) documents these fields for completed supported Valorant and CS2 broadcast VODs. If you already have the footage, an existing export, or a reliable round log, use it first. For a separate edge case at the end of a map, see [how to distinguish a final score from an observed final round](esports-final-score-vs-observed-round.md).

This is a static editorial example, not a live VOD test, event reconstruction, or accuracy benchmark. No Actor was run.
