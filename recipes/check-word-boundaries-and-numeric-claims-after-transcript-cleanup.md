# Check word boundaries and numeric claims after transcript cleanup

A [December 25, 2026 open Whisper pull request](https://github.com/openai/whisper/pull/2981) describes how deleting inline annotations can join adjacent English words. A reviewer showed that this can also affect later number and currency normalization. The discussion reports isolated text-normalizer checks, not audio inference or word error rate. The proposal is not a released fix, and this is not evidence that any hosted transcription service deploys the same normalizer.

This matters when you turn interview transcripts, product demonstrations, or ad research into price, quantity, or measurement tables. A small string-cleaning step can change the data you extract.

## Compare raw and cleaned text before extracting amounts

Use a versioned raw transcript and a separate derived copy. In the examples below, all lines and values are invented. A reviewer has confirmed that each bracketed annotation represents a sound, not spoken information; this assumption is essential.

| Original text | Deleting annotation without separator | Preserve the word boundary | Candidate interpretation |
|---|---|---|---|
| "The sample is forty[cough]two dollars." | fortytwo | forty two | 42 dollars |
| "We need six[noise]point five metres." | sixpoint five | six point five | 6.5 metres |
| "Buy a pack of sixteen[clap]units." | sixteenunits | sixteen units | 16 units |
| "The price is [uncertain] dollars." | Missing amount | Amount unknown | Do not invent a number |

Do not replace every bracketed phrase blindly. A note might preserve valuable information, uncertainty, accessibility sound cues, or an editorial correction. A separator also does not resolve whether the underlying speech actually meant forty-two dollars, forty-two cents, or another currency. Check the original audio and context for important factual claims.

## Static review workflow

1. Store the original received transcript, media ID/revision, source language and available cue/segment timestamps. Keep the original bytes unchanged.
2. Make a derived version with documented cleanup rules. If a non-speech annotation is safe to remove, preserve the boundary between adjacent spoken words. Preserve the annotation in the original or a separate metadata field.
3. Compare the text before and after normalization. Flag fused or split tokens, altered numbers, currency, unit, negation, percentages and ranges. Preserve format and meaning separately from typography.
4. Keep `raw_phrase`, `candidate_value`, `candidate_unit_or_currency`, `source_segment_id`, `source_time`, `cleanup_revision` and `verification_status`. Use null for an unknown value. Do not silently convert an unknown price to zero.
5. Ask a reviewer to check the original media around the relevant timestamp for consequential prices, discounts, sizes, quantities or contractual claims. Leave unverified candidate values out of calculations that require verified numbers.
6. Reuse the approved transcript/version; do not re-transcribe a recording merely because a downstream formatting change was incorrect. If there is a separate ASR quality issue, evaluate it independently. Never turn transcript cleanup into a change of the source media or its timestamps.

For example, assume a training-video author says a sample costs forty-two dollars and an independent price sheet confirms that claim. An extract of 42 dollars can be marked checked against those sources. A missing quantity or uncertain currency in a second clip must stay unresolved even if the first line looks correct. A public ad's spoken claim is not a verified checkout price or actual invoice.

## Where TubeText fits

[TubeText Podcast & Video Transcript](https://apify.com/tubetext/any-video-podcast-transcript) documents transcription of authorized supported audio/video links and optional timestamps and SRT. This can be a source of text and time references for review. [TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) describes extracting creative claims and other analysis fields. Neither product promises financial reconciliation, exact number extraction, an audit trail for this specific text-normalizer, or validation of the advertised price against checkout. There is no evidence here of the specific normalizer deployed by TubeText.

Use only media you have permission to process. The static examples show how to preserve meaning during a downstream cleanup step; no inference, paid Actor execution or upstream library modification was performed.

*TubeText Labs — static text review illustration, not a benchmark or a product repair.*
