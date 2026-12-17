# Verify transcript metadata after importing into another tool

A successful upload does not prove the destination preserved the original timing, speakers or confidence. Check the source export, the conversion and the destination independently. Use this synthetic fixture to catch obvious mapping errors, then repeat on a current, consented real export before claiming compatibility.

## A minimal fixture

These field names are illustrative, not a vendor schema. For a JSON source reporting seconds, keep a copy of the original and normalize the units only once:

| Item | In the source | Expected after mapping to milliseconds |
| --- | --- | --- |
| “blue” | 1.250–1.550 s, speaker A, confidence 0.0 | 1250–1550 ms; A; numeric 0.0 |
| “harbor” | 1.550–2.100 s, speaker A, confidence omitted | 1550–2100 ms; A; unscored, not zero |
| “yes” | 1.800–2.400 s, speaker omitted | 1800–2400 ms; unknown, not A |

Record the export's schema/revision and time units. Check word timings against the source if the destination claims to preserve word-level detail. If it only accepts cue-level data, verify the supported granularity and record what is genuinely lost. Keep unavailable and zero confidence distinct; do not compare numeric thresholds across providers unless their scales and behavior have been validated on the same consented sample.

Run a separate WebVTT test with a named voice tag and a cue setting, plus an overlapping cue without a voice tag. For example, an A cue at 00:01.250–00:02.100 with a line setting, and an unnamed cue at 00:01.800–00:02.400. Overlap can represent simultaneous speech. Preserve both intervals and the unknown speaker. If layout settings are not supported at the destination, report that explicitly rather than silently claiming fidelity. Do not infer confidence from VTT timing.

## Check the destination, not just the adapter

1. Compare the conversion result with the original export. Confirm source IDs or provenance, units, timings, speaker labels, and missing-value handling.
2. Import into a test copy of the intended destination. Open a rendered turn and seek to the corresponding audio. Inspect a machine-readable readback too, when supported, to distinguish stored values from default badges in the UI.
3. Check the overlapping interval and at least one long-duration boundary. Record whether indexing, rendering, seeking and any section splitting are correct independently. An imported item count is not proof of accurate dates, times, labels or scores.
4. Before certifying a provider/adapter pair, use a current, authorized test recording with no customer data. Record tool versions and tested scope. If genuine exports are unavailable, say **synthetic coverage only**; do not convert that to an integration claim.

[ClickHouse Loom #4709](https://github.com/ClickHouse/loom/issues/4709) explicitly requests real-export tests of speaker, timing, confidence and WebVTT details. It was open when checked. This checklist did not upload files or test a vendor, Loom or TubeText runtime. TubeText can supply transcript material for supported inputs, but this page does not establish any native integration.
