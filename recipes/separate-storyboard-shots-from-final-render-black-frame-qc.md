# Separate storyboard shots from final-render black-frame QC

A storyboard can be useful for reviewing creative structure while still missing single-frame render defects. This is especially important when an editor must approve a specific final export.

An [Adobe Premiere community report](https://community.adobe.com/bug-reports-728/warp-stabilizer-causing-black-frames-at-transitions-1640267) describes intermittent one- or two-frame black images near transitions, even when the same timeline is exported more than once. A second editor reported the cost of inspecting long deliveries frame by frame. In December 2026 the community manager asked for further reproduction details and suggested inspecting the final export. The issue was under investigation, not proof of a defect in every timeline or every export.

## Why the shot list is not a QC certificate

The [TubeText Shot-by-Shot Video Analysis FAQ](https://apify.com/tubetext/shot-by-shot-video-analysis) says flash frames are discarded and shots shorter than 0.4 seconds are merged; `cutDetection` records adjustments. This is appropriate for a creative storyboard, not a promise that every frame is represented by a distinct shot. At 24 fps one frame lasts about 0.0417 seconds and two about 0.0833 seconds, both shorter than 0.4 seconds. An absent black-shot row cannot establish that the underlying file is clean.

Keep the storyboard for creative notes and scan the exact final file independently. For authorized media, [FFmpeg's blackframe filter](https://ffmpeg.org/ffmpeg-filters.html#blackframe) reports individual dark-frame candidates with frame number, black-pixel percentage and timestamp. The following local command only reads the example file and writes a log; it does not alter the media:

```sh
ffmpeg -hide_banner -nostats -i final-export.mkv \
  -map 0:v:0 -vf blackframe=amount=98:threshold=32 -an -f null - 2>blackframes.log
```

For files containing multiple video streams, confirm which stream is the deliverable before choosing the stream index. Preserve actual presentation timestamps, especially for variable frame rate video, and review adjacent frames in the same file. Log thresholds and FFmpeg version; HDR, letterboxing, fades, and very dark intended images can alter interpretation. The filter identifies candidates rather than judging editorial intent.

Do not rely solely on the default printed intervals of `blackdetect`: the documented default minimum duration is two seconds, so one- and two-frame intervals can be absent from the ordinary interval log. It also provides frame metadata and supports other settings, but a long-interval-only report is not suitable evidence of single-frame coverage.

## Reproducible small synthetic example

A local offline check used FFmpeg 7.1.6, no media from customers and no Actor. The test video was generated from seven monochrome YUV420P segments, at 24 fps and 64×64, with known frame counts:

```text
24 white | 1 black | 24 white | 2 black | 24 white | 48 black | 24 white
```

It contained 147 decoded frames. The per-frame filter flagged exactly frames 24, 49–50 and 75–122 (zero-based indices), 51 frames in total. `blackdetect=d=2` printed only the two-second interval, 3.125–5.125s. This demonstrates the difference in this fixture, not a benchmark for real-world video or a TubeText runtime test.

| Scenario | Evidence | Editorial disposition |
| --- | --- | --- |
| One-frame black at index 24 | Flagged | Inspect; unexpected if not in approved sequence |
| Two adjacent black frames at 49–50 | Flagged | Inspect as a contiguous candidate |
| 48-frame black at 75–122 | Flagged | If the approved edit confirms deliberate black, record as expected |
| An intended dark image below detection threshold | Not flagged in a separate hypothetical case | Not evidence of an unexpected black frame; still subject to visual QC |
| A different export of the same timeline | Not scanned | Unknown; do not reuse the first file's QC sign-off |

Track an immutable file identity, stream, scan completion/error, frame/timestamp candidates and decisions `expected`, `unexpected` or `unreviewed`. A verified full scan with zero candidates means only that no frame matched those settings. It does not rule out other render defects. Do not auto-delete a flagged frame: the final render and editorial instructions determine what should change.

Use [current pricing](https://apify.com/tubetext/shot-by-shot-video-analysis/pricing) if a new storyboard analysis is actually needed. Frame-level QC and the existing storyboard are separate tasks.
