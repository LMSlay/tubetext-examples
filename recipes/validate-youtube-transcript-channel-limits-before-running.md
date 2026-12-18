# Validate YouTube channel limits before starting a transcript run

A box labeled “maximum videos” should not turn `-1` into a near-full channel scan. Check the request before listing videos or starting a transcript job. An empty, fractional, or invalid value should never silently become a large batch.

## Decide what each value means

| Input to your app | What your app should do |
| --- | --- |
| `-1`, `2.5`, `5001` | Reject before making an API call. |
| `0` | If your app uses zero to mean “skip,” return locally. Don't forward zero to the Actor. |
| Blank | Use an intentional app default and show it before starting. |
| `1` to `5000` | A valid integer for `maxVideosPerSource`; your app can set a lower operational limit. |

The [TubeText YouTube Transcript Fast OpenAPI](https://apify.com/tubetext/youtube-transcript-fast/api/openapi) describes `maxVideosPerSource` as an integer in that range, with default 50. It limits expansion **per source**, not the whole run. Two channels with a limit of 2 can yield up to 4 candidates before deduplication. If your user asked for just 2 across both, enumerate and select up to 2 unique video URLs first, then pass only those URLs. Show discovery errors separately from a verified empty channel.

## Example: a safer preflight in JavaScript

```js
function channelLimit(raw) {
  if (raw == null || (typeof raw === "string" && raw.trim() === "")) return 5;
  const n = typeof raw === "number" ? raw
    : typeof raw === "string" && /^\d+$/.test(raw.trim())
      ? Number(raw.trim()) : NaN;
  if (!Number.isInteger(n) || n < 0 || n > 5000) {
    throw new Error("Enter a whole number from 0 to 5000.");
  }
  return n; // 0 means skip; do not send it to the Actor.
}
```

Run this check before sending the request. An application default of 5 here is not the Actor default. For a small first pass, show the selected channels and the estimated maximum candidate count, choose newest-first if appropriate, and disable `aiFallback` if you only want existing captions. A video count isn't a dollar cap: price and optional processing still matter. See [current Actor pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing) before submitting.

The motivating edge case was reported in [CrewAI #10928](https://github.com/crewAIInc/crewAI/issues/10928): passing `-1` returned 4 of 5 channel videos because of slicing. That report is about CrewAI, not a confirmed TubeText bug. The examples above are local input checks; they don't execute an Actor or verify upstream runtime behavior.
