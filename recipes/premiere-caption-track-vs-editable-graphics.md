# Premiere: an SRT caption track is not an editable graphic

Before sending a transcript to an editor, agree on the output they actually need. An SRT carries text and timestamps for each cue; it doesn't carry editable title templates or measured timing for each word.

This is a static checklist with fictional timing. No Premiere import, Actor run or paid conversion was performed.

## Choose the deliverable

- **Caption track:** [Adobe's SRT import instructions](https://helpx.adobe.com/premiere/desktop/add-text-images/insert-captions/import-caption-file-from-third-party-service.html) import the file and create a caption track when you place it in the sequence. Send the actual SRT from the exact authorized export, not a plain text transcript renamed to `.srt`.
- **Editable transcript:** [Premiere Text-Based Editing](https://helpx.adobe.com/premiere/desktop/edit-projects/edit-video-using-text-based-editing/overview-of-text-based-editing.html) is a different workflow. A transcript with readable text is not proof a caption track was created, and an SRT import isn't proof that text-based editing is available for that source.
- **Editable graphics:** Test the intended Premiere version and template independently. Adobe documents **Upgrade Caption to Graphic** in its [known-issues notes](https://helpx.adobe.com/premiere/desktop/troubleshooting/limitations-and-known-issues/known-and-fixed-issues.html), but that command is not proof of an API import or a particular MOGRT exposing editable text. In a [reported editor test](https://github.com/media954/church-media-tools/issues/3), creating a caption track and editing a graphic were separate outcomes.

## Verify the cut and clock before importing

1. Match the media revision: source clip, trimmed cut and rendered deliverable can each have different timing. Record the returned subtitle language and keep an untouched copy of the SRT. If the export belongs to the wrong cut, do not force it onto the sequence with a blanket shift.
2. Note whether the cues are relative to the media start or already mapped to the target sequence. If the media is placed three seconds into a sequence and the source-relative first cue starts at 0.251 seconds, its intended position is 3.251 seconds from sequence start. Don't add the offset if the cues already include it. Check frame rate separately from timecode display.
3. Verify one early, one middle and one late cue against the actual dialogue. A uniform offset and a drift are different: don't overwrite the source SRT before you know which you have. Keep cues within the edited duration.
4. If the deliverable demands word-by-word highlights, ask for verified word timing. Interpolating from a cue is an estimate, not timing actually measured from the audio. Preserve multilingual characters and repeated speech.

Eleven offline checks covered cut, clock, duplicate offset, blank text, cue bounds, word-data distinction and a synthetic frame-position calculation. No platform-specific compatibility or template success is claimed.
