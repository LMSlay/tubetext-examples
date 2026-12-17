# Start one TubeText video run with a cost limit

Pick one example. Use one short direct link to a public video you are authorized to process. Set `APIFY_TOKEN` through your environment or secret manager. Replace the URL placeholder in the JSON; do not copy the token into the request URL, source code or logs.

### Instagram Reels Transcript
One short successful result plus one Actor Start on the Free tier: **$0.01005** before any other charged event. See [current pricing](https://apify.com/tubetext/instagram-reels-transcript/pricing#all-events).

```bash
curl --fail-with-body -sS -X POST \
  'https://api.apify.com/v2/actors/tubetext~instagram-reels-transcript/runs?maxTotalChargeUsd=0.02' \
  -H "Authorization: Bearer ${APIFY_TOKEN:?Set APIFY_TOKEN first}" \
  -H 'Content-Type: application/json' \
  --data '{"urls":["REPLACE_WITH_ONE_DIRECT_PUBLIC_REEL_URL"],"includeOnScreenText":false}'
```

### Video Breakdown AI
One short successful result plus one Actor Start on the Free tier: **$0.03005** before any other charged event. See [current pricing](https://apify.com/tubetext/video-breakdown-ai/pricing#all-events).

```bash
curl --fail-with-body -sS -X POST \
  'https://api.apify.com/v2/actors/tubetext~video-breakdown-ai/runs?maxTotalChargeUsd=0.05' \
  -H "Authorization: Bearer ${APIFY_TOKEN:?Set APIFY_TOKEN first}" \
  -H 'Content-Type: application/json' \
  --data '{"urls":["REPLACE_WITH_ONE_DIRECT_PUBLIC_VIDEO_URL"],"proxyMode":"datacenter"}'
```

These are totals calculated from the posted primary and start event rates, not receipts or guaranteed totals. Add-ons or other listed events can change charges: extra minutes, OCR, residential traffic, or failed downloads where applicable. Check the pricing for your tier.

[Apify’s Run Actor documentation](https://docs.apify.com/api/v2/actors-runs-post) defines `maxTotalChargeUsd` on the request URL as a run charge limit. The values above are illustrative, not a guarantee that a run will finish or a cap on the creator's provider costs.

Save the returned run ID, check its status, then read its `defaultDatasetId`. A successful start response does not mean a result was produced. If the start request times out, check recent runs before submitting again so you do not start it twice.

These are static examples; no live run or charge is represented. This page does not change Apify's generated SDK examples, copy button, pricing, or MCP tools.
