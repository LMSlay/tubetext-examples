# Verify an embedded subtitle track before retranscribing a broadcast

A playback menu can list a subtitle track even when the player cannot decode or display it. If the captions are missing, verify the existing track before ordering a new transcript.

1. **Fix the comparison window.** Use a recording or replay you are authorized to inspect. Record the exact cut, player version, subtitle track ID (or stream ID), language, caption format, and a time range where captions are expected. Check live and replay separately if both are deliverables; a working track in one does not prove the other works.
2. **Check the selected track, not just the menu.** Confirm it is the intended language and purpose, not a similarly named sibling track. If existing diagnostics report no decoder on that track, treat the playback path as unverified. Successful initialization of a different codec, a sibling track, or a separate decoder does not establish that the selected track works in this player.
3. **Separate incoming data from displayed captions.** When you have permission to inspect existing read-only diagnostics, look for subtitle data in the same window, decoded cues, and captions actually displayed on the target player. Note which stages you could not see. If no subtitle data was observed, say which window was checked; don't call the entire source captionless. If cues exist but are invisible, check the selected layer and display settings before retranscribing.
4. **Reuse only what you confirmed.** Compare an early and late spoken landmark against the visible captions, and recheck after any cut or stream change. If a compatible, approved caption track already matches this cut, preserve that version rather than paying again. Escalate missing or unreadable ranges for review before commissioning replacement captions. Do not overwrite originals.

| Evidence | What it establishes |
| --- | --- |
| Listed track, no decoder for the selected path | The menu alone cannot confirm usable captions |
| Decoder initialized, no data observed in the window | No subtitle data was observed there; other windows remain unknown |
| Data observed, no cues | The path has not established decoded captions |
| Cues present, no visible overlay | Caption display has not been verified |
| Visible captions match the target cut and language at checked points | Those samples pass; full delivery still needs its required review |

[AetherEngine issue #1281](https://github.com/superuser404notfound/AetherEngine/issues/1281) records a reported DVB teletext track visible in selection but without an initialized decoder in that playback path. The linked [diagnostic logging change](https://github.com/superuser404notfound/AetherEngine/commit/3ea74d350) does not establish a fix. This checklist is source and playback QA, not a codec workaround or a TubeText decoding claim.
