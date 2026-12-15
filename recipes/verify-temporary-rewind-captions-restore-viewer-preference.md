# Verify temporary rewind captions restore the viewer’s preference

Temporary captions during a replay can help a viewer catch a quiet line without changing what they want for the rest of the video. Test both parts: the captions should appear for the intended replay, and the viewer should remain in control afterward.

1. **Write down the starting state.** Use an approved sample with a known dialogue cue. Record whether captions are off or on and, if enabled, the selected language and accessibility track. Record the starting playback position before the rewind. Check the opt-in condition separately; don't turn captions on just because playback was moved backward.
2. **Verify the replay on the media timeline.** When the option is enabled and captions were off, check that an appropriate track actually displays the known cue. A pause or buffering interval must not count as catching up. For a second rewind during the same replay, verify the end point does not move earlier simply because the viewer backed up again.
3. **Verify who controls the state.** Existing captions and the chosen track should not be replaced. If the viewer manually turns captions on, off or selects a different track during replay, honor their latest choice when the old position is crossed. With no suitable track, don't silently switch language or change the saved preference. A replay state from one asset should not leak into another.
4. **Check what persists.** At the end of the temporary replay, inspect the actual on-screen state and distinguish the temporary change from deliberately saved preferences. Confirm that the replay itself did not write a persistent caption setting.

| Test | Expected result |
| --- | --- |
| Captions off, option enabled, compatible track available | Known cue displays on replay; captions return to off at the original playback position. |
| Captions already on in the chosen language | Keep the viewer’s selected track. |
| Rewind a second time and pause | The original catch-up point still governs; the pause alone does not restore the setting. |
| Explicitly select captions while replaying | The viewer’s choice takes precedence over the temporary state. |
| No appropriate track | Record that temporary caption playback could not be verified; don't change the saved preference. |

**Example:** Rewind from 00:45 to 00:39, then back to 00:29. The temporary captions should remain eligible until the playback position reaches 00:45, not 00:39 or an elapsed timer while paused. If the viewer manually turns captions on before 00:45, reaching that position should not turn them off.

[Plezy issue #3319](https://github.com/edde746/plezy/issues/3319) requests temporary rewind captions and restoration of the original setting; it is not evidence the feature already exists. The checklist was exercised against 12 synthetic decisions, not a live player or media.
