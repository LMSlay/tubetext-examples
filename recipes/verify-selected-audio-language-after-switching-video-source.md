# Verify the selected audio language after switching video sources

A player can keep showing **Português (Brasil)** after switching sources even though the new track at the same index is in a different language. Before transcribing an authorized clip, verify the actual audio selected **in the new source**. The subtitle language is a separate check.

1. Record the target language and role, for example `pt-BR`, main dialogue, not commentary or audio description. Note whether a regional fallback is allowed. [RFC 4647 lookup](https://www.rfc-editor.org/rfc/rfc4647.html#section-3.4) gives a way to match language tags, but your fallback policy should be explicit. A generic `pt` tag doesn't confirm Brazilian Portuguese.
2. After the switch, inventory/select the **new** source's tracks. For HLS, [RFC 8216's rendition attributes](https://www.rfc-editor.org/rfc/rfc8216.html#section-4.3.4.1) include `LANGUAGE`, `NAME`, `DEFAULT`, and optional `CHARACTERISTICS`. Track numbers can change across sources. Treat the advertised language and role as candidates, not proof of what plays. Don't reuse a track number from the old source.
3. Play a short segment with recognizable speech and confirm the selected stream. If the preferred track is unavailable, show the actual fallback, or pause when exact language is required. If metadata or playback is unavailable, record **unverified**, not a pass.
4. Check the intended subtitle independently. For ASS, verify it is offered and renders at an expected cue. A switch can retain the correct audio while losing its captions; an ASS track in a local file or sidecar is not proof it is part of an HLS rendition or can be drawn by every player.

## Example cases with invented tracks

| New source | Expected decision before transcription |
| --- | --- |
| Source A main `pt-BR` is track 1; source B main `pt-BR` is track 3 and new track 1 is English | Select B track 3 and verify playback |
| B also has `pt-BR` commentary at track 2 | Use main dialogue, not the first language match |
| B has only European Portuguese main dialogue | Stop under exact-match policy; identify `pt-PT` only if that fallback is allowed |
| B says only `pt` | Regional variant unverified; listen before labeling `pt-BR` |
| B labels the track `pt-BR`, but heard audio is English | Record a metadata/playback mismatch; don't proceed as `pt-BR` |
| B's `pt-BR` audio is verified but its ASS subtitles don't render | Audio can be used if transcription is the only goal; subtitle check fails independently |

[Animonkey Desktop #37](https://github.com/DaniHRE/animonkey-electron/issues/37) describes a real provider-switching need. This is an independent checklist, not a fix to that player. [TubeText Podcast & Video Transcript](https://apify.com/tubetext/any-video-podcast-transcript) can be considered for supported authorized audio after selection; it doesn't select the audio track in another player's session. No third-party media, player, or Actor was run for the example.
