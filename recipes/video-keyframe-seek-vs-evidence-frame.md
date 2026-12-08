# Check that a video evidence frame came from the claimed time

If a screenshot labeled “1.2 seconds” shows the previous shot, check how it was extracted. A keyframe is a point from which decoding can begin. The decoder may start earlier than your requested timestamp and then discard earlier frames. [FFmpeg's seek documentation](https://ffmpeg.org/ffmpeg.html#Main-options) explains why disabling accurate seek or using stream copy can retain that earlier part.

### Reproduce it with a three-second synthetic clip

This clip is black for the first second and white afterward. Force keyframes at 0 and 2 seconds, then extract one frame at the requested time with and without accurate seek. Requires FFmpeg with `libx264`.

```sh
ffmpeg -v error -y \
  -f lavfi -i 'color=black:s=96x64:r=10:d=1' \
  -f lavfi -i 'color=white:s=96x64:r=10:d=2' \
  -filter_complex '[0:v][1:v]concat=n=2:v=1:a=0[v]' -map '[v]' \
  -c:v libx264 -g 20 -keyint_min 20 -sc_threshold 0 sample.mp4
ffmpeg -v error -y -ss 1.2 -i sample.mp4 -frames:v 1 -fps_mode passthrough accurate.png
ffmpeg -v error -y -noaccurate_seek -ss 1.2 -i sample.mp4 -frames:v 1 -fps_mode passthrough fast.png
```

In FFmpeg 7.1.5, `ffprobe -skip_frame nokey` found decoded keyframes at 0 and 2 seconds. The accurate image was white (pixel RGB 255,255,255); the extraction with accurate seeking disabled and timestamp passthrough preserved the earlier black frame (RGB 0,0,0). This compares the stated commands, not every playback or export pipeline. Real sources can have an initial offset, unequal frame intervals, edits or a different keyframe pattern.

For an evidence sheet, keep the original media ID, requested time and checked frame or short interval. Decode around the boundary using accurate seeking and inspect the frames on both sides before reporting the first appearance of a CTA, prop, or title. Don't use the name of a screenshot, the start of a fast-cut export, or a keyframe alone as proof of when it originally appeared.

[TubeText Video Breakdown AI](https://apify.com/tubetext/video-breakdown-ai) documents shot timecodes for review. Use these as starting points for checking media you are authorized to inspect, rather than proof of frame-level exactness. TubeText Labs maintains the Actor; only local synthetic media was tested.
