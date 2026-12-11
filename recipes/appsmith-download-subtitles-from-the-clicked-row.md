# Download the clicked video's SRT in Appsmith without rerunning Apify

You have a private review table of finished [TubeText YouTube transcript](https://apify.com/tubetext/youtube-transcript-fast) results. You selected video A earlier, then filtered the table and pressed the Download SRT button on video B. The button should download B, no matter what the table still considers selected.

## 1. Use the row that triggered the button

The [Appsmith Table reference](https://docs.appsmith.com/reference/widgets/table#triggeredrow-object) calls this `triggeredRow`. `selectedRow` is for actions on the selected row, not the clicked button. The [index discussion](https://github.com/appsmithorg/appsmith-docs/issues/3075) shows why reusing row indices after filtering is brittle. The documented `triggeredRowIndex` refers to the underlying table; don't apply it to the filtered list.

Give the table a stable unique primary key. In the button action, pass `ReviewTable.triggeredRow` to your download handler. Before the first asynchronous step, copy the key fields to local variables. The handler shouldn't reread the widget's selection after a query returns.

| Example row | Run | Dataset | Video | Language | Saved version |
| --- | --- | --- | --- | --- | --- |
| A (selected) | demo-run | demo-dataset | video-a | en-US | 1 |
| B (clicked) | demo-run | demo-dataset | video-b | es | 1 |

The table uses fictional IDs. Run ID, dataset ID and saved version here are **your review app's provenance fields**, not a claim that each Actor output row contains them. Build these fields when you stage the dataset. Preserve the actual caption language rather than relabeling it as the requested language. Where a dataset can contain multiple rows with the same tuple, give each staged result a separate stable item ID and validate that too.

## 2. Check the returned subtitle before downloading

- If the subtitle is already present on the staged row, use it. If not, use a read-only query keyed to that exact staged record. Verify the response matches the saved identifiers. If it doesn't match, stop and show an error. Never fall back to the latest run, another language, or the selected row.
- Read the [TubeText output schema](https://apify.com/tubetext/youtube-transcript-fast/output-schema) before mapping fields. `srt` is optional and depends on `includeSrt`; plain transcript text or JSON isn't an SRT. A `no_transcript` row isn't downloadable. If you need a subtitle file, check that the returned text has parseable timecodes and cue content. Use a real subtitle parser when full validation matters.
- Pass the original SRT string to [download()](https://docs.appsmith.com/reference/appsmith-framework/widget-actions/download) with a filename such as `video-b.es.v1.srt`. Don't stringify JSON, trim caption lines, or rewrite timestamps. A filename extension doesn't convert the text.

For one synthetic example, a JS handler can end with `await download(verifiedSrt, "video-b.es.v1.srt", "text/plain")` after the identity and cue checks. A successful call is not a substitute for opening the saved file in the target editor and confirming its first and last cues.

## 3. Keep this a review app

Use an already completed [Apify run's dataset](https://docs.apify.com/api/v2/actor-run-dataset-items-get) or synthetic staging data. Don't add an Actor start call to the download button or load it on page open. Use an explicit user-triggered read if you need fresh data. Keep credentials out of table objects and don't share a public or forkable app containing customer captions. If long responses exceed [Appsmith's query limits](https://docs.appsmith.com/help-and-support/troubleshooting-guide/query-errors), fetch just the verified record or page the dataset; don't retry by rerunning the Actor. Appsmith and Apify costs remain separate.

Nine offline fixture checks covered wrong row, correct multilingual multiline SRT preserved exactly, wrong language, wrong run, wrong dataset, stale version, JSON disguised as SRT, no transcript, and missing identifiers. No live Appsmith app, download, credentials, or paid Actor execution was used.
