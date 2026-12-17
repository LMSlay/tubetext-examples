# Check that template-backed captions survive subtitle export

An editor may display a caption whose text is stored through a template rather than directly on the timeline. A successful export can still omit that caption. Before retranscribing, compare the timeline's expected text and timing with each deliverable you actually ship.

## Two-caption control

Make an authorized copy of a small project. Use one plain text caption and one caption backed by a template, with distinct test strings:

| Caption kind | Text | Timeline time |
| --- | --- | --- |
| Plain | BLUE WINDOW | 00:02.000–00:04.000 |
| Template-backed | GREEN ROOF | 00:07.000–00:09.000 |

Make sure both are captions intended for the export, not a decorative title or sticker intentionally excluded by the format. Preserve the reviewed project and the exporter version, selected tracks/range, and the expected text and times before export.

## Check source, export and playback

1. **Inventory the source.** Open the intended timeline revision and verify both captions are inside the delivery range. Record the actual text the template resolves to, not its template name or placeholder.
2. **Read each output separately.** Inspect the parsed cues in each required SRT, VTT or ASS file. Match the unique test strings and times against the inventory; two exported cues don't pass if both are duplicates of the plain caption. Apply each format's time precision and intentional line breaks. Styling can differ while text and timing are intact; a missing marker is a coverage failure.
3. **Verify actual delivery.** Play the packaged video and captions in the recipient's player and check both intervals. Test the subtitle track separately from any visible burn-in. A burned-in GREEN ROOF proves that pixels survived, not that the selectable captions include the template row.
4. **Keep a plain-caption control.** In a disposable copy, replace only the template-backed test caption with equivalent ordinary text at the original time. If that exports while the template version does not, record the exporter/version and coverage difference. A plain-text fallback is appropriate only if it preserves required content and styled deliverables are not required. Recheck the replacement end to end.

Don't pay to regenerate text you can already recover from the reviewed project or a verified prior export. TubeText can provide source transcripts for supported inputs; this example does not imply that it reads CapCut project templates, exports ASS, or fixes another editor's exporter.

[capcut-cli #208](https://github.com/renezander030/capcut-cli/issues/208) reports this omission in CLI fixtures for SRT, VTT and ASS. It was open when checked. The issue did not verify desktop or full-render behavior, and the example here is a static checklist, not a reproduction.
