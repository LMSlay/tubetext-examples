# Import completed Reels transcripts in Make without starting another run

Use Make to read the dataset of a finished TubeText run and write its results to Sheets. Keep this import scenario separate from anything that starts an Actor. Replaying an import should not pay to transcribe the same Reel again.

This is a static walkthrough with fictional data. No Make scenario, Google Sheet or Apify run was executed.

## Wire the existing-result path

1. In the [Apify app for Make](https://apps.make.com/apify), use **Watch Actor Runs** for the intended Reels Actor. A finish event is not proof of success. Verify the exact Actor and run status, and route failures to a separate run-level status rather than importing them as a successful batch. For a past run, use its known ID and read it directly instead of expecting a new event.
2. Map the dataset ID from that exact run into **Get Dataset Items**, as in [Apify's asynchronous Make example](https://docs.apify.com/integrations/make#asynchronous-run-using-the-trigger-module). Use raw Limit and Offset pages in stable order. Keep the source position before you filter. Do not substitute “last run” or add a run-start module to the import.
3. In the [Reels output schema](https://apify.com/tubetext/instagram-reels-transcript/output-schema), keep Reel identity, returned language, status and usable transcript. Record no-speech and budget-stop rows as distinct states. A blank transcript is not a usable result; a completed run can still contain these other outcomes. Keep total rows, usable transcripts and attention rows separate.

## Make a replay safe

Use a row key scoped to an immutable import snapshot: run ID, dataset ID and raw row position (with the original offset for every page). Keep the Reel shortcode as a lookup column, not the only uniqueness key. A duplicate key with identical material fields is a no-op; changed content for the same frozen source is a conflict to investigate.

A Sheets search followed by add is not an atomic uniqueness check: two executions can both see an absent row. Serialize writers to a given destination or use a store with a unique key or conditional write. If a Sheets write returned an ambiguous error, check the exact key and row before trying again. Preserve the original result even if a later operation fails.

Test with a fictional local payload. Make credits, Sheets access and Apify usage are separate, and a copied scenario must configure its own connections. Do not include real credentials, IDs or customer transcripts in a public example.

Ten offline checks covered wrong run state, wrong dataset, unknown status, blank success, success, duplicate replay, conflicting payload, no speech, budget stop, and final unique row count. These check the import rules, not live delivery, billing or Make template review.
