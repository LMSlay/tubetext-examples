# An HLS subtitle track has only one line: is it a forced track?

A forced track may be intentionally sparse. It can contain only essential text, for example the translation of a short line spoken in another language. If you need a complete transcript, check the track's role before treating missing lines as an extraction failure.

## Same language, different tracks

These are two illustrative declarations from an HLS multivariant playlist, not runnable URLs:

```m3u8
#EXT-X-MEDIA:TYPE=SUBTITLES,GROUP-ID="subs",NAME="English (forced)",LANGUAGE="en",DEFAULT=NO,AUTOSELECT=YES,FORCED=YES,URI="en-forced.m3u8"
#EXT-X-MEDIA:TYPE=SUBTITLES,GROUP-ID="subs",NAME="English",LANGUAGE="en",DEFAULT=NO,AUTOSELECT=YES,FORCED=NO,URI="en-full.m3u8"
```

Both tracks say English; the role is the difference. [RFC 8216 §4.3.4.1](https://www.rfc-editor.org/rfc/rfc8216#section-4.3.4.1) defines `FORCED` separately from `DEFAULT` and `AUTOSELECT`. Check the `SUBTITLES` group associated with the video rendition, then inspect its track declarations and actual cues. Don't select the first English track by filename or menu label alone. For HLS authored to [Apple's requirements](https://developer.apple.com/streaming/hls-authoring-specification-for-apple-devices.html#subtitles), the regular subtitles in a language must include both its regular and forced text when both tracks exist.

**Fictional playback check:** At 00:08 an English speaker says “Take the stairs,” and at 00:36 a Spanish reply is translated as “I already checked.” The forced English track may contain only the 00:36 line; the regular English track should include both in this example. If the regular track already contains the translated line, don't append the forced track and count that line twice. Verify that the regular track covers the same cut. Accessibility captions are another requirement: a speech transcript may omit non-speech cues or speaker information.

If the complete authorized file already exists, keep it. [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/input-schema) offers timed text output for supported audio, not HLS packaging, track selection or accessibility certification. If a chosen track has the right words but the wrong timing, [verify its HLS timestamp map](hls-webvtt-timestamp-map.md). No stream or Actor was run for this static example.
