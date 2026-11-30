# Write a video breakdown in English without losing the original offer

A creative team can compare Spanish ads using English notes while keeping the words that appeared in the video. This matters when one word changes the offer: “hasta el 30 %” means “up to 30%,” not “30% off everything.”

## Keep analysis, evidence and translation separate

1. For the [TubeText Video Breakdown input](https://apify.com/tubetext/video-breakdown-ai/input-schema), use `outputLanguage: "English"`, `translateQuotes: false` and `includeTranscript: true` when the brief needs original-language candidate quotes and a transcript field. The documented settings control analysis language separately from the translation of spoken and on-screen quotes.
2. Store the source URL and a time or time range. Keep spoken words, on-screen text, and the analyst's interpretation in separate columns. Use the source video to check a candidate quote: a caption can mishear a qualifier, and the frame sampled for analysis may miss a short disclaimer.
3. Add a separate translated column if the reviewer needs one. With `translateQuotes: true`, the [input schema](https://apify.com/tubetext/video-breakdown-ai/input-schema) documents translated quote fields and the retained original transcript when included. That transcript is for speech; do not assume it preserves original on-screen copy after translation.

### Fictional review row

| Time | Source text, checked in this example | English translation | Analyst's note |
| --- | --- | --- | --- |
| 00:12–00:15 | Hasta el 30 % en modelos seleccionados | Up to 30% on selected models | Do not record a sitewide 30% discount. |

This is a made-up example, not a runtime result or evidence about an advertiser. If a date, qualifier or offer amount cannot be verified, leave it unresolved rather than turning a model inference into a quote. Check [current prices](https://apify.com/tubetext/video-breakdown-ai/pricing) before any new run; applicable start, length, proxy or failed download events can affect the bill.
