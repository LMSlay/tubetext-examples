# Shift narration captions onto the finished video's clock

A caption time from a standalone narration stem is relative to that file. If you lay the stem over a finished edit after an intro, the subtitle player still measures time from the start of the **video**. Merely delaying the audio in the mix won't change a separate SRT or WebVTT file.

## Check one anchor in each clock

1. Pick the first recognizable sentence in the narration stem. Suppose the words start at `00:00:00.650` and end at `00:00:01.450`.
2. If the unchanged stem begins at `00:00:02.400` in the edit, the cue belongs at `00:00:03.050` through `00:00:03.850` in the final video. Shift both cue boundaries; don't change their difference.
3. Play the delivered mix and verify a second sentence near the end. If both cues differ by the same amount, an offset may be enough. If a cut, inserted pause, or speed change occurred between the anchors, remap the affected portions or align against the final export. Don't apply a single offset blindly.

If you generated captions from the **final mix** and that mix shares the video clock, don't add the placement offset again. Conversely, removing silence from a temporary audio export before transcribing can change the clock you need to map back.

## A minimal check with FFmpeg

To check how an audio-delay filter behaves on a test stem:

```bash
ffmpeg -i narration.wav -af 'adelay=2400:all=1' delayed.wav
```

This delays all channels in the audio by 2,400 milliseconds. The [FFmpeg filter implementation](https://github.com/FFmpeg/FFmpeg/blob/master/libavfilter/af_adelay.c) fills the delay with silence. A one-second, 48 kHz synthetic tone verified the result: 115,200 initial silent samples, followed by the tone, for 3.4 seconds total. That test checks audio placement only. It doesn't test a transcription service or edit any subtitle file.

For another check after the clocks match, see [whether a rendered line fits inside its scene](srt-cue-end-vs-voiceover-duration.md). For videos being handed off for review, compare caption cues with the exact delivered cut, not with timestamps from an earlier render.
