# Separate CEA-608 roll-up display states from transcript line events

If a two-row roll-up caption remains visible while new text scrolls in, the same displayed line may occur in successive snapshots. This is not automatically repeated speech. But identical text may also be introduced again as a genuinely separate caption event. Deduplicating by text alone can erase that second occurrence.

## Preserve the source events before choosing an export

Apple's [FCPXML text documentation](https://developer.apple.com/documentation/professional-video-applications/text) describes the CEA-608 roll-up display style. The W3C [608/708 conversion working material](https://dvcs.w3.org/hg/text-tracks/raw-file/default/608toVTT/608toVTT.html) illustrates a conversion strategy using overlapping timed lines and scrolling regions. It is explanatory working material, not a universal decoder implementation. The [WebVTT specification](https://www.w3.org/TR/webvtt/) defines its region and scrolling semantics.

Retain the original authorized caption stream and its channel, exact media edition and frame timestamps. Use a conforming decoder for the actual source. The example here begins *after decoding* into simplified completed line events, with no character-by-character effects or overlapping speakers. It isn't a binary SCC decoder or a proof of accessibility compliance.

## Example: five display intervals but four line occurrences

Here is a fictional two-row caption window. The bracketed IDs represent distinct line introduction events. The last line is deliberately identical to an earlier line.

| Interval (seconds) | Visible lines |
| --- | --- |
| [1, 2) | A: Ready now. |
| [2, 3) | A: Ready now. / B: Check the panel. |
| [3, 4) | B: Check the panel. / C: Ready now. |
| [4, 6) | C: Ready now. / D: All clear. |
| [6, 7) | none (erase); no new text |

Here D is first visible at 4, A is displaced at 3, B at 4, and C and D are cleared at 6. The source has seven line placements if every nonempty snapshot is concatenated, but only four line introduction events. The plain reading copy is:

```text
Ready now.
Check the panel.
Ready now.
All clear.
```

A string-based unique operation would produce only three lines and incorrectly remove the new event C at 3 seconds. A snapshot concatenation would produce seven, incorrectly repeating retained lines. The event identity is essential.

## Export purpose determines what to preserve

For search/indexing, emit one record per introduction event with its first observed time and stable ID, optionally retaining the display end. Never call the first observed caption time the exact speech onset unless separately aligned to the audio. In this example the line records are A [1,3), B [2,4), C [3,6), D [4,6). Their intervals overlap on purpose.

For a basic non-overlapping SRT **display-state** approximation, each interval with a changed nonempty window can be written as a cue containing both visible rows as appropriate. It will preserve which text was present at the interval boundaries in this simplified case, not the original roll-up motion, styling, placements or character timing. A downstream reader must not treat the repeated rows in those cues as additional speech.

For a scrolling WebVTT playback export, preserve overlapping line intervals and explicitly author the intended region. Verify the target player's rendering and line capacity, including size and wrap behavior. Do not simply clamp earlier line end times to the next start time: that would discard the overlap used during the scrolling display period.

If you only have text snapshots without source event IDs, mark ambiguous repeated text for review. A repeated phrase might be genuine, a carry-over, or part of an edit. Match transitions with the authorized audio and original stream rather than blindly collapsing equal lines.

## Suggested validation

- At 1.5 seconds: A only.
- At 2.5: A and B.
- At 3.5: B and C (C has its own event ID).
- At 4.5 and 5.9: C and D.
- At 6: no visible line.
- Five display intervals, seven row placements, four new-line events, three distinct text strings. Counts are not interchangeable.

The [TubeText YouTube Transcript Actor](https://apify.com/tubetext/youtube-transcript-fast) documents text and timed transcript outputs and optional SRT/VTT export where supported. It is intended for accessible YouTube caption or transcription workflows, not arbitrary CEA-608 binary decode, SCC command reconstruction or broadcast-fidelity roll-up rendering. For an existing authorized broadcast caption file, preserve the source and use the appropriate decoder before using text for retrieval or comparing a new transcript.

Static fictional QA example only; no media, Actor, decoder or player was actually run.
