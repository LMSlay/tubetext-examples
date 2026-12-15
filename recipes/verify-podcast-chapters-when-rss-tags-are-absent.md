# Verify podcast chapters when the RSS feed has no chapter tag

An episode can play normally when its RSS feed has no structured chapter tag. Before making new chapters or requesting a transcript, check whether the publisher already provided either artifact for that exact cut.

## Preserve the show notes before parsing

1. Match the episode using its feed item identifier, publisher episode URL, enclosure and runtime. If the player uses a revised cut or inserts ads and the times no longer match, stop and compare versions.
2. Inspect the exact item's RSS for the [Podcasting 2.0 chapters and transcript tags](https://github.com/Podcastindex-org/podcast-namespace/blob/main/docs/1.0.md). Match the namespace, not just the literal prefix. Check the linked artifact before deciding it is usable. These tags describe two different things.
3. If there is no usable structured chapter file, inspect the publisher's original show notes. Preserve paragraph and list-item boundaries when converting HTML to text. Do not concatenate all notes into a single line before extracting timestamps.
4. Treat a leading timestamp in a clearly labeled chapter block as a candidate, not proof. Check ordering, duplicates and timestamps outside the current runtime. A timestamp in ordinary prose, or one leading timestamp followed by several embedded timestamps on a single flattened line, needs review rather than automatic splitting.
5. Compare several chapter seeks in the destination player, including a late one. If the publisher also offers a timed transcript on the episode page, check that separately against the same cut. Do not relabel an article, chapter list or untimed transcript as timed captions.

Synthetic notes with boundaries intact:

```text
Chapters
(02:46) Opening the ledger
(13:43) Reconciling a correction
(26:12) Listener questions
```

Each line supplies a candidate marker. A flattened copy such as “(02:46) Opening the ledger (13:43) Reconciling a correction” is not reliable on its own. Go back to the source and recover the paragraph boundaries instead of guessing.

| What you found | What to do |
| --- | --- |
| Matched, valid publisher chapter file | Reuse it and verify seeking. |
| Only a labeled, multiline publisher chapter list | Validate timestamps and use it as a chapter map, not a transcript. |
| Only inline timestamps or a flattened list | Recover the original show notes or review manually. |
| Timed transcript on the publisher page, none in RSS | Verify timing and source permission; missing RSS metadata does not mean the transcript is missing. |
| No usable transcript after checking permitted sources | Consider transcription separately, if needed and authorized. |
| Uncertain episode revision or wrong seek after an ad | Fix the mapping before exporting either artifact. |

[Spoken Margins issue #6304](https://github.com/Spoken-Margins/spoken-margins-native/issues/6304) reports audio playback working while chapters in show notes and a timed transcript on the publisher page were not imported. That is a reported example, not a reproduction. This TubeText checklist uses synthetic notes; it does not claim TubeText imports publisher webpages, reconstructs RSS chapters, or ran the reported episode.
