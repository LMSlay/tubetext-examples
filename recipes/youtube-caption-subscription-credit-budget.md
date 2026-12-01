# Compare YouTube caption subscriptions by usable timed captions, not credits

A plan with 25,000 credits does not necessarily deliver 25,000 usable subtitle files. Count the credits spent discovering videos or languages separately from successful captions in the language you need.

## Worked example: one shared monthly pool

[GetYouTubeTranscript's pricing](https://getyoutubetranscript.com/pricing) lists a $49 plan with 25,000 monthly credits. Its [API docs](https://getyoutubetranscript.com/docs) list one credit for a successful native-caption request, one for a language lookup, and one per search page. The table assumes one usable timed caption per remaining credit and that the entire pool is spent by the end of the month.

| Credits spent on search and language discovery | Remaining for native captions | Subscription cost per 1,000 usable captions |
| ---: | ---: | ---: |
| 0 | 25,000 | $1.96 |
| 5,000 | 20,000 | $2.45 |
| 7,000 | 18,000 | $2.72 |

By comparison, [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast/pricing) bills $2.50 per 1,000 delivered transcripts on the Apify Free tier, plus Actor Start charges, before account credits. That comparison assumes you already have the video IDs; it does not include a separate discovery tool. Fixed monthly spend, top-up packs, the actual completion rate and shared plan credits can all change the comparison.

## Reconcile a small sample before expanding it

1. Start with the same list of authorized video IDs and requested caption languages. Ask for timestamps. Keep AI out of a native-caption comparison, including explicitly setting [TubeText's `aiFallback` to `false`](https://apify.com/tubetext/youtube-transcript-fast/input-schema).
2. Download all result pages after the job finishes. Compare returned language, timestamp presence and usable text for each ID. A provider can report success while the result still fails your language or timestamp requirement. Keep that row's actual charge in the cost total.
3. Divide the full cost you want to compare by the number of usable captions, not by attempted videos, returned rows or API credits. Report what was included and any results still unknown. Record time to the complete export, not only the batch acceptance time.

Pricing checked December 1, 2026; examples are arithmetic, not a live bill, throughput test, or coverage claim.
