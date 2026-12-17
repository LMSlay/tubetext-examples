# Verify transcript citations through turn merging and chunk overlap

When you already have approved subtitles or an exported transcript, test the import and its citations before recording or transcribing again. A search chunk can repeat source text for context without increasing covered source material.

Use this synthetic source, retaining its source revision and original time units:

| Source ID | Who | Time in seconds | Text |
| --- | --- | --- | --- |
| A1 | Alex | 0.0–1.0 | The sample is ready. |
| A2 | Alex | 1.3–2.0 | It is labeled blue. |
| B1 | Sam | 2.4–3.4 | I'll check it. |
| C1 | Casey | 3.7–4.7 | Send the result. |

If your policy merges A1 and A2, the merged turn A has endpoints 0.0 and 2.0 but still references **two separate intervals**, with a 0.3 s gap. Put turns A and B in one chunk and turns B and C in another. The two chunks reference four unique source intervals, not five, and the covered union of the source intervals is 3.7 s, not the elapsed 4.7 s. Token counts for storage or model usage are a separate measurement.

1. For each exported turn, retain enough information to identify its source bytes or stable revision, parser version, exact source spans, and original timestamps. An unlabeled span stays unlabeled; don't guess identity.
2. For each chunk, verify the links back to its source turns and spans, including the intentionally repeated turn B. Context headers are not spoken evidence. If a consumer counts source material, deduplicate by source revision and span, not by text equality.
3. Follow a sample citation back to its source revision and verify the text and time. Then test a stale revision and a missing reference; report them rather than showing a misleading citation. Keep the source and any private text local or within the approved workflow.

Static fixture only, prompted by [corpus-kb #791](https://github.com/moliver28/corpus-kb/issues/791). No ingestion job, audio upload, or application run was performed.
