# Verify subtitle bytes before charset detection

A subtitle download can succeed while silently damaging the text. When an SRT or ASS file has no declared character set, decoding it as UTF-8 in a generic downloader and then saving it again can destroy characters before the player detects the encoding.

1. Build two approved fixtures with the same short cues and punctuation: one known UTF-8, and one known Windows-1252 with an accented word and curly quotes. Keep the originals and a byte checksum for each. Include responses with and without an explicit valid charset so that header handling and fallback detection are tested separately.
2. Compare the bytes at the downloader-to-player handoff against the saved originals. For a path that delegates decoding to the player, pass the complete original subtitle bytes unchanged. For a path that intentionally decodes before rendering, verify the selected encoding and compare the resulting text; never pass damaged replacement characters downstream as a successful decode.
3. Test a response above the size cap and an interrupted response separately. Reject an incomplete track rather than appending a warning marker inside the subtitle payload. Keep the previously approved asset intact.
4. In the delivery player, inspect known cue text and timings with automatic subtitle synchronization off, then exercise any separate synchronization path in its own test. Check that glyphs and punctuation are correct and that round-tripping the file did not move the cues. A successful fetch or track label alone doesn't prove that.

[NuvioMobileDV #6](https://github.com/Darkaxt/NuvioMobileDV/issues/6) documents this risk in a static audit of SRT/ASS handling. This is a standalone checklist, not an on-device result or a claim that a released player contains the proposed fix.

*TubeText*
