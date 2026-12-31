# Budget both branches of the n8n YouTube and TikTok transcript workflow

A mixed transcript workflow can start two independent billable Apify runs even when the user clicks the n8n manual trigger only once. Before a first test, establish the limits for each branch, rather than interpreting an HTTP timeout or a video count as a dollar limit.

## What the independent template currently does

The [YouTube and TikTok transcript template in awesome-n8n-templates](https://github.com/enescingoz/awesome-n8n-templates/blob/main/workflows/media/extract-youtube-and-tiktok-transcripts-to-clean-text-with-apify.json), merged in [PR #242](https://github.com/enescingoz/awesome-n8n-templates/pull/242) on December 30, 2026, groups input links by platform. Each nonempty group calls its own Actor with one batch. The observed JSON sends YouTube as `tubetext~youtube-transcript-fast` with AI fallback enabled, and TikTok as `tubetext~tiktok-transcript` with its default AI behavior. The synchronous dataset request contains `timeout=300` but no explicit run-price cap. This is a static inspection, not a measured failed or over-budget run.

The [Apify synchronous run API](https://docs.apify.com/api/v2/actor-run-sync-get-dataset-items-post) documents `maxTotalChargeUsd` separately from the timeout. The cap is per run, not per n8n workflow, and an HTTP 408 can occur when the synchronous response takes too long. Do not assume the Actor's work failed or start a second billable run automatically if the first response was lost.

## First delivery: one captioned video, not a channel or playlist

Use authorized, individually selected public videos with existing captions that you have independently confirmed; this minimizes surprise and does not require generating new speech recognition. In a copy of the workflow:

- Start with one YouTube link only. In the input to that branch, explicitly set `aiFallback: false`. For later playlist or channel tests, the [input schema](https://apify.com/tubetext/youtube-transcript-fast/input-schema) also provides `maxVideosPerSource` and a distinct AI-duration limit.
- Test the TikTok branch separately with a known captioned link, and explicitly set `aiTranscription: "off"` in its JSON input, as documented in the [TikTok input schema](https://apify.com/tubetext/tiktok-transcript/input-schema). Do not reuse the YouTube toggle name for TikTok. The default is `missing`, and its AI duration limit is different.
- Set a visible per-run price ceiling in each permitted request's query parameter, chosen from the current pricing and your own available budget. Do not enter account credentials into publicly shared workflows. If the platform rejects the cap or has insufficient funds, stop and inspect rather than silently remove it.

At the published Free-plan rates checked December 31, 2026, the YouTube Actor lists $0.0025 per delivered transcript and $0.00005 Actor Start; TikTok lists $0.0015 per delivered transcript and $0.0011 Actor Start. Each also lists $0.006 per started AI minute before plan discounts. One successful captioned video on each of two separate runs is therefore modeled at $0.00255 and $0.00260 respectively, or $0.00515 total in Actor events. These are price calculations, not actual bills or zero-cost promises; failure can still incur the applicable start fee. Consult the [YouTube pricing table](https://apify.com/tubetext/youtube-transcript-fast/pricing) and [TikTok pricing table](https://apify.com/tubetext/tiktok-transcript/pricing) for your plan and current amounts.

## Separate the combined budget from per-run limits

Example only: allocate a $0.03 maximum to the YouTube run and $0.02 to the TikTok run. If both capped requests are accepted and started exactly once, their sum of configured run ceilings is $0.05. That is not an all-inclusive bill for n8n or other services, and it is not a guarantee of delivering every requested transcript.

| Started calls | Sum of configured run ceilings |
|---|---:|
| One YouTube only | $0.03 |
| One TikTok only | $0.02 |
| One of each | $0.05 |
| Entire mixed run started twice | $0.10 |

A lost response from YouTube does not authorize another $0.03 charge. Before retrying, reconcile the exact known run ID and its dataset if available, and record run status and actual charges. If you do not have the necessary identity, pause automatic retries and resolve it through your own Apify run history. For production, an asynchronous start followed by stored run identity is preferable to inferring completion from an HTTP connection. Track both input and output video IDs, branch, source, status, actual charges and any skipped or missing rows. Review one delivered transcript before adding bulk URLs or consciously opting in to AI.

This text describes an optional first-run configuration on a copy, not a modified upstream template or a tested production workflow. No credentials, Actor invocation, network run, or payment was used to prepare it.
