# Check whether two video ads differ only in the opening

A first-shot swap is useful to test as an opening change. Before labeling two exports as “same body,” verify the delivered files. A new intro can shift the captions, change the spoken line, or replace more of the ad than the edit notes suggest.

1. Record the boundary where the common body is meant to start. Compare the opening separately: first shot, on-screen line and first spoken line.
2. Compare the rest of each file at the same playback positions. Check the picture, audio, captions, offer, end card and CTA independently. Note whether music or CTA timing changed even if the pictures agree.
3. Keep two labels in your evidence: **what changed in the export** and **what happened in delivery**. A visual match doesn't establish how an ad platform groups, allocates or ranks creatives. Use campaign data for that question.

## A small test you can reproduce offline

In a synthetic 7-second pair recorded at one frame per second, one version has three red frames and the other three blue frames. Both end in four green frames. Compare decoded video frames:

```sh
ffmpeg -v error -i variant-a.mkv -map 0:v:0 -an -f framemd5 -
ffmpeg -v error -i variant-b.mkv -map 0:v:0 -an -f framemd5 -
```

The synthetic files matched at seconds 3–6 and differed at seconds 0–2. Read the time base and timestamps in each report; do not compare by row number if the clocks or frame rates differ. Exact hashes are useful for this lossless example. Real encoders may produce different decoded pixels from the same source edit, so treat a mismatch as a prompt to review the frame, not as proof of a narrative change. These commands compare picture only.

Sources: [FFmpeg frame checksum format](https://ffmpeg.org/ffmpeg-formats.html#framemd5). To structure a review of an authorized public video, see the [Video Ad Analyzer example output](https://apify.com/tubetext/video-ad-analyzer). No ad, platform delivery test or Actor was run for this example.
