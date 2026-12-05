# Compare transcript versions against the same corrected reference

Before reprocessing a corpus, test a few authorized clips against transcripts that people already checked. Freeze those corrections as the reference; they are not a model output to improve during the comparison.

1. Record the exact audio version and start/end time for each clip. Export the previous transcript if it is already cached; rerun only the candidate on the matching clip. A revised or shortened audio file is a different test.
2. Decide how to treat case, punctuation, numbers and filler before scoring either output. Keep the original text as well as the normalized copy. [NIST's SCTK scoring tool](https://github.com/usnistgov/SCTK/blob/master/doc/sclite.htm) aligns references and hypotheses to count errors; report substitutions, deletions and insertions relative to the reference word count. Count failed or incomplete clips separately rather than leaving them out.
3. Inspect the errors your workflow cannot tolerate, such as names, quantities and dates. Check subtitle timings separately from transcript words, and compare the candidate's cost for all attempted clips, not just successful ones.

**Fictional example:** Both outputs score 2 errors on a 100-word reference. One misspells two filler words; the other changes “15” to “50” and misses a product name. They tie on word error rate, but only the first is safe to reuse for a brief that quotes the number.

[TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast/output-schema) documents text and optional SRT output for supported sources. Use an export as a candidate, not as the human reference, and keep existing captions separate from audio-generated output. TubeText Labs maintains the Actor. This example is not a benchmark result or an Actor run.
