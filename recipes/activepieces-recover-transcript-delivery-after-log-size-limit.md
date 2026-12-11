# Recover transcript delivery after an Activepieces log-size failure

An Activepieces run can fail after Apify has already produced the transcripts. If Activepieces shows `LOG_SIZE_EXCEEDED`, check the original run and the destination before relaunching anything.

1. Look up the exact Apify run ID and confirm it succeeded. Use its `defaultDatasetId` with the [Activepieces Apify dataset action](https://docs.apify.com/integrations/activepieces#available-triggers-and-actions). Verify per-row transcript status, not just the run status.
2. Check which destination writes actually landed. Use stable keys such as run ID, video ID and language, plus artifact/version or chunk index when the workflow has multiple rows per video. Resolve uncertain writes before retrying. An offset alone is safe for a checkpoint only if the exact completed dataset, order and page size stay fixed.
3. Resume delivery in bounded separate runs if needed, or pass counts and access-controlled file references between steps. Four smaller pages in the *same* run still accumulate. Don't include private transcript text or signed URLs in debugging output.

[Activepieces Cloud limits](https://www.activepieces.com/docs/install/reference/limits#files--flow-run-logs) distinguish storage from accounting: step outputs may be moved out of the inline log, but their original size still counts toward the documented cumulative 25 MB limit. Four hypothetical 8 MB outputs already total 32 MB before other input/output. That's a size illustration, not a cost estimate or a tested production threshold.

```js
const outputBytes = [8_000_000, 8_000_000, 8_000_000, 8_000_000];
const sum = outputBytes.reduce((a, b) => a + b, 0);
if (sum !== 32_000_000 || sum <= 25_000_000) throw Error("Wrong example");
const pages = [0, 100, 200, 300];
const confirmed = new Set([0, 100]);
const toReconcile = pages.filter(page => !confirmed.has(page));
if (JSON.stringify(toReconcile) !== "[200,300]") throw Error("Bad resume set");
```

The offsets in the fixture are fictional. The last two still need destination verification; this static check neither starts a run nor proves they were never written.
