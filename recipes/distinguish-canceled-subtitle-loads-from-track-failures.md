# Distinguish a canceled subtitle load from a track failure

When someone switches videos or subtitle tracks, an older request may finish after the new selection. Its result should not change what the current player shows, or be reported as an error for the current track.

## Verify selection, lifecycle, and delivery

1. **Identify the selection.** Record media ID, source revision, track ID, language and a selection ID. A later selection of the same track is still a new selection. Apply completion, error and UI updates only to the active one.
2. **Separate cancellation from failure.** A deliberate switch, subtitles toggled off, or leaving the page can supersede a load. A timeout, HTTP failure, malformed track, or renderer failure on the active selection still needs a report. Preserve the reason in diagnostics. An abort signal is not proof that a remote server stopped work or reversed a charge.
3. **Check actual captions.** A successful fetch or renderer initialization isn't enough. Play a known cue and confirm the current track appears. Test using authorized local fixtures with distinctive text for each track. Verify that a late result from the previous selection can't draw on the player, clear the current state, or show a stale error.
4. **Count separately.** One selection may trigger a check and a body request, and may also load fonts or retry. Count logical selections and actual subtitle-body requests separately; neither observation on its own establishes bytes billed or duplicate charges.

| Fictional check | Expected result |
| --- | --- |
| Delay A, switch to B, B shows its expected cue; A later fails | B remains visible; no error for A in the active player |
| A is the only selection and its track returns 404 | Report A's active-track failure |
| B returns HTTP 200 but the cue never appears | Do not claim the subtitle rendered successfully |
| Switch off while A is loading, then turn A on again | The original A result can't update the new A selection |

[mediaServer's public report](https://github.com/aminnausin/mediaServer/issues/380) describes both an extra request and a false error on switching. That report doesn't establish duplicate billing. The [DOM abort specification](https://dom.spec.whatwg.org/#dom-abortcontroller-abort) describes abort signaling. If a usable track already exists, start with the player state rather than re-transcribing the recording.
