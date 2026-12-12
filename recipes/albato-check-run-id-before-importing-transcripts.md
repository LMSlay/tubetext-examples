# Map the Run ID before importing Apify transcripts in Albato

The native Albato **Get dataset** action takes the Apify **Run ID**. A dataset ID copied from another integration or a “last run” result can send you to the wrong export. Keep this workflow read-only and identify the exact completed run.

This is a static example with fictional data. No Albato steps, Sheets writes or paid Actor runs were executed.

## Map the input from the right run

1. Use the intended Actor's **Finished Actor Run** trigger, as shown in the [Apify Albato integration guide](https://docs.apify.com/integrations/albato). Verify the run belongs to that Actor and finished successfully before treating it as an available result. For a known historical run, check that exact run separately instead of expecting a duplicate event.
2. Use the trigger's **Run ID** in **Get dataset**. A dataset ID is separate metadata that can help you reconcile what was read. For example, in a fictional event with `id: "fixture-run"` and `defaultDatasetId: "fixture-dataset"`, map `fixture-run`. Don't use **Find last Actor run**, and don't add a **Run Actor** or **Run task** action just to recover a missed import.
3. Inspect the returned result rows before delivery. A finished run, a non-empty dataset and a usable transcript are separate conditions. If importing into a sheet, preserve raw source identity and use an idempotent destination key instead of assuming the event is delivered once.

## Check the plan and the copied connection

[Albato's plan table](https://albato.com/pricing) lists two steps on Free at the time of writing. A trigger and **Get dataset** already use two steps; adding Sheets makes three, before optional filters or recovery actions. [Transaction accounting](https://albato.com/wiki/articles/what-are-transactions-and-how-do-i-count-them) distinguishes a step from a billable action. Check your actual fan-out and plan before running a real batch. Apify charges are separate.

[Automation link-sharing](https://albato.com/en/wiki/articles/how-to-share-an-automation-by-link) copies the workflow, not its app connections. Recipients need their own authorized connections. Review copied fields for private IDs, URLs and text, and test the mapping with a fictional event before pointing it at real data.

Ten local checks covered exact vs wrong ID type, latest-run substitution, failed run, wrong Actor, missing dataset, missing connection, missing run identity, and two- versus three-step counts. No live Albato, Apify, Sheets, or billing behavior was tested.
