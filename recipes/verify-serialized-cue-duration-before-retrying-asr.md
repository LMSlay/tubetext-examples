# Verify exported cue duration before retrying transcription

A caption's source time range can be positive and still collapse to zero after export. Check the actual file the consumer rejects before paying to run speech recognition again.

A [Subgen user](https://github.com/McCloudS/subgen/issues/426) reports that some generated SRT responses contain a cue whose end is not later than its start. Their client rejects the full response, and retrying can return the same problem. This is a reported failure, not evidence of its cause. A [related pull request](https://github.com/McCloudS/subgen/pull/425) discusses timestamp guardrails; don't assume it fixes invalid start/end pairs after export.

## Check the exported timing

1. Keep the original transcript and the exact rejected artifact. Parse every exported cue with the destination's format and clock rules, recording its occurrence, start and end as printed. Test the receiving importer separately from your parser.
2. Compare start and end **after** serialization. For example, if an exporter rounds to the nearest millisecond, 1.0001 s to 1.0004 s becomes 00:00:01.000 to 00:00:01.000. A range from 1.000 s to 1.001 s is positive; positivity alone does not mean it is readable on screen.
3. Separate bad cue duration from overlap. [WebVTT](https://www.w3.org/TR/webvtt/) requires a cue's end after its start and allows overlaps in caption tracks. A later cue starting before an earlier cue ends is not by itself a zero-duration cue. Check the target's SRT import behavior rather than assuming every reader has the same rules.

## Repair only what is known

- If the source timing is good and serialization is the problem, correct the export policy and revalidate the result in the recipient. Don't invent a duration by adding a millisecond to an uncertain cue.
- If the source time itself is unknown or invalid, keep the words and flag that cue for review against the correct recording. Keep valid cues intact. If a partial export is useful and permitted, label it incomplete; if all cues fail, do not label the result “no speech.”
- If the exact exported file passes structural checks but still fails in the target, investigate the import error. Only retry transcription when there is evidence of an upstream failure a rerun could address and the retry is authorized.

Static TubeText example. No caption importer or transcription provider was run.
