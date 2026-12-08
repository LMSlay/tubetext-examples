# Map timestamps from an extracted WAV back to the original video

A video can start before its audio track. If you extract that track to WAV and transcribe the WAV, zero in the transcript is the beginning of the audio file. In the original video, the same audio may start later. Confirm both time origins before importing captions.

## Reproduce it on a three-second clip

The audio below is a synthetic tone, not speech. No transcription service is needed.

```sh
ffmpeg -f lavfi -i 'color=c=black:s=160x90:r=10:d=3' \
  -itsoffset 1.2 -f lavfi -i 'sine=frequency=440:sample_rate=48000:duration=1' \
  -map 0:v:0 -map 1:a:0 -c:v ffv1 -c:a pcm_s16le delayed.mkv

ffprobe -v error -show_entries stream=index,codec_type,start_time \
  -of json delayed.mkv
ffmpeg -i delayed.mkv -map 0:a:0 -c:a pcm_s16le extracted.wav
```

In FFmpeg 7.1.5, the video stream starts at 0.000 s and audio at 1.200 s. The extracted WAV has 48,000 samples at 48 kHz, one second total, without 1.2 seconds of preceding silence. A hypothetical WAV cue from 0.200 to 0.700 s maps to 1.400 to 1.900 s on this video's timeline.

## Check your source before applying a shift

Use matching sync points at the beginning and end. If you have one continuous take, both offsets agree and the extract begins at the source audio's first sample, apply the verified shift to both ends of each cue. Leave the sample timestamps unchanged if your pipeline already padded the audio or rebased to the video clock. If offsets differ, inspect trims, dropped segments, playback speed and encoder delay rather than shifting the entire file. For a nonzero video origin, use the offset relative to the timeline you're importing into, not the audio's absolute start by itself.

See [FFmpeg input offsets](https://ffmpeg.org/ffmpeg.html) and [ffprobe stream fields](https://ffmpeg.org/ffprobe.html). [TubeText Podcast & Video Transcript](https://apify.com/tubetext/any-video-podcast-transcript) documents direct audio URLs; if you supply an audio-only derivative, keep the mapping to your master separately. This fixture establishes local extraction behavior only, not how the Actor handles embedded audio or rebases timestamps. No Actor or live media was run.
