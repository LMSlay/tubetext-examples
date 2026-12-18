# Verify external captions on the actual HLS playback route

A subtitle track can be visible in a media server and still be absent from the stream an iPhone receives. If a short, known-good caption file plays in a browser but not in the app, check the delivery route before re-transcribing.

## Compare what the two players receive

1. Use the same authorized item, track language and playback position. Record whether each client direct-plays the file or uses a repackaged stream. Use permitted player diagnostics or your own server's logs and omit session tokens from anything you share.
2. For a route serving **external WebVTT through HLS**, inspect the actual multivariant playlist requested by the failing client, not the one produced for another session or player. Check for `EXT-X-MEDIA:TYPE=SUBTITLES`, a rendition URI, and a matching `SUBTITLES` group on the **selected variant**. A group on another variant is not evidence that the selected one has captions. Embedded captions and direct-play sidecars have different delivery paths.
3. Load that rendition's playlist and a segment overlapping a known cue, under the same authorized playback context. A successful manifest request doesn't prove the subtitle segment is available. For Apple playback, [Apple's HLS authoring specification](https://developer.apple.com/streaming/hls-authoring-specification-for-apple-devices.html) specifies WebVTT with `X-TIMESTAMP-MAP` or IMSC1 in fragmented MP4. An SRT file that worked as a separate download is not an HLS WebVTT rendition.
4. Compare the cue text and its mapped time with the known scene. Check audible dialogue in the failing client; don't infer success from the track picker. If the delivery checks pass and the text still does not display, focus next on track selection and player behavior.

| What you observe | What to check next |
| --- | --- |
| Track exists in server UI; selected variant has no matching subtitle group | Delivery or repackaging for that route |
| Group and playlist exist; cue segment fetch fails | Same-session URL, authorization or upstream delivery |
| Segment contains the cue but it appears at the wrong time | Timestamp mapping against a known scene |
| Time and segment checks pass; no text on target player | Track selection and rendering on that client |
| Correct cue visibly plays in both target clients | Accept only the clients and routes actually checked |

Use your original reviewed SRT/VTT for the comparison. If you truly lack captions, check the available timed exports and pricing for [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast) if the source is an authorized YouTube video; a new export won't fix a missing playback rendition.

[Swiftfin #2534](https://github.com/jellyfin/Swiftfin/issues/2534) is a motivating report, not a diagnosis or confirmed fix. The checks here are illustrated with synthetic cases; no target device or media server was tested.
