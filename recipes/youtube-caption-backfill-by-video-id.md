# Backfill a missing YouTube transcript without rerunning the batch

In a list of 100 authorized videos, 95 returned usable captions. Don't immediately send all 100 through a second provider or enable speech recognition on the whole list. First reconcile the input manifest against the completed dataset. “No row,” “no captions,” and “a returned track in the wrong language” point to different next actions.

## Build a small retry queue

1. Keep the original set of unique YouTube video IDs, expected language (if required), and original run/dataset reference. Resolve different URL forms to the same ID before counting. If you started with a changing channel or playlist, snapshot the intended IDs first.
2. Join the full output back to that fixed manifest. Keep a usable result unchanged. Treat a missing row as **unknown** until you check run status, result pagination, timeouts, and budgets. Check documented per-video errors rather than assuming all failures are missing captions.
3. Send only confirmed, eligible gaps to the relevant path. If captions explicitly were not available and you have permission to process the audio, a separate speech-recognition pass may help. A returned track in the wrong language needs track/language verification first; existing captions do not automatically trigger an AI fallback. A private or inaccessible upload stays out of the queue unless authorized access is available.
4. Merge back by video ID and intended language, retaining source and run provenance. Keep unresolved items visible. Before repeating a retry, check whether the previous run actually finished and whether it already produced a usable row.

## Static acceptance fixture

| ID | First pass | Next action |
|---|---|---|
| A | Usable expected-language track | Keep; no retry |
| B | Explicit no-caption status after verification | Eligible for separate audio fallback if authorized and budgeted |
| C | No result row | Investigate; not yet eligible |
| D | Returned language differs from requirement | Check track selection; don't replace with an unlabeled guess |

If a second pass produces a usable B, keep A and B as 2 of the 4 initial IDs, not “1 of 1 equals full coverage.” Track first-pass coverage, second-pass recoveries, unresolved IDs and billed costs separately.

## Apply it with TubeText

[YouTube Transcript Fast input](https://apify.com/tubetext/youtube-transcript-fast/input-schema) accepts direct video URLs and lets you disable AI fallback for the initial caption-only pass. A later pass of the small candidate set can use fallback, subject to its documented eligibility and duration settings. Check [Pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing) first: extra runs can have Actor Start charges and AI fallback is billed separately. This table is a static example, not a live run, a recoverability claim, or a pricing quote.
