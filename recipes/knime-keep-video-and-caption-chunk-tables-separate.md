# Keep video status and transcript chunks in separate KNIME tables

A batch export can contain videos with usable text, videos without a transcript, and retrieval errors. If you expand the chunks first, the videos without chunks disappear from your counts. Keep a parent table of all returned video-result rows and a child table of usable text chunks.

This walkthrough uses a fictional saved JSON file. No KNIME workflow was run against a live account, and no Actor was started.

## Start from a completed export

Use a saved JSON export or read the default dataset of an exact completed run with [the existing-run dataset endpoint](https://docs.apify.com/api/v2/actor-run-dataset-items-get). Verify the run identity, access, and expected dataset. Do not substitute a run-start or “run synchronously” endpoint. Use a read credential through your private workflow's credential settings, not a query string or a public workflow file.

For multiple pages, record the original offset before splitting the response. Get the raw array in stable source order and leave `clean`, `skipEmpty`, and server-side unrolling off when deriving indexes from positions. Advance across raw pages, never from the number of rows remaining after filtering. Freeze the source export so replaying the same import cannot shift those indexes.

## Build two tables

1. **Video results.** Read a local JSON fixture, or use KNIME's GET Request followed by JSON processing on an authorized response. Use JSON Path to select the root array's whole objects, then Ungroup the collection into one row per returned object. Capture the source row index now. Keep `videoId`, `status`, `language`, and `source` using the [TubeText output schema](https://apify.com/tubetext/youtube-transcript-fast/output-schema). Keep `no_transcript` and `error` rows even if no text is attached. Put missing or unfamiliar status values in an explicit review bucket.
2. **Text chunks.** Branch from the parent rows. On successful results with a nonempty `chunks` array, expand each whole chunk object and keep its position within that array. Validate its text and timing before indexing. Keep the returned language and source from the parent. Avoid expanding start times and texts as independent arrays; missing values can misalign them. The documented chunks are optional word groups with bounds, not a guarantee of original caption cue boundaries.
3. **Link them.** Use a frozen export ID and raw source row index as the parent key, and add the original chunk index to identify each child. Keep the video ID for lookup, but do not make it the sole record key: separate rows can have the same ID and different languages. Empty, null, and absent chunks mean no child rows; even an `ok` parent may not have chunks.

Example: a three-video fixture has one `ok` video with two chunks, one `no_transcript` and one `error`. The parent result is three rows; the child result is two. Neither count is a billable-event total.

Use synthetic rows to test sharing. [KNIME's workflow security guidance](https://docs.knime.com/ap/latest/analytics_platform_best_practices_guide/#make-your-workflow-secure) explains why executed node data and configuration must be reviewed before publishing. Do not include actual exports, tokens, or customer logs in a public workflow.

Eleven offline checks covered successful rows, zero start, malformed timing, stable source and chunk order, two languages for one video, failed rows, empty or missing chunks, re-importing the same source, and rejecting an unexpected response wrapper. No hosted KNIME execution or paid transaction was tested.
