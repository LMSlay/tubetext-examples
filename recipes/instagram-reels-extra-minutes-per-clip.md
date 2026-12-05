# Budget Instagram Reel transcripts by clip, not average length

If you have nine minutes of audio across three Reels, the extra-minute bill can still differ from another nine-minute batch. [TubeText Instagram Reels Transcript](https://apify.com/tubetext/instagram-reels-transcript) includes the first three audio minutes **per Reel** and counts each started minute above that. An unused allowance on a short Reel doesn't offset a longer one.

## Same total duration, different bills

Assume one run per batch, three successful uncached speech transcripts, no on-screen-text events, and no credits applied. Use the [current Pricing tab](https://apify.com/tubetext/instagram-reels-transcript/pricing) for your plan. In this Free-plan example, one transcript costs $0.010, each extra minute is $0.003, and a run start is $0.00005.

| Audio in the batch | Extra minutes by clip | Estimated total |
| --- | --- | --- |
| 3:00 + 3:00 + 3:00 | 0 + 0 + 0 | $0.03005 |
| 3:05 + 3:05 + 2:50 | 1 + 1 + 0 | $0.03605 |

Neither rounding the ten extra seconds together nor using the three-minute batch average gets the second answer. Subtract the included time and round up **for each clip** before adding the extra-minute counts. If you only know the public video's listed duration, treat it as an estimate for the audio length, not the metered result.

In an existing export, [check `billedExtraMinutes` and whether the row was cached or charged](https://apify.com/tubetext/instagram-reels-transcript/output-schema). Use the run's charges for billing reconciliation. A returned row isn't necessarily a newly charged transcript, and optional on-screen text is a separate event when delivered. The table uses fictional clips and list prices, not a billed run.
