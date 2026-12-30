# IMSC image-profile captions: inventory image cues before a text-only export

A legacy caption file can have valid timed subtitle images with no ordinary paragraph text. A text extractor may return nothing even though the captions are visible in the original player. Do not interpret the absence of text nodes as proof that the subtitle track is empty.

[IMSC 1.2](https://www.w3.org/TR/ttml-imsc1.2/) defines separate text and image profiles. In the image profile, a timed image resource can represent the subtitle; the associated alternative-text metadata can assist indexing or authoring checks. It is not a guaranteed fallback rendering when the image is unavailable. The [IMSC Text Profile 1.3 Recommendation](https://www.w3.org/TR/ttml-imsc1.3/) no longer specifies the legacy image profile. Converting image-based material to a text-only document may require recognition and human verification, not a changed profile label.

## Example preflight ledger

The following is invented metadata for a single authorized legacy image-based track. Times are already resolved on the original media clock. There are no actual subtitle images or OCR results in this example.

| Image cue time | Referenced media resource | Text metadata | Review result |
|---|---|---|---|
| 01.000–03.000 | first image, present | "Doors open" | reviewer visually confirmed match |
| 03.000–06.000 | second image, present | absent | requires visual transcription |
| 06.000–08.000 | third image, missing | "Exit left" | unresolved; metadata alone not verified against image |

Three timed cues occupy seven seconds in total; only one, occupying two seconds, has verified text in this fixture. A draft reading-copy SRT could contain:

```srt
1
00:00:01,000 --> 00:00:03,000
Doors open
```

That is a **partial** export, not a delivered complete track. The second image may be transcribable and the third may require recovering the original source. Do not fill either from an unrelated audio transcription or silently drop its timing. Alternative text does not recreate the missing image or establish that its metadata matches what an audience saw.

## Review checklist

- Identify the declared profile and the actual content markup. Older image-profile identifiers remain relevant to legacy material. Inspect timed image references, including any permitted legacy image extensions; retain original bytes and source timing.
- Record every cue with resolved start and end, resource identity, resource availability, alternative-text presence and human verification status. Distinguish a missing image, a present image awaiting transcription, an intentionally blank display and verified visible text.
- When permitted, obtain the original caption assets or a reviewed text edition. If visual recognition is used, compare punctuation, names, non-speech cues, languages and line breaks with the images. Preserve scope and the uncertainty of each unresolved interval.
- Validate the resulting text file and playback against the authorized media and recipient's profile. A file that parses as SRT does not establish faithful appearance or complete coverage.

The [TubeText media and podcast transcript tool](https://apify.com/tubetext/any-video-podcast-transcript) [documents audio/video speech transcription with optional SRT](https://apify.com/tubetext/any-video-podcast-transcript/input-schema). It can supply a speech-text reference for authorized recordings, but an audio transcript cannot certify image-profile text, non-spoken title cards, subtitle translations, positioning or missing images. Do not claim it is an IMSC image decoder or OCR conversion tool.

This static exercise does not run recognition, a live Actor or a format validator. It demonstrates a coverage ledger and an incomplete reading-copy export.
