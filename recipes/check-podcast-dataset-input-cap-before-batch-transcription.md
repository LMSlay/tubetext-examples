# Check the input cap before sending a podcast dataset to transcription

A source dataset can contain 150 media items while the downstream transcription job is configured to read at most 50. Check the input limit before blaming a daily quota, paying for a second run, or counting all 150 as attempted.

For [TubeText Podcast & Video Transcript](https://apify.com/tubetext/any-video-podcast-transcript/input-schema), check which input path you chose: direct `urls` or an existing `datasetId`. The documented default for `maxItemsFromDataset` is **50**. That is a limit on the dataset input. `maxMinutesPerItem` limits each item separately; `maxConcurrency` limits parallel work. These are not an account's daily quota. If you need SRT, check that `includeSrt` is enabled; the default is off.

## Reconcile one batch against its source list

1. Save a manifest of the authorized media IDs or URLs you intended to process. Count source rows, usable distinct links, and duplicate or missing links separately.
2. Before starting work, compare that list with your requested dataset-input limit and your run budget. If you split a job across runs, partition the input by IDs into separate lists; resending the same dataset with the same cap does not establish that you advanced to the next group.
3. Afterward, match actual results to the manifest. Track usable outputs, explicit skips and failures, and items not observed in the run. An unobserved source row is not automatically a failed transcription.
4. When you resume, target only the IDs still pending or approved for retry. Read the [current pricing](https://apify.com/tubetext/any-video-podcast-transcript/pricing) first; separate runs can incur their own charges.

| Synthetic evidence | What you can conclude |
| --- | --- |
| 150 valid distinct source links, input cap 50 | At most 50 dataset items can enter through that capped input; no proof that any succeeded |
| 50 admitted, 44 usable, 4 explicit failures, 2 skipped | 44 usable, 6 known unsuccessful or skipped; the original other 100 are still outside this run |
| 50 source links and all 50 return valid text, no SRT requested | Text can be complete while subtitle files were not requested |
| 150 input rows, of which 20 contain duplicate URLs | Reconcile by unique source IDs; don't count 150 distinct files |

This checklist uses synthetic rows. It does not start an Actor, upload local files, or assert that a chosen cap increases the account quota.
