# Read all usable transcripts in Node-RED, even when a page has none

Start with a completed Apify run and its exact dataset ID. If the first page contains only errors and blank transcripts, it can still be followed by a page with usable results. You don't need to start another Actor run to find them.

1. Use a Node-RED HTTP Request node to [read the existing dataset](https://docs.apify.com/api/v2/dataset-items-get), with explicit offset and limit and no server-side skip/clean/unwind options for this simple example. Keep the fixed API origin and token in runtime configuration. Build a fresh request with only needed headers each time; the [node replaces `msg.headers` with response headers](https://github.com/node-red/node-red/blob/main/packages/node_modules/@node-red/nodes/core/network/21-httprequest.js#L643-L654). Don't forward those headers or debug-log a full message containing secrets.
2. Require a successful HTTP response and the expected JSON array. Check pagination metadata against the request and advance by the raw row count for these unfiltered pages, not the accepted count. Stop at the reported total; zero raw rows before that total or a failed response means an incomplete scan. A missing dataset or auth error isn't an empty success.
3. Filter locally using the [TubeText YouTube result schema](https://apify.com/tubetext/youtube-transcript-fast/output-schema). Save only `status: "ok"` with nonblank `transcript`; keep skipped outcomes separate. Avoid staging tens of thousands of rows in one message.

## Offline example
The completed fixture has 3 raw rows. Offset 0 has two rows but zero usable transcripts; offset 2 has the only usable one. This checks local counting, not a live Node-RED flow or an API call.

```js
const pages = new Map([
  [0, [{ status: "error" }, { status: "ok", transcript: " " }]],
  [2, [{ status: "ok", transcript: "Check the last page." }]],
]);
function readFixture() {
  const accepted = [];
  const total = 3;
  for (let offset = 0; offset < total;) {
    const raw = pages.get(offset);
    if (!raw || raw.length === 0) throw Error("Incomplete scan");
    accepted.push(...raw.filter(row =>
      row.status === "ok" &&
      typeof row.transcript === "string" && row.transcript.trim()));
    offset += raw.length;
  }
  return accepted;
}
const accepted = readFixture();
if (accepted.length !== 1 || accepted[0].transcript !== "Check the last page.") {
  throw Error("Missed a usable row");
}
```
