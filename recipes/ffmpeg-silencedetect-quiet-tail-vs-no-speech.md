# Check a quiet audio tail before calling it “no speech”

When a transcript ends early, check whether the source actually stops there. FFmpeg's `silencedetect` marks audio that stays below a level for a minimum duration. It does not recognize speech: a quiet voice can fall below the limit, while loud music can stay above it.

## Reproduce the difference in three seconds

The fixture has a tone around −20 dBFS peak from 0 to 1 s, digital silence from 1 to 2 s, and a quiet tone around −50 dBFS peak from 2 to 3 s. It uses tones so the signal is known, not as a stand-in for speech recognition quality.

```sh
ffmpeg -f lavfi \
  -i 'aevalsrc=if(lt(t\,1)\,0.1*sin(2*PI*440*t)\,if(lt(t\,2)\,0\,0.00316227766*sin(2*PI*440*t))):s=48000:d=3' \
  control.wav

ffmpeg -i control.wav -af 'silencedetect=noise=-40dB:d=0.5' -f null -
ffmpeg -i control.wav -af 'silencedetect=noise=-60dB:d=0.5' -f null -
```

| Threshold | Approximate interval reported silent by FFmpeg 7.1.5 |
| --- | --- |
| −40 dB | 1.000–3.000 s, including the quiet tail |
| −60 dB | 1.000–2.000 s, only the actual gap |

Both commands analyze the same WAV and preserve it. They report different boundaries without changing the source. Sample crossings can shift the displayed boundary slightly.

## Triage an early ending

1. Listen to the original tail on the audio track you meant to transcribe, and compare the last returned timestamp to the source clock.
2. Use the detector to identify a range to inspect, not as proof that words exist or that none were spoken. Check a second threshold and keep the original audio unchanged.
3. If speech is audible but missing from the output, save that interval and its start offset for a controlled comparison. If only music is audible, do not fill the gap with guessed text.

See [FFmpeg's filter reference](https://ffmpeg.org/ffmpeg-filters.html#silencedetect) and the [transcript coverage check](transcript-interior-coverage-gap.md). If auditing a [TubeText Podcast & Video Transcript](https://apify.com/tubetext/any-video-podcast-transcript) export, compare it with an authorized copy of the source. This experiment says nothing about the Actor's internal speech detection, thresholds or quality. No Actor, transcription service or live video was run.
