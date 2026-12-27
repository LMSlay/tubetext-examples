# Bring an existing authorized Reel inventory to a transcription-only workflow

If your team already maintains a permitted list of Reel links from another source, a new profile discovery job may duplicate work. Separate the inventory, transcription acceptance, and later analysis instead of treating a fresh collection as the only starting point.

## Select only unresolved work

Maintain a manifest of the Reel identity (confirmed shortcode or canonical link), source observation time, permitted-use scope, and requested output options. Keep the prior accepted transcript separately, including when it was delivered and whether billing and storage were reconciled. Do not put customer dataset IDs, private access links, or personal details in a shared manifest.

- Identical Reel and output scope with an accepted previous transcript: reuse that saved result if the use and retention terms permit it.
- Multiple entries for the same confirmed identity and scope: select one, not multiple.
- Newly discovered permitted Reel with known identity: eligible for a bounded transcription batch.
- Existing pending delivery: reconcile the earlier result and its event receipt before considering a rerun.
- Known retryable failure: inspect the cause and previous billing, then consider a bounded retry; do not retry indiscriminately.
- Permission or identity unresolved: hold outside the queue.

## Fictional inventory

The following eight rows are fictional local keys, not real accounts or URLs. The requested transcript scope is unchanged from an earlier accepted result where stated.

| Entry | Reel | Existing evidence | Decision |
| --- | --- | --- | --- |
| 1 | A | Prior accepted transcript | Reuse |
| 2 | B | Permitted, not processed | New batch |
| 3 | B | Same identity and options as row 2 | Duplicate |
| 4 | C | Prior delivery pending | Reconcile, not a fresh run |
| 5 | D | Prior failure explicitly retryable; receipt and cause still need review | Retry review |
| 6 | E | Rights not established | Hold |
| 7 | F | Identity ambiguous | Hold |
| 8 | G | Permitted, not processed | New batch |

Result: 8 input rows, 7 unique Reel identities; 2 new candidates (B, G), 1 reuse (A), 1 duplicate row (B), 1 pending delivery (C), 1 retry review (D), and 2 held (E, F). No actual charges or savings can be calculated from these counts alone.

## Connect to the existing TubeText input

The [Instagram Reels Transcript input schema](https://apify.com/tubetext/instagram-reels-transcript/input-schema) documents direct Reel links in `urls` and `datasetId` for links in an existing Actor dataset where read access is authorized. Use one method appropriate for your approved inventory. For dataset imports, inspect which entries belong in the batch before opting into access; `datasetSortBy` and `maxVideosFromDataset` control selection, so a cap or ranking can leave intended entries unprocessed. A profile date cutoff and profile-only skip options are not a durable external inventory ledger.

The documented `useCache` option reuses qualifying complete results from the same Actor for 24 hours with matching options. It is not a permanent cache for every upstream service. Its `forceRefresh` option bypasses reuse and processes the requested result under normal billing; unnecessary refreshes can defeat reuse. A cache hit can have zero result-event charges while other platform or run costs still apply. Keep the receipt and separate prior discovery spending, processing charges, and actually accepted deliveries.

In the [output schema](https://apify.com/tubetext/instagram-reels-transcript/output-schema), inspect `status`, `shortcode`, `url`, `transcript`, `cached`, `charged`, `deliveryId` and `deliveryComplete` where present. Missing optional values remain unknown. A pending delivery is not an accepted transcript. Validate that the returned identity and required fields match the manifest; do not treat a completed run as complete coverage.

Use the delivered text or optional screen text for appropriate content analysis. A comment count is not comment text, OCR is not a visual shot-by-shot analysis, and these fields cannot reliably infer a creator's actual follower demographics or purchase intent. For local analysis, use the authorized output after validating it rather than assuming the transcription service itself runs on your hardware.

This is an offline synthetic checklist and public schema mapping, not a live integration, cost trial, download service, or guarantee of savings. Respect content rights and platform rules; do not bypass restricted access. Consult the current [Actor pricing](https://apify.com/tubetext/instagram-reels-transcript/pricing) for each event and platform charges.
