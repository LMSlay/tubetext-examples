# Why a short WAV can fail a voice upload that accepts a longer FLAC

If a voice-note intake has both a byte cap and a playback cap, keep the checks and error messages separate. The example below uses an **illustrative** maximum of 2,000,000 file bytes and 30 seconds. Those are not TubeText limits. If your service says “2 MB,” check whether it counts decimal MB or binary MiB, file bytes or the whole HTTP request.

## Three real local measurements from generated audio

| File | Measure with ffprobe | Bytes | Result under the example caps |
| --- | ---: | ---: | --- |
| Uncompressed mono WAV | 29.000 s | 2,557,878 | Too many bytes; duration passes |
| Same 29 s tone as FLAC | 29.000 s | 355,972 | Both pass |
| A 31 s tone as FLAC | 31.000 s | 379,951 | Too long; bytes pass |

To inspect a file you control:

```sh
ffprobe -v error -select_streams a:0 \
  -show_entries stream=codec_name,codec_type:format=duration,size \
  -of json voice-note.flac
```

The [ffprobe manual](https://ffmpeg.org/ffprobe.html) documents stream selection, entries and JSON output. The container duration is useful for these simple audio files. For a video or multi-track file, define whether the limit is for the selected audio track or the whole file, and measure accordingly. No audio stream or unreadable/unknown duration is not a pass. A successful probe is not proof every frame decodes.

1. Enforce the real cap on incoming bytes, even if declared length looks fine. Inspect actual decodable audio and duration before a paid job. Label each failure so the person knows whether to re-export smaller or shorten the clip.
2. Only offer re-encoding if the receiving service accepts that codec. FLAC does not promise a fixed compression ratio, and changing format does not shorten audio. Probe the exact new file again.
3. Keep private voice notes on the authorized storage and processing path. Do not make them public just to give a processor a URL. For an already authorized, supported direct media link, the [TubeText Podcast & Video Transcript Actor](https://apify.com/tubetext/any-video-podcast-transcript) documents transcript, timestamps and optional SRT exports. This guide's file gates are separate from the Actor. Check [current pricing](https://apify.com/tubetext/any-video-podcast-transcript/pricing) before running.

The local test used generated sine tones only. No files were uploaded and no speech model or Actor was run.
