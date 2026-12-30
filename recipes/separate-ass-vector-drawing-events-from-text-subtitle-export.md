# Separate ASS drawing events from a plain text subtitle export

Converting an Advanced SubStation Alpha (ASS) track to SRT or a transcript is not always a styling-only change. Some events consist of vector shapes rather than text; some combine graphics with text. Stripping every override block with a regular expression can leave drawing coordinates in the exported subtitle or delete text that follows a drawing.

## Inspect events and drawing state

The [libass file format guide](https://github.com/libass/libass/wiki/ASS-File-Format-Guide) describes the Events section: Dialogue events are intended for rendering; Comment events are editor metadata, not rendered. The final Text field can include commas. Use the format's field boundaries rather than splitting every comma.

The [Aegisub ASS override reference](https://aegisub.org/docs/latest/ass_tags/) explains that \p1 and other positive \p values switch the following content to drawing instructions, whereas \p0 returns to text mode. A vector \clip(...) or \iclip(...) tag defines a clipping shape; it is not the same thing as changing following text into drawing instructions. The vector scale affects rendering, not spoken words. Read the source in sequence with a compatible ASS parser, maintaining drawing state within each event.

## Six invented event records

The following is only an Events excerpt, with a hypothetical Default style. E1–E6 are source bookkeeping identifiers in the Name field; they are not automatically speaker labels. It is not a full playable file.

```ass
[Events]
Format: Layer, Start, End, Style, Name, MarginL, MarginR, MarginV, Effect, Text
Dialogue: 0,0:00:01.00,0:00:03.50,Default,E1,0,0,0,,Open the box, then scan it.
Dialogue: 0,0:00:02.00,0:00:04.00,Default,E2,0,0,0,,{\p1}m 0 0 l 24 0 12 18{\p0}
Dialogue: 0,0:00:04.00,0:00:06.00,Default,E3,0,0,0,,{\p2}m 0 0 l 48 0 24 36{\p0} Check the label.
Comment: 0,0:00:05.00,0:00:06.00,Default,E4,0,0,0,,Editor note: replace icon
Dialogue: 0,0:00:06.00,0:00:08.50,Default,E5,0,0,0,,{\clip(m 0 0 l 60 0 30 40)}Verify the code.
Dialogue: 0,0:00:08.50,0:00:10.00,Default,E6,0,0,0,,{\i1}Done.{\i0}
```

| Event | Time (seconds) | Text-only derivative | Source-event treatment |
|---|---:|---|---|
| E1 | 1–3.5 | Open the box, then scan it. | retain comma and timing |
| E2 | 2–4 | none | vector-only; preserve in original/mapping |
| E3 | 4–6 | Check the label. | retain text after drawing ends; graphic not carried over |
| E4 | 5–6 | none | editor comment; do not count as displayed text |
| E5 | 6–8.5 | Verify the code. | text associated with a clipping effect; not a drawing-mode transition |
| E6 | 8.5–10 | Done. | plain derivative omits italic styling |

Expected inventory: six source events, five Dialogue events, four text-bearing Dialogue events, one drawing-only Dialogue and one Comment. E3 is included in the four, not a fifth text event for its drawing. E2 overlaps E1: do not add E2's duration to dialogue coverage or overwrite E1. The four retained text intervals span 8.5 seconds in total. There is no evidence of speech in the excerpt; these are text-bearing events, not verified spoken dialogue. E5's clipping can hide some or all glyphs at playback; text extraction does not establish visibility.

An SRT derivative could retain the four time intervals and text values above, numbered 1–4 only as output sequence labels. Do not shift later text into the 3.5–4 second gap or create an SRT cue with vector coordinate tokens. Keep the original ASS and the mapping including the two omitted event IDs. If vector art carries meaningful information, review it visually or supply a reviewed description; a plain subtitle cannot recreate its shape, placement or clip. A separate editor/readability QA pass should confirm whether text is spoken, a sign, or another visible label.

## Check before using the derivative

- Keep an immutable ASS copy with original event order, styles, timestamps, and assets.
- Keep all source events in a manifest, including comment and graphics-only rows; record what each derivative lost.
- Use the parser's mode/state semantics rather than a universal whitespace or brace-stripper. Malformed tags, style resets, transforms and other advanced overrides need compatible reader/render checks; this fixture does not validate those cases.
- Check both the intended ASS rendering and the receiving SRT player at several positions; confirm meaningful graphics are preserved elsewhere. Do not claim rendered fidelity or speech coverage from text counts.

## Where TubeText fits

The [TubeText YouTube Transcript API schema](https://apify.com/tubetext/youtube-transcript-fast/api/openapi) documents timestamped text and optional SRT output for supported YouTube input. Those can help build a text reading or search derivative of authorized videos. It does not document arbitrary ASS input, vector drawing extraction, source-style reconstruction or a renderer. Convert an existing ASS track using a compatible subtitle tool instead of rerunning paid speech recognition merely because the vector-only rows have no text. If fresh recognition is needed for a supported and authorized video, review the [Actor pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing); charges can apply. This is an invented format audit, not a live transcription, real ASS rendering or converter certification.

Source documentation checked December 30, 2026.
