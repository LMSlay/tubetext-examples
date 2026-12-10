# Review ingredient quantity conflicts in TikTok or Reels recipe imports

An ingredient name in a transcript and a number on screen aren't always enough to fill a recipe row. They might refer to different ingredients, different steps, or the total amount versus the amount added now. Confirm that both pieces of evidence refer to the same ingredient and step before comparing quantities.

Start from saved, separate sources: spoken transcript, timestamped on-screen text, and the written post description if available. See [how to distinguish these fields in a Reel export](instagram-reel-caption-vs-transcript.md). A post description may list a batch total with no clear link to the step on screen. Don't silently use it to resolve a discrepancy.

| Synthetic ingredient | Evidence within the same step | Status | Draft amount |
| --- | --- | --- | --- |
| flour | speech @ 1200 ms: 120 g; overlay @ 1300 ms: 120 g | `matched` | 120 g |
| sugar | speech @ 3100 ms: 40 g; overlay @ 3200 ms: 60 g | `review` | Leave empty |
| oil | speech @ 5300 ms: 30 g; overlay @ 5500 ms: 30 mL | `review` | Leave empty |
| salt | speech @ 6900 ms: name only | `missing` | Leave empty |
| water | overlay @ 7300 ms: 90 mL | `single_source` | 90 mL |

## What to keep for review

- Save the original text, source, timestamp or frame reference, and original unit for each observation. Where a description has no timestamp, leave it unset.
- Compare amounts in compatible units only. For mass versus volume, keep the conflict unless you have a verified, ingredient-specific conversion. Don't average two incompatible estimates.
- Treat a repeated overlay from several frames as one source. A single-source amount can be an editable suggestion; contradictory or missing values stay blank for review.
- Preserve conflicts and reviewer overrides separately from the source observations so a rerun can't hide the disagreement.

These cases are synthetic. They test review decisions after source alignment, not OCR accuracy, speech recognition, or live extraction from either platform. If you need actual Reel speech or visual evidence, check the [current Actor inputs](https://apify.com/tubetext/instagram-reels-transcript/input-schema) and [pricing](https://apify.com/tubetext/instagram-reels-transcript/pricing) first.
