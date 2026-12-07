# Check pixel shape before comparing video frames and on-screen text

A video with 320×240 stored pixels can display as 16:9. If a contact sheet treats every pixel as square, letters may look squeezed even though the player displays them correctly. Check the sample aspect ratio (SAR, the shape of a stored pixel) and display aspect ratio (DAR, the shape of the full displayed picture) before calling this a crop or a design change.

## Reproduce it offline

These commands make a one-second synthetic clip and two comparison copies in a scratch directory. The example uses an upright source with no intentional rotation or crop.

```bash
ffmpeg -v error -f lavfi -i 'testsrc2=size=320x240:rate=5' \
  -t 1 -vf setsar=4/3 -c:v libx264 input.mp4
ffmpeg -v error -i input.mp4 -vf 'scale=448:252,setsar=1' -c:v libx264 baked.mp4
ffmpeg -v error -i input.mp4 -vf setsar=1 -c:v libx264 wrong.mp4

for f in input.mp4 baked.mp4 wrong.mp4; do
  echo "$f"
  ffprobe -v error -select_streams v:0 \
    -show_entries stream=width,height,sample_aspect_ratio,display_aspect_ratio \
    -of csv=p=0 "$f"
done
```

FFmpeg 7.1.5 reproduced these results:

| Copy | Stored width × height | SAR | DAR |
| --- | --- | --- | --- |
| Input | 320×240 | 4:3 | 16:9 |
| Scaled to preserve the display shape | 448×252 | 1:1 | 16:9 |
| SAR reset without scaling | 320×240 | 1:1 | 4:3 |

The input's stored ratio is 4:3; multiplying it by its pixel ratio of 4:3 gives 16:9. Resetting SAR alone changes how the same raster is displayed. The scaled copy changes the raster to preserve shape for square-pixel previews; it does not recover image detail.

For a real short, preserve the source and compare the same timestamp in the reference player and any extracted still. If you see a sideways frame instead, [check rotation separately](video-rotation-metadata-vs-visible-orientation.md). A display ratio alone doesn't establish cropping or a social player's safe area.

[TubeText Video Breakdown AI](https://apify.com/tubetext/video-breakdown-ai) documents hook, shot and on-screen product analysis for supported public links. If layout matters, check the displayed frame before relying on a breakdown. This local fixture did not test a platform transcoder, the Actor, or any user media.

Sources: [FFmpeg FAQ on aspect ratios](https://www.ffmpeg.org/faq.html), [FFmpeg scaling and aspect-ratio filters](https://ffmpeg.org/ffmpeg-filters.html).
