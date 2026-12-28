# Validate Reel links before chaining an upstream Apify dataset

A discovery Actor can finish successfully and still return rows that the next Actor cannot use. A change from normalized post links to raw media objects, a missing date, or a changed field type can leave an automated transcription pipeline with unusable data. Validate the intermediate dataset before starting the next billable step.

## 1. Preserve the upstream dataset and its contract

Record the discovery run ID, dataset ID, selected Actor version/build if available, and the last known accepted field mapping. Keep the original JSON rows for diagnosis, subject to your retention rules. Apify's [dataset-items endpoint](https://docs.apify.com/api/v2/dataset-items-get) supports selecting, omitting and transforming fields; compare equivalent raw reads before concluding that the upstream Actor itself dropped a field. A spreadsheet's missing column can also be an export-view problem.

Identify which fields your specific workflow requires:

- A public Reel/post link that actually identifies the intended video, not a user profile, audio page, blank value or temporary media asset.
- Original upstream row identity and provenance for reconciliation with your selections.
- Publication time if a date-window report needs it; do not substitute the discovery time.
- Optional metadata such as the music label or view count, unless your particular selection rule depends on it.

If an upstream field is renamed or nested, quarantine affected rows until the adapter has a verified mapping. Do not guess a permalink from an unrelated ID. Preserve unknown values, rather than dropping the entire valid row when an unrelated optional metric is absent.

## 2. Count usable links, not raw rows

Fictional data below uses symbolic links, rather than actual Instagram posts. Field names are local preflight fields; this is not a claim about either Actor's exact raw output.

| Source row | Link or problem | Local decision |
|---|---|---|
| A1 | reel/A | accept A |
| A2 | same reel/A, another selection reason | duplicate; retain provenance |
| B1 | reel/B, optional audio label absent | accept B for speech-only |
| C1 | raw media object with no mapped public link | hold: mapping unknown |
| D1 | empty link | hold: missing identity |
| E1 | profile link | hold: not the intended individual video |
| F1 | /p/F, media type unknown | hold until verified to be video |

Seven raw rows become **two unique eligible videos**, one duplicate and four held rows. The hold list is not evidence that four videos were deleted or lack speech. If you require audio labels for a separate report, B remains unknown for that report. If your date criterion requires publication time, do not accept undated rows into the date-limited cohort.

[TubeText's Instagram Reels input schema](https://apify.com/tubetext/instagram-reels-transcript/input-schema) accepts direct links or a readable dataset from another Actor using `datasetId`, with `datasetSortBy` and `maxVideosFromDataset` settings. The dataset must supply usable links; the tool does not promise compatibility with every third-party raw format. A validated list of explicit Reel links is another documented input route. Profile inputs can discover multiple public Reels, so do not mix a profile into a fixed-link list by accident. Check the [current pricing](https://apify.com/tubetext/instagram-reels-transcript/pricing) for start, delivered results and optional charges.

## 3. Separate supplier write validation from consumer acceptance

For your own discovery Actor, [Apify documents](https://docs.apify.com/storage/dataset-schema/validation) item schema validation in the default dataset: if one or more items fail the configured schema, that insertion request is rejected with a 400 error. This is not validation of named datasets or a guarantee of end-to-end completeness. Allow legitimate error/summary rows explicitly in your own schema, and check the saved fields and row counts after each write. Do not infer that a third-party Actor uses a particular validation configuration.

A consumer still needs its own acceptance ledger when the source is an existing dataset. Record eligible unique links, duplicates, unmapped/held rows, and actually returned transcript results. Match outputs back to the selected identity. Do not automatically start another discovery run just because the transcript job has missing or failed results: first inspect whether the existing data can be repaired or the downstream import retried, and confirm the cost of any new run.

*TubeText maintains this static, AI-assisted workflow guide. It uses fictional rows and calculation checks; no Actor, billable run, private dataset or live post was accessed. It does not guarantee that every accepted link yields a transcript.*
