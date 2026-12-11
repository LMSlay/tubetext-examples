# Check the reference track before shifting an external SRT

An embedded subtitle track is not automatically a good timing reference. It may contain only forced captions, belong to another language or cut, or be different from the track the player is showing. Keep the source SRT unchanged and test on a copy.

1. **Identify both tracks.** In the player, select the embedded reference and the external file explicitly. Record the actual stream or file, language, whether it is forced, and the media version. The [ffprobe stream report](https://ffmpeg.org/ffprobe.html) can help inventory embedded streams, but does not establish which track is displayed, whether it covers the dialogue, or which file the player picked.
2. **Check three matching spoken cues.** For each one, subtract the reference cue's time from the external caption's time. In the convention below, a positive result means the external caption is late. Avoid using a title card or a cue you cannot identify in both files.
3. **Make the smallest warranted change.** A steady +2 s suggests moving the copy 2 s earlier. An increasing gap suggests a rate or edition mismatch; don't apply one offset. If the reference is sparse or ambiguous, stop and find a better reference. Check the exported copy in the intended player with the embedded track disabled.

| Synthetic case | Start / middle / end | Decision |
| --- | --- | --- |
| Same cut, constant offset | +2.0 / +2.0 / +2.0 s | Try shifting the copy 2.0 s earlier |
| Increasing delay | +2.0 / +4.0 / +6.0 s | Check time scale or edition first |
| Missing passage | +0.1 / no matching cue / +4.3 s | Check for an edit; no global shift |
| Forced stub only | No matching dialogue at two anchors | Reject as a full-dialogue reference |

If captions display but automatic alignment never runs, confirm that the player actually selected and processed the external file; displaying it is not evidence of alignment. The examples above are synthetic, not player or TubeText test results. See [reported reference-selection failure](https://github.com/smacke/ffsubsync/issues/238) and [an offline sidecar report](https://github.com/NuvioMedia/NuvioMobile/issues/2900). If you are checking a YouTube transcript rather than syncing an existing file, see the [TubeText YouTube Transcript Actor](https://apify.com/tubetext/youtube-transcript-fast); this recipe does not claim it aligns local subtitles.
