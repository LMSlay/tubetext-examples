# Estimate the cost of an Apify podcast transcript before a batch

A price per transcribed minute can be just one line of a run's cost. Before quoting a batch to a client or budgeting a feed, open the Actor's **Pricing → All events** table and use the column for your Apify plan.

## Example: one 45-minute public episode

For [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/pricing), the Free-plan rates checked November 28, 2026 give the following estimate. This assumes **one start**, **45 charged transcribed minutes**, **45 charged processing minutes**, and **speaker labels off**.

| Event | Calculation | USD |
| --- | ---: | ---: |
| Transcribed minutes | 45 × $0.004 | $0.180 |
| Processing minutes | 45 × $0.001 | $0.045 |
| Actor Start | 1 × $0.001 | $0.001 |
| **Total before Apify account credits** | | **$0.226** |

The $0.18 transcription component alone is not the example's total. If 45 speaker-label minutes are also charged at the listed Free rate, the estimate becomes $0.271. Don't treat a plan allowance as a discount on the per-event rates; it can cover eligible usage, but it doesn't change how many events were recorded.

## Reconcile a completed run

1. Match the episode URL and check that the transcript reaches the expected ending. A returned row isn't proof the whole episode was delivered.
2. Check the actual charged event counts and compare them to the tier and prices for that run. [Apify's Get Actor run docs](https://docs.apify.com/api/v2/actor-run-get) describe `chargedEventCounts` and the per-event USD breakdown (`eventUsage`) when available; the latter is not shown for owner-started runs. A transcript's displayed duration alone is not a receipt.
3. When comparing products, use the same input and count **complete usable episodes**. Check for fixed-size billing windows, separate start charges, caps and charges for partial output or retries. Don't compare the headline price of a partial episode with the delivered cost of a complete one.

Related: [Select the full episode, not its trailer or bonus](podcast-full-episode-vs-trailer.md). This is public rate-table arithmetic, not an Actor run, invoice, or spend guarantee.
