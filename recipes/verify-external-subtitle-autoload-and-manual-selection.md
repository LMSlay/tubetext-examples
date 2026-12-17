# Verify an external subtitle is actually selected in the delivery player

Having a valid SRT beside a video is not proof the viewer will see it. Test automatic discovery, manual loading and playback separately on the device and player you will deliver to.

## Synthetic fixture

Use an authorized test video `harbor.mp4` with an embedded English track that displays **EMBEDDED MARKER** at 00:00:04. Put a reviewed `harbor.srt` beside it whose cue at the same time reads **EXTERNAL MARKER**. The marker differences let you tell which track is rendering. Set the test language and subtitle preferences explicitly and record the player version. This fixture is a static checklist, not a player compatibility test.

| Check | Setup | What to verify |
| --- | --- | --- |
| Embedded baseline | Open a fresh copy of the video without sidecars | The embedded track can be selected and its marker renders. |
| Same-name discovery | Put `harbor.srt` beside the video before opening it again | If the player supports this convention, the external file becomes available. Record separately whether it becomes active or only appears in the picker. |
| Name control | In a fresh folder, use only `unrelated.srt` with the same contents | Record whether the player ignores it or scans every same-folder subtitle. Do not take automatic pickup of an unrelated file as a safe delivery convention. |
| Manual load | Use the supported file picker or drag-and-drop with `unrelated.srt` | Confirm which file was chosen, select it, and check for the external marker. Manual support does not establish automatic discovery. |
| Final playback | Reopen the exact package recipients will use | Select the intended track. Seek inside the cue at four seconds and verify the external marker appears once and the embedded marker does not appear at the same time unless dual subtitles are intended. |

If using tagged names such as `harbor.es.srt`, repeat with the exact names you plan to distribute. Case, tags and default-track behavior depend on the player. Browser or hosted playback may require declaring a separate track rather than shipping a neighboring file. Keep reviewed subtitles before testing a change in packaging. If the target player does not support external tracks, choose a verified alternate player or repackage an authorized copy; check that other original audio and subtitle tracks remain available after any repackaging.

TubeText can supply SRT for supported inputs. Export success does not establish automatic file discovery, manual loading, or on-screen playback; no target player or TubeText run was performed for this example.

[Omaview #86](https://github.com/omacom/omaview/issues/86) requests same-directory discovery and manual loading. It was open when checked. The example above does not imply Omaview currently supports those paths.
