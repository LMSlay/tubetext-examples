# Check standalone subtitles before HLS packaging

A caption file can contain accurate words and cue times yet display late in a streaming player. If subtitles are fine when played against the exact source recording but shift in an HLS rendition, paying for a second transcription may not fix anything.

This is a diagnostic checklist for a recording you own or are authorized to process. It is not an HLS player, packager, or live integration test.

## Separate the three timelines

1. **Source recording:** identify the exact audio/video revision, not just its title or URL. Keep duration, language, and three or more spoken anchors.
2. **Standalone subtitles:** check the exported cue against that recording. Confirm the cue start and end, text, and intended language. If the cue itself is wrong, repair that cue or the source alignment.
3. **Streaming rendition:** keep the cue file unchanged while checking how the packager and player map its timestamps. Record container, discontinuity sequence, player version, and whether the cue appears before and after a timeline reset.

The same subtitle content can behave differently across playback paths. In [Jellyfin #16647](https://github.com/jellyfin/jellyfin/issues/16647) the reporter observed roughly ten seconds of subtitle delay on a particular fMP4 HLS configuration; [PR #17299](https://github.com/jellyfin/jellyfin/pull/17299) was merged October 13, 2026. The reported cause was a timestamp mapping specific to that packaging implementation. Do not generalize its numeric offset to every fMP4 or TS stream.

In [hls.js #7850](https://github.com/video-dev/hls.js/issues/7850) subtitles went missing after stream discontinuities on the reported version. The related [PR #7852](https://github.com/video-dev/hls.js/pull/7852) merged May 20, 2026. These are historical upstream examples, not TubeText defects or proof that every deployment is fixed.

## Inspect an authorized recording and rendition before regenerating

- Compare the original cue against the exact media, using a clear word at the beginning, middle and end. A same-length replacement can still be different media.
- Play the same rendition in your supported player and record observed cue offsets. Test seeking and resuming after each discontinuity, not only starting at zero.
- If the delivered segment is WebVTT, inspect the timing relationship described in [RFC 8216 §3.5](https://www.rfc-editor.org/rfc/rfc8216#section-3.5): `X-TIMESTAMP-MAP` relates a local cue time to the media presentation clock; MPEG timestamp units are 90 kHz. A segment with no cues is not necessarily a broken transcript. Timing across discontinuities and wraparound needs the correct media clock context.
- Do not apply an arbitrary ten-second correction globally or use the wall-clock publishing time as a playback timestamp. If the authorized stream's media clock or rendition identity is unavailable, leave the diagnosis unknown and inspect the packaging/player logs instead.
- A standalone WebVTT or SRT file is not a segmented HLS subtitle playlist. If you need streaming output, use your own supported packager and verify the final rendition separately.

## Example decision worksheet

All values below are fictional, for reasoning about what to inspect next. They are not actual player or Actor output.

| Case | Expected speech | Standalone cue start | Stream display start | Same media verified? | Next check |
| --- | ---: | ---: | ---: | --- | --- |
| A | 12.0s | 12.0s | 12.0s | Yes | Aligned at this anchor only |
| B | 12.0s | 12.0s | 22.0s | Yes | Rendition timing, not another ASR job |
| C | 12.0s | 15.0s | 15.0s | Yes | Source cue alignment |
| D | 120.0s | 120.0s | missing | Yes | Check segment/cue delivery after boundary |
| E | 12.0s | 12.0s | 22.0s | No | Verify the media revision first |
| F | 12.0s | 12.0s | unknown | Yes | Obtain playback observation |

In case B the standalone error is 0 seconds and the stream display error is +10 seconds. In C both are +3 seconds. Case D has no measured stream offset. Cases E and F cannot establish the playback mapping. The same cue number or episode ID is not evidence that different revisions share a timeline.

## Where TubeText fits

The [Podcast Transcript Actor input schema](https://apify.com/tubetext/podcast-transcript/input-schema) documents optional `includeVtt`, `includeSrt` and `includeSegments`. Its text and timing outputs can be checked against the exact authorized recording before a separate delivery pipeline. The [YouTube Transcript Actor output schema](https://apify.com/tubetext/youtube-transcript-fast/output-schema) documents optional SRT and timestamped text, not HLS packaging. Use native publisher subtitles when they already meet your needs; don't pay for AI fallback merely because a player has a timing problem.

The Actors do not establish your packaging clock, player offset, media-byte identity, discontinuity behavior or production playback acceptance. Review the current [podcast pricing](https://apify.com/tubetext/podcast-transcript/pricing) and [YouTube pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing) before starting any paid processing; no Actor was run for this checklist.

Keep a small acceptance log with the recording revision, subtitle revision, language, container, continuity interval, expected time, standalone cue time, observed stream time and decision. Validate more than one anchor before declaring a timeline correct.
