# Verify stored word timing before restyling captions

Changing the font or position of captions should not require throwing away approved words. Before reusing them, confirm they cover the speech in this exact edit and that their timestamps belong to the delivery timeline, not just to the source clips.

1. **Inventory audible speech by timeline instance.** Record each enabled speech clip, its source revision and trim points, and its position and speed in the edit. Include voice-over and repeated inserts; two instances of the same source need separate timeline positions. Don't count a muted source as missing speech.
2. **Check the approved words and their coverage.** Verify that the words belong to that source revision and cover the audible portion of the clip. Mark an uncovered or unverified span separately. Keep trustworthy words from the rest of the timeline; investigate only the affected span.
3. **Map source times to the edit.** Use the actual edit's trim, placement and speed. For a simple forward constant-speed clip, timeline time is the clip's placement plus the elapsed source time after the in-point divided by playback speed. If the editor changes speed over time, reverses a clip or mixes simultaneous speech, don't apply that shortcut. Verify the actual mapping and what should appear in the captions.
4. **Change the style on a copy and check the export.** Check known words around a cut, a speed change and a repeated insert in the destination player. If the restyle also reflows cue boundaries, verify readability and coverage again. An unchanged style setting or the presence of stored words does not certify playback.

**Example:** An invented clip uses source seconds 10–18, begins at timeline second 30 and plays at 2×. A word at source second 14 belongs at timeline second 32. If the same clip is inserted at second 50, the word belongs at second 52 in that instance. If the second insertion uses a different trim, check it separately instead of copying timestamps.

| What you found | Decision |
| --- | --- |
| Same audible source, complete approved words and verified mapping | Reuse the words; verify the restyled delivery. |
| New speech, wrong source revision, or incomplete coverage | Flag only the affected span; do not discard the approved captions elsewhere. |
| Words are right but their mapping is unknown | Resolve the timing before publishing; a new transcript doesn't fix placement. |
| Only the muted or unused clip lacks words | No transcription needed for that clip. |

[BopCut issue #1723](https://github.com/bohanyt/bopcut/issues/1723) reports a caption workflow that re-transcribes clips even when words are already stored. The report was not reproduced. This checklist was exercised against 10 synthetic decisions and three simple timing mappings. No media was fetched, no transcription was ordered, and no editor was tested.
