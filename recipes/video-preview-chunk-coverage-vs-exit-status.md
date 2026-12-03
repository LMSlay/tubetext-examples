# Check video preview coverage even when FFmpeg exits successfully

A thumbnail or preview job can finish successfully and produce a playable file that covers only part of the source. Check what the job was asked to cover before handing its output to an editor or using it to validate a video analysis.

## Reproducible four-second example

Run on synthetic local media only. This intentionally creates a one-second preview. It demonstrates the difference between a successful command and an output that spans an entire source; it does not reproduce a codec failure.

```sh
ffmpeg -v error -f lavfi -i color=c=navy:s=96x64:r=5:d=4 \
  -c:v mpeg4 source.mp4
ffmpeg -v error -i source.mp4 -t 1 -c:v mpeg4 preview.mp4

for f in source.mp4 preview.mp4; do
  printf '%s ' "$f"
  ffprobe -v error -select_streams v:0 -count_frames \
    -show_entries stream=duration,nb_read_frames -of csv=p=0 "$f"
done
```

With FFmpeg 7.1.5, both commands succeeded. The probe reported 4.000000 seconds and 20 frames for the source, and 1.000000 seconds and 5 frames for the preview. That is fine for a one-second preview, but insufficient for a whole-video preview.

For a sparse seek-thumbnail job, compare the **requested and delivered timestamp sets** instead of expecting to decode every frame. Check for duplicated or missing timestamps, the final requested window, and the exact source version. [FFprobe documents that interval seeking is approximate](https://www.ffmpeg.org/ffprobe.html); verify actual timestamps rather than using the requested seek position as evidence. With variable frame rate, don't infer coverage from frame count alone.

For [TubeText Video Breakdown AI](https://apify.com/tubetext/video-breakdown-ai), keep the same boundary: inspect the timecoded evidence against the exact authorized video and the moments your brief needs. A shot list is not a media-integrity check. Only the synthetic local FFmpeg example was run; no Actor, customer file or external video was used.
