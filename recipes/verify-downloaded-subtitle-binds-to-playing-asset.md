# Verify a downloaded subtitle is attached to the file actually playing

A successful subtitle download confirms acquisition, not availability in the player. If playback switched to another file, the original request may no longer identify the asset that needs the subtitle.

1. Use an approved test video with two distinguishable versions and a subtitle with known cues. Record the requested file ID, the effective playing file ID and the expected subtitle ID, language and revision. If the effective ID is unavailable, mark the association unverified rather than inferring it from a common film title.
2. Attach the subtitle through the intended workflow. Check which file owns the stored attachment. Refresh the track list for the active playback session, select that exact track and verify a cue at a known time in the actual video. Check both representation and playback: a file on disk or a menu label alone is not enough.
3. Repeat the same legitimate import. If the system reuses a stored subtitle, the menu count may not increase; the expected stable track must still be selectable and render the known cue. Check a wrong-file association as a negative control without modifying production.
4. If the playback asset changes again, repeat the association check for the new session. Do not copy captions to every version without checking timing and language; two edits of the same title can differ.

| Observation | Decision |
| --- | --- |
| Requested A, playing B, subtitle attached to A | Wrong association for this playback. |
| Playing B, stored subtitle belongs to B, no selectable entry after refresh | Check track discovery or refresh. |
| Count unchanged, expected stored track is selectable and renders its cue | Existing track verified. |
| Right label but wrong cue or no visible caption inside its active interval | Playback or track-content check failed. |

[hopper-webos #275](https://github.com/wjbeckett/hopper-webos/issues/275) reports a Romanian subtitle downloaded but not available in the player's menu and describes an effective-file hypothesis. This static checklist does not test the reported patch, translation, or synchronization features.
