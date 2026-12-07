# Check the raw PCM sample rate before retiming a transcript

If a raw-audio handoff makes an interview sound twice as long and an octave lower, check how the original bytes were decoded. A bare PCM stream doesn't carry a WAV header specifying sample rate, sample format, or channels. Interpreting 16,000 samples per second as 8,000 stretches the timeline; correctly resampling to 8,000 does not.

## Verify the recording format first

Ask the recording or export step for its original rate, sample format, and channel count. The commands below assume **signed 16-bit little-endian, one channel, 16 kHz**. They aren't valid defaults for arbitrary PCM. If your file is already a valid WAV, read its header normally instead of forcing it through a raw PCM demuxer.

```sh
# Recover the intended timing, without resampling.
ffmpeg -f s16le -ar 16000 -ac 1 -i original.pcm decoded.wav

# Decode at the source rate first, then resample to 8 kHz if needed.
ffmpeg -f s16le -ar 16000 -ac 1 -i original.pcm -af aresample=8000 downsampled.wav
```

FFmpeg documents [raw PCM formats](https://ffmpeg.org/ffmpeg-formats.html#Raw-PCM-muxers) and [input and output rates for its resampler](https://ffmpeg.org/ffmpeg-resampler.html). Check the actual output duration and verify a recognizable spoken phrase near the start and end of an authorized recording. If other edits also changed the timeline, a global timestamp multiplier may still be wrong.

## Measured local control

A two-second synthetic 400 Hz tone was written as mono 16 kHz raw PCM. These sample counts and durations were read from the decoded WAV files; frequency was estimated from upward zero crossings.

| Interpretation | Output rate | Samples | Duration | Approximate tone |
| --- | ---: | ---: | ---: | ---: |
| Correct raw input | 16,000 Hz | 32,000 | 2 s | 400 Hz |
| Wrong raw input rate | 8,000 Hz | 32,000 | 4 s | 200 Hz |
| Correct input, then resample | 8,000 Hz | 16,000 | 2 s | 400 Hz |

This control is about the audio clock, not speech-recognition accuracy. [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/input-schema) accepts direct audio URLs. Confirm the intended audio and duration before using a corrected, authorized audio file; this example does not claim support for bare PCM inputs. No Actor, third-party media, or recognition service was used.
