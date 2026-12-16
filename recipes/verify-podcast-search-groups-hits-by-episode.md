# Verify podcast transcript search returns episodes, not just cue rows

If a phrase happens 51 times in one episode, the first 50 cue matches can hide every other episode. Check episode coverage independently from the number of matching lines.

1. Make a small authorized fixture: Episode A contains the same test term at 51 different timestamps; Episodes B and C each contain it once. Add a same-title episode in another show and a fifth episode that has no indexed transcript. Use stable feed and episode identifiers rather than titles to group results.
2. Search the selected show for the test phrase. The episode results should contain A, B and C once each if the episode limit allows. Group the eligible matches before capping episode results; an early global cap on cue rows still hides B and C. Report match counts as counts of indexed cue matches, not counts of mentions, unless the search specifically counts mentions.
3. Select a timestamped result for B and C and confirm playback goes to the expected excerpt in the exact media revision. Check that title collisions across feeds do not merge the results, and that a show-scoped query does not return the other show's episode.
4. Check coverage separately. An unindexed episode is not evidence that the speaker never used the term. If the transcript is partial or still processing, label coverage accordingly. Prefer the approved publisher transcript where available rather than assuming a new transcription is needed.

| Synthetic observation | What it tests |
| --- | --- |
| A, B and C returned; A has 51 indexed cue matches | Grouping works within the fixture. |
| Only A returned with the cue limit set to 50 | Investigate capping cue rows before grouping. |
| Unindexed episode marked “no match” | Coverage status is misleading. |
| B appears, but the timestamp starts the wrong episode | Grouping may be right; the playback handoff fails. |

[MoonBase #1900](https://github.com/muchq/MoonBase/issues/1900) describes a 50-row cue cap and incomplete transcript coverage. This fixture illustrates checks only; it does not claim MoonBase has implemented grouping or verified playback.
