# Find HLS in-stream captions when no subtitle file is listed

A public video plays with closed captions, but its HLS playlist has no caption-file URL. Check how the captions are carried before treating them as missing or retranscribing the audio.

## Check the selected video variant

1. In the multivariant playlist, find the `EXT-X-STREAM-INF` entry for the video variant you are checking.
2. If it references a `SUBTITLES` group, find the matching `EXT-X-MEDIA` entry with `TYPE=SUBTITLES`. Its `URI` points to a separate media playlist.
3. If it references a `CLOSED-CAPTIONS` group, find its `TYPE=CLOSED-CAPTIONS` entry. The `INSTREAM-ID` identifies a caption channel or service that the video segments carry. There is no `URI` on this kind of entry.

These fictional entries describe two different delivery methods:

```m3u8
#EXT-X-MEDIA:TYPE=SUBTITLES,GROUP-ID="subs",NAME="Spanish",LANGUAGE="es",URI="es/subtitles.m3u8"
#EXT-X-MEDIA:TYPE=CLOSED-CAPTIONS,GROUP-ID="cc",NAME="English CC",LANGUAGE="en",INSTREAM-ID="CC1"
```

## Verify before exporting

Use a player or extractor that supports the caption channel or service you identified. Check a spoken sentence near the beginning and another later in the video. A manifest entry tells you where to look, but not whether particular segments contain usable captions. If your exporter checks only separate subtitle files, report **in-stream captions not checked** instead of **no captions**.

This is a static playlist example, not a live extraction run. See [RFC 8216, alternative renditions](https://www.rfc-editor.org/rfc/rfc8216.html#section-4.3.4.1).
