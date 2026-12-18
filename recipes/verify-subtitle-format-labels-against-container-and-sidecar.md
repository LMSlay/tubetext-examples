# Verify embedded and external subtitle format labels

A subtitle menu can correctly say a track is **embedded** without telling you what format it uses. A name such as “English TXT” may be a user-entered title, not a codec. Keep **origin**, **format**, and **language** separate when labeling the export.

## Inspect what the recipient actually received

For an authorized local video, use [ffprobe](https://ffmpeg.org/ffprobe.html) to inventory its embedded subtitle streams:

```sh
ffprobe -v error -select_streams s \
  -show_entries 'stream=index,codec_name:stream_tags=language,title' \
  -of json video.mkv
```

- For each embedded stream, record the stream index in this specific file, reported codec, and language/title if present. Matroska's [subtitle mappings](https://www.matroska.org/technical/subtitles.html) distinguish embedded SubRip-derived text from styled formats such as ASS. Use the reported format when known, and “Embedded subtitle · format unknown” when it isn't. Don't use a title, language tag, or the word “text” to infer WebVTT.
- For a sidecar, validate the actual file before using the suffix as a badge. A `.vtt` filename alone is not evidence; check the [WebVTT signature and cues](https://www.w3.org/TR/webvtt/#file-structure). A readable TXT file without time cues is a transcript, not a timed subtitle. Depending on the player, a matching sidecar may be loaded even though the video has embedded subtitles.
- Separately check the selected track renders a known cue in the destination player. A correct badge and detected codec don't prove that the player supports the stream.

| Fictional input | Evidence | Label decision |
| --- | --- | --- |
| MKV embedded stream titled “English TXT” | Probe reports `ass` and `eng` | Embedded ASS · English |
| MKV embedded stream, title contains “VTT” | Codec unidentified | Embedded subtitle · format unknown |
| `episode.vtt` sidecar | Valid WebVTT header and known timed cue | External WebVTT |
| `episode.vtt` sidecar | Ordinary text without WebVTT structure | Invalid for this WebVTT label; check source |

[Just Player Pro #36](https://github.com/Zain-Imam/just-player-pro/issues/36) asks for a clearer format indicator. This is a check for someone delivering or reviewing subtitle tracks, not a patch to that player's UI. For supported authorized sources, [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) documents external SRT output; that doesn't add an embedded stream or correct the destination player's labels. No player, probe, or Actor was run for the fictional cases.
