# WebVTT cues are correct in the file but shifted in HLS playback

If a subtitle cue matches the source video in a plain player but appears at the wrong time in an HLS rendition, check the stream's timestamp map before changing the transcript.

In HLS, `X-TIMESTAMP-MAP` ties one time on the WebVTT cue clock to one time on the MPEG presentation clock. It can be in the WebVTT segment's header or in the initialization resource referenced by its subtitle playlist. Apple's HLS authoring requirements call for a timestamp map with text WebVTT subtitles.

## An illustrative two-second cue

```vtt
WEBVTT
X-TIMESTAMP-MAP=LOCAL:00:00:05.000,MPEGTS:1800000

00:00:07.000 --> 00:00:09.000
The train is arriving.
```

The map anchors local **5 s** to MPEG **20 s** (1,800,000 ticks at 90,000/s). The cue starts two seconds after the anchor, so it is due at MPEG **22 s**, ending at **24 s**. Those are presentation-clock times, not necessarily the times displayed in the player. If the stream's presentation origin is MPEG **20 s**, the cue starts at **00:02** on that player timeline.

## What to check before another export

1. Confirm the subtitle playlist and segment actually selected in playback. Compare the cue text and times with the plain source WebVTT.
2. In the affected segment, read both anchor values and compare the result with the audio/video presentation timestamps in the same rendition interval. An offset that appears only near a discontinuity needs that interval checked separately; long streams can also wrap their MPEG timestamp counter.
3. Verify an early cue and one after the affected boundary. Fix the packaging map only if it is wrong. Do not apply an additional fixed offset to the existing source cues merely because the stream uses a different clock.

[TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) can provide timed text for supported authorized media, not HLS packaging or playback verification. This is a fictional calculation, not a live HLS or Actor test.

Sources: [RFC 8216 §3.5](https://www.rfc-editor.org/rfc/rfc8216#section-3.5) · [Apple HLS authoring specification](https://developer.apple.com/streaming/hls-authoring-specification-for-apple-devices.html).
