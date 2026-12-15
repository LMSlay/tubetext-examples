# Verify an external subtitle track and delay after resuming playback

When subtitles line up before you exit the player but not after you resume, check the restored track and timing separately. Do not edit the subtitle file until you can tell whether the player restored the wrong state.

1. **Identify the exact video and subtitle.** Record the episode or movie, the media revision, and the exact external subtitle file or stable track ID. Language labels and track numbers can collide or change. Use two same-language tracks with visibly different test cues.
2. **Set a known, signed offset.** In a disposable fixture, adjust the external track, confirm a cue is aligned, and note the player's sign convention. Changing a positive offset to a negative value is a failure even if the magnitude matches.
3. **Exit the player and resume the same media.** Confirm the active track, saved offset and rendered cue separately. Compare one cue near the resumption point and one substantially later. A restored preference doesn't prove the player applied it.
4. **Check boundaries.** Open the next episode, switch to a second subtitle track, and then go back. Do not carry the first track's delay to another episode or file. Swap in a different media cut or replace the subtitle at the same path; ask for re-selection or recheck fit instead of silently using the old offset.
5. **Distinguish delay from drift.** If the cue error is about the same near the start and end, a fixed shift may help. If the error grows or changes after a cut, check the exact media and subtitle revision or timing basis; don't keep increasing a single delay.

| Result | What to check |
| --- | --- |
| Correct track, delay reset | Per-track timing preference persisted and was applied. |
| Wrong track, delay present | Restore stable track identity before adjusting timing. |
| Different episode has the old delay | Scope the preference to the exact media and track. |
| Both values restored, but late cues drift | Inspect media or subtitle timing rather than claiming resume fixed sync. |

[Harbor #238](https://github.com/HarborCommunity/Harbor/issues/238) reports the selected external subtitle track and timing offset resetting after leaving and resuming playback. This is a static TubeText checklist based on the report; no player or media was tested. Regenerating subtitles is not a fix for a player that forgot the chosen track.
