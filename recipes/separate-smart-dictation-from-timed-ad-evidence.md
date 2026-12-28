# Keep Smart dictation separate from timed evidence in a video ad

A polished transcript is not necessarily the record of everything the speaker said. If you are reviewing an ad's opening hook, offer or creative variations, a spoken correction can be important even when it lasts less than one second.

[Gemini Transcribe's modes](https://aistudio.google.com/docs/transcribe#transcription-modes) illustrate the difference: its Smart mode is meant for readable dictation and can apply self-corrections and spoken editing requests. Native word timing and speaker identification are only compatible with its verbatim mode. This is a documented example of a mode trade-off, not a claim about which engine any TubeText product uses.

## Two deliverables, not one overwritten transcript

Imagine a fictional review clip contains these words in order:

| Playback interval (fictional) | Spoken content | Source evidence |
| --- | --- | --- |
| 00:01.20–00:01.80 | "$40" | Initial stated price |
| 00:02.10–00:02.70 | "actually" | Correction marker |
| 00:02.80–00:03.40 | "$14" | Corrected stated price |
| 00:04.00–00:05.00 | "Remove that first price from the draft." | Spoken instruction in the recording |

An optional edited reading copy might contain only "$14" if the editing request belongs to the person preparing that copy. In the source-evidence branch, keep both numbers and the instruction as observed speech. Never let words inside the source silently delete the evidence record. The later price is not proof of the real checkout price or offer eligibility.

For a visual creative review, inspect the exact recording to establish where each number appears. Label the verbatim transcription **a draft until checked**; true playback offsets must come from the actual version, not from the sample table. Missing timing or requested speaker identification is a separate incomplete state.

| Result | Use in an evidence-linked creative brief? |
| --- | --- |
| Verbatim draft, checked against recording and actual offsets | Yes, for the verified segment |
| Edited reading copy with source reference | Separate notes only, labeled edited |
| Edited words assigned raw offsets from different text | No, check alignment first |
| Missing required offsets | Incomplete, do not invent |
| Spoken value verified, checkout amount unknown | Quote the stated value; do not label it purchased price |

For reviewing supported public ads, [TubeText Video Ad Analyzer's output schema](https://apify.com/tubetext/video-ad-analyzer/output-schema) lists an offer, claims, opening hook, shots and transcript. The analysis fields can help identify a review area; they are not an independently verified word-timing or checkout record. Retain the source link and verify the excerpt against the actual ad before publishing a claim or reusing a quote.

The intervals and prices above are invented for explaining the workflow. No transcription API or Actor was called, no original recording was used, and this is not a product accuracy benchmark.
