# Check the translated worksheet and empty cues before exporting subtitles

A multilingual review workbook can contain every source cue while the imported subtitle omits untranslated lines or opens the wrong worksheet. Check this before retranscribing, translating again, or delivering a new SRT.

## Start with a separate review copy

Keep the approved, authorized source SRT and its video-edit identifier unchanged. In the review workbook, keep an immutable cue key and integer millisecond boundaries alongside the source-language text, the translation, and review status. Use one target language per delivery copy. Sort or filter entire rows, never paste a translated column without checking its cue keys. Treat raw public text as untrusted data, not formulas.

[Subtitle Edit's spreadsheet import documentation](https://github.com/SubtitleEdit/subtitleedit/blob/main/docs/features/import-csv-xlsx.md) describes two paths: automatic opening of a spreadsheet with recognized headers, or **File → Import → CSV/XLSX/ODS with custom columns**. The documented automatic spreadsheet reader takes only the first worksheet. The custom mapping offers separate start, end and text roles, and excludes rows whose selected text cell is empty. Import replaces the editor's currently loaded subtitle; save a different copy first. Confirm these options in the actual installed version.

## A small preflight

Suppose the source workbook starts with an Instructions tab and contains a separate FR review tab:

| Cue ID | Start ms | End ms | Original | French review |
| --- | ---: | ---: | --- | --- |
| A | 1000 | 2200 | Open the lid. | Ouvrez le couvercle. |
| B | 2400 | 3500 | Wait. | *(empty)* |
| C | 4100 | 5700 | Now check the label. | Vérifiez l’étiquette. |

1. Do not import the instructions tab. Create a separate, single-worksheet delivery copy from the intended language tab. Preserve the full original review workbook.
2. Map the start and end fields explicitly; the documented millisecond headers include `startms` and `endms`. Select the French text as the text role, not the original. Keep the cue ID in the audit manifest even if the subtitle format does not preserve it.
3. Three source cues exist, but only two have French text. If the documented empty-cell behavior applies, the preview contains A and C, with a gap for B. Do not replace B with invented text or silently call this a complete translation. If the original text was selected by mistake, three cues could appear even though the language is wrong.
4. Compare the preview against the intended language and the saved cue manifest. Confirm each original interval, all expected identities and the exact approved text. Resolve B before delivery, unless an explicitly approved omission is recorded. Check the actual saved SRT after reopening it; the correct-looking spreadsheet or preview is not the deliverable.

For any authorized retiming or split/merge, keep a separate explicit mapping and approval; this one-to-one checklist does not apply blindly. Readability, script direction, sound cues and translation meaning also require review. [Subtitle Edit's empty-translation workflow](https://github.com/SubtitleEdit/subtitleedit/blob/main/docs/features/empty-translation.md) is another option if your version supports it; it keeps the source timing and gives you a separate target text to edit.

## Where TubeText fits

If a usable source caption file already exists, import that file rather than buy a new transcript. For authorized media without usable captions, [TubeText Podcast Transcript & Video to Text](https://apify.com/tubetext/any-video-podcast-transcript/input-schema) documents optional SRT and segments with timestamps in seconds. These may serve as a first-pass source, not an approved multilingual translation, synchronized reviewer workbook, or guarantee of complete subtitle delivery. Check the output, current pricing, rights and confidentiality terms before running any service.

This is a static workflow based on the linked documentation, with invented examples and an offline count/timestamp model. It has not been tested in Subtitle Edit, Excel, or against live Actor data.
