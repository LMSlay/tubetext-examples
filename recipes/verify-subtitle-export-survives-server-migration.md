# Verify subtitle export coverage before a server migration

Playback on the old server is not a backup test. The server might be reading an embedded track, a file next to the media, a manually uploaded track, or a generated extraction stored under application data. A policy label is not proof of which copy will survive.

1. For a small authorized sample, list the exact cut, track language and role, and observed track source. Separate user-edited subtitles from regenerable extraction. If source is unknown, keep it unresolved.
2. Build a read-only inventory of what will transfer. For each non-regenerable track, check the intended copy actually contains it under the correct media version. File counts alone miss wrong cuts and renamed tracks.
3. Test an isolated destination before changing the old server: open the same cut, select the corresponding track, check timing near the beginning and end, and confirm whether the target imported a preserved track or generated a new one. Do not delete old data on the basis of a first playback test.

| Synthetic track | Migration verdict |
| --- | --- |
| Reviewed Spanish sidecar is copied and selected on the same cut | Verified for this sample |
| Caption only in the old app cache; source track known embedded and retained | Verify regeneration separately; not a preserved edited file |
| Edited caption resides outside planned backup | Block cutover for that track until copied and checked |
| Unknown provenance and replacement appears to play | Unverified; content equivalence not established |

This worksheet doesn't change storage settings or run Jellyfin. [Jellyfin issue 18941](https://github.com/jellyfin/jellyfin/issues/18941) describes separate extraction and external subtitle behavior; check the version and actual destination rather than assuming one setting covers both.
