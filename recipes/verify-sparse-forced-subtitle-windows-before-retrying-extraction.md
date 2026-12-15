# Verify sparse forced-subtitle windows before retrying extraction

A five-minute stretch of a film can legitimately contain no forced subtitles. An empty response for a stretch that should translate a sign or a line of dialogue is a different result. Check both before retrying extraction or replacing a track.

## Compare two neighboring windows

1. Record the exact asset version, selected track and timeline in the player you need to deliver. A language label alone cannot distinguish the full dialogue track from a forced track.
2. From an independent reference for that same cut and track, such as a reviewed playback or a verified cue inventory, find one known-empty window and one neighboring window with a known cue. Record the source start/end and the expected cue timestamp. If there is no independent reference, mark the expectation unknown.
3. For each window, check whether the result finished, whether it belongs to that exact request, and whether the known cue appears in the delivery player at its source time. If you seek from A to B, a late result for A cannot mark B complete. If a cue sits on a boundary, test a range that includes it clearly before interpreting a blank result.

| Observation for the current window | Record it as |
| --- | --- |
| Finished, empty, with independent evidence that no cue belongs in the window | Verified blank |
| Finished, empty, but a cue is expected | Missing expected cue |
| Finished, empty, and cue coverage is unknown | Empty, unverified |
| Still loading, timed out, or not shown to have completed | Incomplete, even if the HTTP status was 200 |
| Cue data present but expected cue absent in playback | Check rendering and cue coverage separately |
| Expected cue visible in the delivery player at the checked timestamp | Display verified for that cue, not the whole asset |

**Example:** On an invented cut, 02:00–02:30 has no forced cues. A translated sign is expected at 02:46 in 02:30–03:00. Identical empty results can mean that the first interval is correct and the second is missing a cue. If the first response arrives after a seek to the second interval, file that result under the first interval only.

Keep the original subtitle track. A new speech transcript is not a replacement for a reviewed on-screen translation. If the known-cue check fails, report the cut, track, window, expected timestamp and observed completion separately before considering another extraction.

[Silo Server issue #6335](https://github.com/Silo-Server/silo-server/issues/6335) describes a selected PGS track, repeated empty HTTP responses and a lingering loading message. That report does not establish why the result was empty or whether any particular window had a cue. [Matroska's forced flag notes](https://www.matroska.org/technical/notes.html#forced-flag) give examples of tracks used for translated on-screen text and foreign-language dialogue. This checklist was reviewed against 11 synthetic decisions; no media was extracted and no player or service was tested.
