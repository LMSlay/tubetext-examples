# Check an MP4's visible orientation before comparing short-video hooks

An MP4 can store wide frames while telling a player to turn them upright. If an exported contact sheet looks sideways but the published clip looks vertical, inspect the file's display rotation before scoring the layout, on-screen text or hook. Do not infer a crop from width and height alone.

## Reproduce with a one-second synthetic clip

Run in a scratch directory with FFmpeg 7.1 or a build that supports `-display_rotation`. No uploaded clips are required.

```bash
ffmpeg -v error -f lavfi -i 'testsrc2=size=320x180:rate=5' \
  -t 1 -c:v libx264 base.mp4
ffmpeg -v error -display_rotation:v:0 90 -i base.mp4 -c copy rotated.mp4

ffprobe -v error -select_streams v:0 \
  -show_entries stream=width,height:stream_side_data=rotation \
  -of json rotated.mp4

ffmpeg -hide_banner -i rotated.mp4 -frames:v 1 -vf showinfo -f null -
ffmpeg -hide_banner -noautorotate -i rotated.mp4 -frames:v 1 -vf showinfo -f null -
```

On FFmpeg 7.1.5, `ffprobe` showed stored dimensions **320×180** and rotation **90°**. The first frame reaching `showinfo` was **180×320** with default autorotation and **320×180** with it disabled; both started at **0 seconds**. The clip's display orientation changed, not the first-frame timestamp. This tests local FFmpeg behavior, not any social platform's player or transcoder.

## Compare the right frames

1. Compare frames from the same version and source moment. Check an upright render before counting typography overlap or reporting that a product is off-screen.
2. If you bake rotation into pixels for an editor, use a new file and check it again so the player doesn't apply an additional turn. Preserve the source. Player overlays, safe areas and actual crops still need their own checks.
3. [TubeText Video Breakdown AI](https://apify.com/tubetext/video-breakdown-ai) can help compare hooks and shot changes on supported finished public videos. Check the presented frame if orientation matters; this recipe does not verify the Actor's decoder or that it accepts an arbitrary local MP4. No Actor ran.

Sources: [FFmpeg display rotation and autorotate](https://ffmpeg.org/ffmpeg.html), [FFprobe reference](https://ffmpeg.org/ffprobe.html).
