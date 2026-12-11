# Bind a transcription estimate to the batch the user approved

A cost estimate means little if the batch changes between review and start. Save the approved list of media versions and planned settings with the estimate. A retry with different audio, an AI fallback, or a higher limit is a new decision even if the job name is unchanged.

## Before starting

- Record the source ID and revision for each item, or a checksum for a file you control. For a URL without a reliable revision, record the uncertainty and recheck the source before reusing approval. A URL or filename alone does not prove the audio is unchanged.
- Record the Actor or provider, options such as fallback or OCR, the quoted pricing basis and the run ceiling. Show which processing is inside the ceiling and which external charges need their own budget. For Apify, [the Run Actor API](https://docs.apify.com/api/v2/actors-runs-post) documents `maxTotalChargeUsd` as a run query parameter; it isn't an input field or a cap on separate third-party invoices.
- Bind approval to that snapshot. On a timeout or uncertain start, [look for the original run before retrying](n8n-apify-timeout-before-retry.md). Save the run ID and output separately from the pricing estimate, then reconcile recorded charges when they're available.

## Synthetic scope checks

The approved example contains `A@r2` and `B@r5`, fallback off, and a $1.20 run ceiling. The ceiling is made up, not a product quote.

| What the run would use | Same approved scope? |
| --- | --- |
| A@r2, B@r5, fallback off, same ceiling | Yes; still check for an existing run |
| A replaced with A@r3 at the same URL | No; review the updated source |
| Same files, fallback was turned on | No; review the new processing and cost |
| Same files, ceiling raised to $1.30 | No; obtain approval for the new ceiling |

Keep **estimated**, **approved limit**, **delivered items**, and **recorded charges** as separate values. A run ID isn't proof of usable output, an estimate isn't a bill, and a missing billing record shouldn't be converted to zero.

This is a synthetic review pattern, not a live workflow or pricing guarantee.
