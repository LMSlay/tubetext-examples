# Verify transcript coverage when word alignment fails

A nonempty SRT or VTT can still omit part of the speech. Compare it with the original transcript for the same audio revision and language, particularly around segments that failed word alignment. [WhisperX #1490](https://github.com/m-bain/whisperX/issues/1490) and [its proposed fix](https://github.com/m-bain/whisperX/pull/1516) describe an exporter dropping a segment that still had text and valid segment timing. Check the behavior of your own exporter and version; don't assume a universal failure or fix.

## Verify coverage, not file size

1. Keep the original transcript and timed export separately. Record the media version, language and relevant source ranges. Compare against segment IDs and one or more local phrase/time anchors where possible. If the export doesn't carry segment IDs, use an explicit mapping or review the corresponding audio. Cue count alone is not coverage: one segment can split across cues, and repeated words can mask missing speech.
2. Give each expected segment a result: **covered**, **segment timing only**, **untimed text**, or **needs review**. Track missing and duplicate mappings explicitly.
3. Spot-check an early segment, a late segment, and the region where alignment failed. If anything looks absent, compare against the original speech before declaring silence or completeness.

| Evidence available | Safe handoff |
|---|---|
| Text and reliable aligned words | Keep validated cue timing. Use word highlights only for genuinely aligned words. |
| Text and reliable original segment bounds, but no word timing | After listening and verifying the bounds, preserve the approved phrase using the segment interval. Label the timing granularity in the QA log. |
| Text with missing, reversed or unverified bounds | Retain the text in a separate untimed review list. Don't invent timestamps or borrow the nearest cue's times. |
| Words but no independently supported speaker label | Leave speaker unknown; a nearby speaker turn is not proof of attribution. |

## Fictional missing segment

The source transcript has “The total was £13.60” from 00:02:14.200 to 00:02:16.100, but the exported cues skip that interval. If listening confirms the phrase and interval, add a **segment-timed** cue in a copy; don't assign a separate timestamp to each word or guess who spoke. If the interval is uncertain, keep the words in the untimed review list. Recheck the surrounding cues and preserve the original export.

[WhisperX's limitations](https://github.com/m-bain/whisperX#limitations) note that some terms may not align. This checklist also works when auditing authorized transcript outputs such as [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/api), when the relevant source timing is actually available. It does not claim native WhisperX integration or a particular timing granularity. The example is fictional; no audio was sent or live transcription run.
