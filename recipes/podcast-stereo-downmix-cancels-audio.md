# Check whether stereo audio disappears when exported to mono

If an authorized stereo recording is audible in one channel but the mono copy seems silent, check the conversion before rerunning transcription. Equal and opposite waveforms cancel when averaged. A silent mono derivative doesn't establish that the original has no speech.

Use FFmpeg's [explicit channel mixer](https://ffmpeg.org/ffmpeg-filters.html#pan) to compare the channels and the average. These commands assume one stereo audio stream. Work on copies and, if the file has multiple audio streams, identify the intended one first.

```sh
ffmpeg -i original.wav -af 'pan=mono|c0=c0' left.wav
ffmpeg -i original.wav -af 'pan=mono|c0=c1' right.wav
ffmpeg -i original.wav -af 'pan=mono|c0=0.5*c0+0.5*c1' average.wav
```

Listen to the same interval in all three outputs. If the words are clear separately and vanish only in the average, check the recording or export routing. If each channel contains a different speaker, keeping only one drops the other speaker; keep the tracks or get a corrected mix instead. Don't boost a fully canceled average: amplification can't restore a signal that has already canceled. Near-silence may have other causes, including a muted source, the wrong track, or quieter speech; don't infer polarity from the mono file alone.

## Local synthetic control

A one-second stereo PCM file contained a 440 Hz tone on the left and its exact negative on the right. Read back at 16,000 samples/channel:

| Derived audio | Peak absolute signed 16-bit sample | Nonzero samples |
| --- | ---: | ---: |
| Left | 8,192 | 15,920 |
| Right | 8,192 | 15,920 |
| Equal average | 0 | 0 |

This run tested explicit averaging of a tone, not speech or the default mix behavior of every app or codec.

[TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/input-schema) accepts authorized direct audio URLs in addition to podcast links. If an already approved working copy is needed, preserve the original and verify that the derivative retains the dialogue and timing before submitting it. No Actor was run and this sample does not establish the Actor's internal mixing behavior.
