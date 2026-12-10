# Tell an empty HLS subtitle interval from a missing segment

If a caption export has a gap, first check whether the subtitle rendition actually delivered a readable WebVTT segment for that part of the video. A valid segment with zero cues and a segment your exporter couldn't read are different results.

[RFC 8216 §3.5](https://www.rfc-editor.org/rfc/rfc8216.html#section-3.5) allows an HLS WebVTT segment to contain no cues. That means this **rendition** has nothing to display in that segment's time interval. It does not mean the speakers were silent, that another rendition lacks captions, or that captions were never produced. The segment header can also come from the playlist's declared initialization section; resolve it before judging the payload.

## Record what happened per interval

| What the exporter observes | What to record |
|---|---|
| Segment and any required initialization fetched and parsed; zero cues | Valid interval with no captions in this rendition |
| Timeout, unsuccessful HTTP response, or segment missing from the captured playlist window | Unknown coverage; don't turn it into an empty interval |
| HTTP success, but payload is HTML or fails to parse as WebVTT | Invalid payload, not an empty cue list |
| A cue continues into an adjacent segment | Carry its full intended timing; don’t truncate it at the segment boundary |

For a static example, consider three consecutive six-second intervals. The first contains cues, the second parses with no cues, and the third is unavailable. Report 12 seconds of inspected coverage, six of those with no cues in the selected rendition, and six seconds unknown. Don't call the entire 18 seconds complete. This is a synthetic example, not a completed stream capture.

If you need subtitles for words spoken in a verified zero-cue interval, check the intended language/rendition against the audio. If the interval is unknown, first resolve the source or fetch problem through authorized access; don't pay to reprocess the whole video just because an export is incomplete.
