# A valid UTF-8 subtitle can still contain corrupted text

Before paying to transcribe a recording again, distinguish wrong speech recognition from a damaged text export.

A [December 22, 2026 NuvioTV pull request](https://github.com/NuvioMedia/NuvioTV/pull/5420) describes an Arabic subtitle that had been decoded with the wrong character encoding and then saved as UTF-8. The proposed fix remains open. The report does not establish that every Arabic display problem has this cause or that TubeText exports have the same defect.

The [WHATWG Encoding Standard](https://encoding.spec.whatwg.org/) documents browser decoding behavior. The [WebVTT candidate recommendation draft](https://www.w3.org/TR/webvtt1/#webvtt-file-structure) specifies UTF-8 for VTT files. Valid UTF-8 specifies how the bytes are represented, not whether the contained characters are the intended text.

## Preserve three different artifacts

1. Original downloaded/exported bytes, file format and declared encoding; keep the source immutable.
2. The authoritative transcript text and timestamps from the same recording/version, if available.
3. The imported or rendered subtitle result. Note the exact application/version and any intervening save or conversion.

If source text is correct but its displayed form is wrong, review decoding, markup, font support and bidirectional rendering separately. If the source text itself is already garbled, reopening with UTF-8 alone may not help.

## Static example: two valid but different UTF-8 files

Use the invented Arabic greeting `سلام` (hello/peace).

| Stage | Visible text or bytes |
|---|---|
| Intended Unicode text | سلام |
| Original UTF-8 bytes (hex) | d8 b3 d9 84 d8 a7 d9 85 |
| Wrong Windows-1252 interpretation of those bytes | Ø³Ù„Ø§Ù… |
| Wrong characters saved as UTF-8 (hex) | c3 98 c2 b3 c3 99 e2 80 9e c3 98 c2 a7 c3 99 e2 80 a6 |

Both byte sequences decode strictly as UTF-8, but they return different text. In this known synthetic conversion chain, the bad characters can be encoded back to their original Windows-1252 bytes, then decoded as UTF-8. That recovers the intended greeting. This example uses only bytes that round-trip in Python's Windows-1252 codec; browser-specific undefined/control-byte behavior may differ and requires a separately verified mapping.

Do not run an inverse conversion across an entire subtitle file just because some characters look unusual. In real files the encoding history may be unknown, mixed or lossy. If a conversion introduced the replacement character `�`, the original byte sequence may no longer be recoverable. Preserve the original and verify a proposed recovery against a known correct source or a speaker/editor who understands the language.

## Acceptance checklist

- A correct source-text control, for example ordinary French accented text, remains unchanged.
- The known corrupted synthetic fixture recovers exactly, not merely into more plausible-looking text.
- The original and proposed file have the same cue timing and intended clip version.
- A missing source, undecodable byte or lossy conversion stays marked unresolved rather than guessed.
- Correct character recovery and correct right-to-left layout are independently checked in the intended player.

## Where TubeText fits

[TubeText Podcast & Video Transcript](https://apify.com/tubetext/any-video-podcast-transcript) documents plain transcript, timestamped text, SRT, optional WebVTT and segments for supported authorized media. Compare the preserved source transcript with the subtitle export before deciding to retranscribe. The Actor is not a subtitle-encoding repair tool or a player renderer; documented outputs do not prove the exact behavior in a third-party editor. Consult the [input](https://apify.com/tubetext/any-video-podcast-transcript/input-schema) and [pricing](https://apify.com/tubetext/any-video-podcast-transcript/pricing) before making a new run.

This example was checked using synthetic byte conversions only. No third-party subtitle download, NuvioTV reproduction, Actor execution or live player verification was performed.
