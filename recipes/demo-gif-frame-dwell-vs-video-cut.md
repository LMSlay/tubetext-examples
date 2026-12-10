# Check the exported demo GIF, not just the video cut

A click or confirmation can look clear in the source MP4 and disappear in the GIF. The export can crop it, resize it, or leave the relevant frame visible for too little time. A transcript of the source cannot tell you whether the GIF communicates the same step.

1. List three visible anchors: the target before the click, the click itself, and the confirmation. Check each in the actual export at the width where readers see it.
2. If a frame exists but is hard to see, distinguish **short dwell** from **small scale**. Extend the visible action or crop around the control; simply enlarging text in an unused source file won't change an already exported GIF.
3. Watch the loop seam. Readers should be able to distinguish completion from reset. Don't depend on narration to explain that distinction in a silent image.

For a local timing check with [FFprobe](https://ffmpeg.org/ffprobe.html), inspect the decoded container's streams and packet timing:

```bash
ffprobe -v error -show_entries stream=codec_type:packet=pts_time,duration_time \
  -of json demo.gif
```

A synthetic four-frame GIF measured .500, .060, .220, and .500 seconds of dwell and contained a video stream only. A frame present for .060 seconds is not necessarily readable; measure the exported image and then watch it on the target page, where player behavior can differ. This fixture tests export inspection only. No transcription Actor or reader test was run.

If timing is wrong in the editable cut before the GIF was made, see [mapping captions after a local speed change](caption-time-map-for-one-speed-ramped-section.md).
