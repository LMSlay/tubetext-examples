# Compare transcript providers on the same requested-video cohort

Before replacing a transcript Actor in a recurring workflow, freeze the input population. Comparing only rows that each provider returned successfully can hide missing videos, incorrect-language fallback and incomplete results. A provider switch that preserves a consumer's cue shape is useful, but it does not by itself demonstrate comparable coverage or cost.

## Build a paired receipt

For each requested video, keep the same language requirement, permitted source mode (captions-only or separately authorized speech-to-text), timing/coverage requirement and output contract. Record each attempt, including errors, missing rows, cache provenance, the actually returned language, and whether it satisfied the frozen acceptance rule. Bypass your own transcript cache for an authorized comparison; that alone does not prove the upstream provider made a fresh retrieval.

For example, a workflow may accept only nonempty original-language caption cues with numeric nonnegative start and positive duration. A translated or generated text may be useful elsewhere but does not pass this particular rule. A successful Actor run does not prove every requested video supplied a usable result. An empty or missing row is not confirmation that the video has no captions.

## Worked example (fictional; no live runs)

| Paired result | Requested videos |
|---|---:|
| Both providers meet the contract | 5 |
| Only provider A meets the contract | 2 |
| Only provider B meets the contract | 1 |
| Neither meets the contract | 2 |
| Total fixed population | 10 |

A accepted 7/10; B accepted 6/10. Their combined coverage on these same requests is 8/10, not 13/10. Inspect the three discordant pairs before drawing conclusions: one provider may have a wrong-language result, a missing output row or a different cue format. Do not attribute the cause to a specific service without evidence.

Suppose the complete customer-side recorded charges for this fictional batch, including starts, outputs and retries, are $0.024 for A and $0.018 for B. Cost per accepted video is approximately $0.00343 for A and $0.00300 for B; that does not make B better for a workflow that requires at least 70% usable coverage. Report the population, acceptance count, total charges and cost per accepted result together. When no result passes, cost per accepted result is undefined, not zero. Do not treat unknown charges as free or as operator profit.

## Apply to a documented Actor

[TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast/input-schema) supports URL lists and optional timed segments. Explicitly set `aiFallback: false` for a captions-only comparison; it is on by default. Validate each output row's documented status and source, match the requested video ID, retain requested and returned language separately, and validate the cue timings before accepting a result. Do not cache error or no-transcript rows as successful transcripts. Compare actual posted events and current [pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing), not just a per-result headline; [Apify's pay-per-event documentation](https://docs.apify.com/actors/monetize/pay-per-event) explains start and other events.

This is a static acceptance example by TubeText Labs, not a measured provider comparison, free-run promise, production adapter or statement of current costs. Related: [replacement contract](apify-transcript-actor-swap-contract.md), [cache provenance](transcript-provider-cache-hit-vs-cold-coverage.md), and [returned-language verification](verify-the-returned-youtube-caption-language-and-provenance.md).
