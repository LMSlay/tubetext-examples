# Check HDR frame rendering before judging an on-screen overlay

An HDR video can show readable white lettering in a player while a careless frame export makes that lettering look washed out or blends it into the background. A different appearance in two exports is a signal to check rendering, not evidence the lettering changed.

1. Pick the same source version, video stream and decoded frame for both checks. A seek to a nearby frame can miss a short overlay on its own.
2. Inspect the stream's transfer, primaries and matrix. FFmpeg labels PQ as `smpte2084` and HLG as `arib-std-b67`. Do not treat a 10-bit pixel format alone as proof of HDR or missing tags as proof of SDR.
3. Compare the frame in an appropriate player and in a controlled export. If the output must be SDR, use a confirmed HDR-to-SDR conversion and document its settings. [FFmpeg's setparams filter](https://ffmpeg.org/ffmpeg-filters.html#setparams) sets frame properties rather than transforming pixel values; retagging output is not a substitute for [tone mapping](https://ffmpeg.org/ffmpeg-filters.html#tonemap).
4. If the text is still unreadable, report that state and the rendering conditions. Do not infer that a disclosure, subtitle, or product label was absent.

Read-only inspection of an authorized local file:

```sh
ffprobe -v error -select_streams v:0 \
  -show_entries stream=pix_fmt,color_transfer,color_primaries,color_space \
  -of json input.mp4
```

| Synthetic observation | Next check |
| --- | --- |
| `smpte2084` transfer | Validate the PQ-to-output rendering path |
| `arib-std-b67` transfer | Validate the HLG-to-output rendering path |
| `yuv420p10le`, transfer unknown | Verify the source; do not choose a transform from bit depth alone |
| Subtitle legible only in one export of the same frame | Document and reproduce both rendering paths before reporting its contents |

[TubeText Video Breakdown AI](https://apify.com/tubetext/video-breakdown-ai) can help shortlist candidate moments in authorized videos. This checklist applies to independently verifying those frames; it doesn't describe an Actor color pipeline or guarantee the OCR result. These are static metadata cases, not a tested guarantee of HDR render accuracy. For timing, see [checking the sampled frame](video-keyframe-seek-vs-evidence-frame.md).
