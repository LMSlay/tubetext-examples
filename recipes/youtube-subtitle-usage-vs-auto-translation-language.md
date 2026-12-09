# Read YouTube auto-translated subtitle usage before commissioning a translation

A language in a YouTube subtitle usage report can be a machine-translated destination, not a caption file a creator published. Inspect the report fields and the selected video's current tracks before commissioning a new translation.

YouTube's [channel subtitles report](https://developers.google.com/youtube/reporting/v1/reports/channel_reports#subtitles) lists `channel_subtitles_a3`, with separate subtitle and auto-translated subtitle language dimensions. The [dimension definitions](https://developers.google.com/youtube/reporting/v1/reports/dimensions) use the caption language used longest during a view and exclude views where captions were off most of the time. Country is a separate dimension, not a substitute for subtitle selection.

## Two hypothetical views of the same ten-minute tutorial

| Observed use | What a subtitle-only report can tell you |
| --- | --- |
| Captions off for six minutes, Spanish subtitles for four | This view is excluded from the subtitle-language dimension because captions were mostly off. |
| Spanish auto-translated captions for eight minutes, captions off for two | This is usage of the Spanish auto-translation where reported. It is not proof an authored Spanish track exists. |

To choose one video for a localization test, keep the date range, channel and video fixed. Check whether meaningful reported Spanish auto-translation use aligns with a real gap in the video's subtitle picker. If there is a gap, start by reviewing one clip with terminology or instructions that machine translation may get wrong. If there is already an authored track, check that file before replacing it. Do not add the two dimensions together as if they represented independent audiences.

These counts do not establish language proficiency, which audio was heard, why captions were enabled, or whether anyone became a customer. The example uses no real report, account query, or Actor run.
