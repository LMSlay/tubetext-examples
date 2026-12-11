# Find the optional SRT field after Workato samples an Apify dataset

When an SRT field isn't available in Workato's mapping panel, check whether it's missing from the records or only from the inferred schema. [Apify's Workato connector](https://docs.apify.com/integrations/workato#dynamic-schema-detection) samples up to 25 items for its Get dataset items action. A field that first appears at item 26 can exist in the data without a corresponding mapping field.

1. Check the exact completed dataset, including later raw items. The [TubeText output schema](https://apify.com/tubetext/youtube-transcript-fast/output-schema) treats SRT as optional. If the original output lacks SRT, a mapping change cannot recreate it.
2. If the raw row has SRT, parse the existing dataset JSON with [Workato Parse JSON document](https://docs.workato.com/en/connectors/json-by-workato/parse-json-action). Use a sanitized, representative sample array with a successful item containing an SRT string to define the fields. Don't use customer content as the design sample.
3. Export only successful rows with a nonblank SRT. Report missing SRT separately from failed transcript rows. No new Actor run is needed just to correct the mapping.

## Offline counterexample

The 26 rows are fictional. This illustrates the consequence of the documented sample size, not a live Workato test or billing check.

```js
const rows = Array.from({ length: 25 }, (_, i) => ({
  videoId: "demo-" + i, status: "no_transcript"
}));
rows.push({
  videoId: "demo-25",
  status: "ok",
  transcript: "Sample speech.",
  srt: "1\n00:00:00,000 --> 00:00:01,000\nSample speech."
});
const sampledFields = new Set(rows.slice(0, 25).flatMap(Object.keys));
const fullFields = new Set(rows.flatMap(Object.keys));
const exports = rows.filter(row =>
  row.status === "ok" && typeof row.srt === "string" && row.srt.trim());
if (sampledFields.has("srt") || !fullFields.has("srt") || exports.length !== 1) {
  throw Error("Unexpected sample result");
}
```
