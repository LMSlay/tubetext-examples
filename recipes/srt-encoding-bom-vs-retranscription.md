# Fix a subtitle encoding problem without retranscribing the audio

If an existing SRT imports with broken Polish accents or fails on its first cue, first check how the editor decoded the file. Fixing text bytes should not move a single cue.

The [Unicode BOM FAQ](https://www.unicode.org/faq/utf_bom.html) lists common encoding signatures. For an SRT you own or are authorized to edit, preserve the original. Use a BOM-aware decoder when a UTF-16 BOM is present. When a legacy file has no reliable encoding signature, ask the exporter which encoding was used; Windows-1250 is a candidate for older Central European files, not a safe default. Reject decoding errors and inspect known words rather than silently inserting replacement characters. Successful decoding alone cannot prove a guessed legacy encoding is right.

## Fictional fixture

```text
1
00:00:02,000 --> 00:00:04,000
Zażółć gęślą jaźń.
```

With the declared input encodings, UTF-16LE with BOM and Windows-1250 copies of this fixture normalize to the same UTF-8 text. Save a **new** file in the encoding your editor expects; plain UTF-8 is a useful first target for editors that ask for UTF-8. Compare cue count, exact start/end timestamps and the accented text before importing. If the source itself already contains replacement characters, transcode from the untouched original; re-encoding damaged text won't recover lost characters.

[CapCut's import guide](https://www.capcut.com/help/how-to-import-subtitles) explains where subtitle-file import is available. If captions are genuinely missing rather than misdecoded, [TubeText YouTube Transcript](https://apify.com/tubetext/youtube-transcript-fast/input-schema) documents an optional SRT output for supported videos. The sample was checked offline as text only; no editor import, new transcription or Actor run was performed.
