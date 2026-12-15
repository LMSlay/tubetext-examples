# Verify episode identity before retrying subtitle lookup

If captions load when you open an episode manually but not when autoplay reaches it, compare what the two routes identify before retrying the lookup. A title match or a visible player is not proof that both routes requested the same episode.

1. **Start with the same intended episode and cut.** Choose the authorized episode that you can reach both ways. Record the catalogue namespace and stable series and episode identifiers when available, season and episode numbers, the series release year, and the source cut. The year the episode aired is not necessarily the series release year.
2. **Compare the handoff on each route.** On the manual route, record the identity that successfully selected the approved track. On autoplay, compare the identity handed off after the transition. If catalogue IDs differ in kind, resolve what they identify rather than comparing bare strings. A missing year is not decisive if a reliable identifier uniquely resolves the same series.
3. **Distinguish ambiguity from a completed empty lookup.** If the route loses the information needed to choose between same-title series, record identity unresolved. If the identity is verified but the lookup timed out, record lookup unverified. Only a completed lookup for the confirmed identity can support “no matching track in this lookup,” not “no subtitles exist.”
4. **Check the selected track in playback.** Keep the known-good track for its own episode, but do not carry it across the transition. On the intended episode, confirm language and cut, then verify a known cue in delivery playback. Retry only after the identity or lookup problem is understood; a new transcription will not fix a wrong catalogue match.

| What you observe | What to report |
| --- | --- |
| Identical series titles, no stable identity and missing distinguishing year | Identity unresolved |
| Unique matching IDs despite the missing year, and correct cut | Identity verified; continue checking the lookup and track |
| Track appears, but it belongs to the previous episode | Wrong episode |
| Correct episode and cut, lookup completed with no match | No matching track in this lookup |
| Match found, but no cue yet checked in the delivery player | Playback not verified |

**Example:** Two fictional series share a name but started in different years. Manual selection passes a stable series ID and season 2, episode 3. Autoplay passes only the title and the same season and episode numbers. Even if autoplay offers a track, don't assume it belongs to the intended series; confirm the namespace and series ID first.

[NuvioTVSmart issue #2184](https://github.com/NuvioMedia/NuvioTVSmart/issues/2184) describes a subtitle lookup difference after autoplay, where context reported as missing included the release year. That report was not reproduced. This checklist was exercised against 12 synthetic decisions; no player, media, or subtitle provider was tested.
