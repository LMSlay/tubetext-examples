# Audit transcript coverage before scoring the full recording

A transcript from three successful chunks is not a full-length result if the fourth chunk failed. Show timed coverage and word error rate (WER) alongside each other so dropping hard audio cannot improve the headline result.

1. Freeze the parent media version, language, exact evaluation interval and reference transcript. If segmenting, retain chunk IDs and mappings to the original audio clock. Mark any overlap explicitly.
2. Account for every intended chunk: decoded and aligned, failed, truncated, or never sent. Measure union coverage on the intended interval; do not double-count overlap or infer coverage just because the file lasted a certain number of seconds.
3. Resolve duplicate boundary words on the parent clock before scoring the reconstruction. Use one normalization policy for both reference and output. Score the parent only if full enough for the declared protocol. If deliberately scoring a partial run end to end, include omitted reference words as deletions and label the missing interval. A successful-chunks-only score must be labeled as such.
4. Report whole-file and segmented runs separately. Include file counts, reference coverage, retries and processing cost before comparing. A score on earnings calls does not establish quality on podcasts, mixed languages or different audio cuts.

**Synthetic check:** Four non-overlapping chunks each contain 100 reference words. Three finish with 15 total word errors; the last fails and has no hypothesis. The successful subset is 15 / 300 = 5% WER. A deliberately inclusive score treating the failed chunk as missing output has 115 / 400 = 28.75% WER, assuming the missing reference words align as deletions. Neither is a measured vendor benchmark.

[Artificial Analysis documents](https://artificialanalysis.ai/methodology/speech-to-text) when its earnings-call evaluation uses the parent audio or reassembles smaller segments. This handoff is a static QA example, not a TubeText accuracy claim.
