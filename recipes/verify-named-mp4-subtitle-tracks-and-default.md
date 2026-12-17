# Verify named MP4 subtitle tracks and the default selection

A file can contain two subtitle streams and still open with the wrong one. Check the exported metadata and the player's behavior separately. A default flag is not proof that every player will pick the same track.

## Make a two-track fixture

Use a short clip you own with no subtitles baked into the picture. Give both synthetic subtitle tracks a cue from 2 to 4 seconds, with different text.

| Track title | Language | Text at 3 seconds |
| --- | --- | --- |
| English review | English | `TRACK A` |
| Spanish review | Spanish | `TRACK B` |

Export with **Spanish review** selected. In this fixture the intended contract is to embed both tracks, order B first, and mark only B as default. This ordering is part of the test, not a general MP4 requirement.

1. Inspect the actual exported file with a media probe that exposes subtitle streams, language, names and default disposition. Confirm there are two subtitle streams, B has the expected default flag, and the stream order and labels match the documented export contract. Record missing metadata separately from incorrect metadata.
2. Open the file in the intended player, using a clean profile where practical and recording language/accessibility preferences. If that player is documented to respect the stream default under those conditions, it should show B at 3 seconds. Compare the cue itself, not just the menu.
3. Switch to A and verify only `TRACK A` appears at the same point. Then disable subtitles: neither marker should remain. Remove neighboring sidecar files from the test directory so an external subtitle cannot accidentally supply either marker.
4. If the probe and player disagree, report both observations. A preference can override the default, and players may differ in whether or how they expose track titles. If the cue stays visible with subtitles off, investigate burn-in or another overlay before calling the export correct.

A [public named-track export request](https://github.com/Emmyhack/prism/issues/459) motivates this fixture. That request is closed; this checklist is for inspecting your own exports. This is a synthetic checklist, not a live export or a claim that TubeText embeds subtitles into MP4. Use its documented subtitle output as input only where the destination supports it.
