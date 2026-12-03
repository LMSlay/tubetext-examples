# Check a video cut against frame timestamps, not frame count divided by FPS

A shot list copied into an editor can land on the wrong frame when the source uses variable frame timing. A single FPS value doesn't tell you when each frame appeared. Check the final exported file, not the recording or project version you started with.

For a local video you have permission to analyze, [ffprobe](https://ffmpeg.org/ffprobe.html) can inspect individual frames:

```sh
ffprobe -v error -select_streams v:0 -show_frames \
  -show_entries frame=pts_time,best_effort_timestamp_time \
  -of json final.mp4
```

`pts_time` is the presentation timestamp expressed in seconds. If unavailable, FFmpeg exposes a best-effort timestamp when it can estimate one; record that you used the estimate. Don't substitute the decode timestamp or calculate a missing value from nominal FPS. [FFmpeg's frame output](https://ffmpeg.org/doxygen/trunk/ffprobe_8c_source.html) shows how the timestamp fields are written.

A generated clip started from a 25-FPS test pattern and dropped source frame 2 without retiming. Its first four output frames had these times:

| Zero-based output frame | Frame time from ffprobe |
| ---: | ---: |
| 0 | 0.000 s |
| 1 | 0.040 s |
| 2 | 0.120 s |
| 3 | 0.160 s |

Frame 2 is at 0.120 s, not 2/25 = 0.080 s. For real footage, confirm which video stream is the intended one and check that the editor and probe refer to the same timeline origin. A frame timestamp helps place the cut; it does not tell you where a spoken word ends. If the cut needs both a precise frame and a clean word boundary, verify the audio separately against the same export.

Only the synthetic fixture was checked locally; no customer media or Actor run.