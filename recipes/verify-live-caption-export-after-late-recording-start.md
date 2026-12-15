# Verify live caption export when recording begins after listening

Live captions may use a stream clock while a saved clip begins later. Identical text in a plain transcript does not prove that its SRT, VTT, ASS, or timestamped JSON export uses the clip's clock.

## Compare an immediate start and a late start

Use authorized synthetic media with identifiable words near the start and end. Do one capture starting with the source and another starting after a known pre-roll, for example after 45 seconds of listening. Record the actual audio origin and duration for each saved clip. If the app changes transcription chunks or engines, repeat across that boundary.

For an illustrative 17-second clip whose true recording origin is stream time 45.000 s:

| Verified cue interval on the original stream | Expected interval in the exported clip |
| --- | --- |
| 44.500–45.600 s | 0.000–0.600 s if partially overlapping cues are retained |
| 46.000–47.300 s | 1.000–2.300 s |
| 60.000–61.100 s | 15.000–16.100 s |
| 63.000–63.500 s | Outside; do not include |

First establish the clock of **each** endpoint. Do not subtract the same origin from an endpoint already relative to the clip or an engine chunk. Translate both endpoints to a common time base, then subtract the clip origin, clip overlap as your export specification requires, and serialize in the destination's units. If the mapping or duration is unavailable, flag the cue rather than inventing an end time.

Check that each retained cue has positive duration after output rounding and fits the clip. Compare two real rendered cues, including a late cue, against the exact exported media in the destination player. A silent lead-in may place the first valid word after zero; do not force it to zero.

[R-TP0 #153](https://github.com/cag0x/R-TP0/issues/153) reports zero-duration subtitle cues and a first cue at 46 seconds in a 17-second capture, even though the plain text was complete. The issue notes a development fix; this static TubeText checklist does not reproduce it or verify a released version. If the source timestamps already exist and are authoritative, check export timing before considering retranscription.
