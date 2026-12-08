# Match HLS subtitle segments by timeline, not by sequence number

If captions jump after a live playlist rolls forward, check which video intervals the caption segments belong to before adding a global offset. The same media sequence number in two different playlists can refer to different points in the presentation.

[RFC 8216](https://www.rfc-editor.org/rfc/rfc8216.html#section-4.3.3.2) defines two different numbers. `EXT-X-MEDIA-SEQUENCE` gives the number of the first listed segment in that playlist. It helps track a segment when **that playlist** reloads. `EXT-X-DISCONTINUITY-SEQUENCE` gives the first listed segment's discontinuity number; add one for each preceding `EXT-X-DISCONTINUITY` in that playlist. Across renditions, use the segment's place on the presentation timeline and its discontinuity number together, as described in [the client rules](https://www.rfc-editor.org/rfc/rfc8216.html#section-6.3.2).

## A sliding-window example

These fictional intervals are already on a common timeline. They do not mean that each playlist starts at presentation time zero.

| Rendition and media sequence | Presentation interval | Discontinuity sequence |
|---|---|---|
| Video 500 | 0–6 s | 7 |
| Video 501 | 6–12 s | 8 |
| Video 502 | 12–18 s | 8 |
| Caption 500 | 6–12 s | 8 |
| Caption 501 | 12–18 s | 8 |

Caption 500 matches video 501. Joining 500 to 500 picks the prior interval and crosses a discontinuity. Joining on discontinuity 8 alone is ambiguous: it includes both video 501 and 502. Use timeline overlap within the same discontinuity when segments in the tracks have different boundaries.

If the playlists come from different live windows, preserve capture time and verify a common timing reference before aligning them. For WebVTT cues inside an HLS segment, [check the timestamp map separately](hls-webvtt-timestamp-map.md). A missing interval or uncertain time mapping is not evidence that nobody spoke. Don't fetch restricted renditions to fill a gap.

[TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast) is an option for caption exports on accessible inputs; this guide is not a claim that it reconstructs HLS segments. The example checks synthetic metadata only. No stream, Actor or downloader was run.
