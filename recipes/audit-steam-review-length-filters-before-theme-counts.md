# Audit Steam review length filters before counting complaints

A review text cleaning rule can be helpful for one sentiment model but hide important feedback for a game product team. For example, the published [Steam Review Collector research companion](https://github.com/nima265/Steam-Review-Collector/blob/main/README.md) documents configurable 15–460 character length limits used in its 2026 research dataset. That is a specific model-data selection, not a requirement for interpreting all Steam reviews.

The [Steamworks review API documentation](https://partner.steamgames.com/doc/store/getreviews?l=english&language=czech) describes a native recommendation flag separate from the written review. Do not infer that the recommendation is absent, invalid or positive just because the text fails a cleaning threshold.

## Example with a fixed review sample

These are six fictional records, not sampled live Steam data. The lengths are illustrative metadata, not the lengths of the short descriptions displayed here.

| Record | Characters | Recommended | Text topic | Keep for 15–460 character model input |
|---|---:|---|---|---|
| A | 9 | No | Crash | No |
| B | 125 | Yes | Art | Yes |
| C | 500 | No | Controller and crash details | No |
| D | 91 | Yes | Exploration | Yes |
| E | 60 | No | Crash | Yes |
| F | 4 | Yes | Generic praise | No |

In this sample:
- Collected reviews: 6, of which 3 are negative (50%).
- Length-qualified model inputs: 3, of which 1 is negative (33.3%).
- Crash mentions in manually classified original rows: 3 of 6. Crash mentions among the qualified rows: 1 of 3.

There was **no change in audience sentiment** between these two calculations. Only the preprocessing changed. The long report C may be the most useful diagnostic description even though the model input excludes it.

For recurring reports, preserve the unmodified authorized export. Save the cleaning-policy version and its counts per application, recommendation, language, observation period and exclusion reason. Define the unit of length (for example Unicode code points) consistently, especially when comparing languages. Keep the model input as a derived view rather than silently using it to replace the review sample. Manually inspect excluded brief and long complaints, and never treat generic praise as automatically invalid merely because its text is short. An empty or unavailable text field also needs its own state instead of being assigned a zero-length sentiment judgment.

## Applying this to a review export

[TubeText Steam Reviews](https://apify.com/tubetext/steam-reviews-scraper) documents review text, recommendation, language, date, playtime and optional AI analysis. The README describes an AI report using up to 300 reviews; a report's theme shares cannot stand in for the full export or the game's store score. Keep the review observations, any model-selected subset, the report's sample scope and the store aggregate separate. If the inputs to a summarization step cannot be confirmed, label its denominator unknown instead of multiplying its theme percentages by the game's total reviews.

This is a static educational example; no Actor, model or Steam data request was executed. Follow platform terms and avoid identifying individual reviewers in shared reports. Published by TubeText Labs.
