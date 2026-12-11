# Tell a Power Automate wait from a finished Apify transcript run

If Power Automate returns control while your transcript Actor is still running, the first rows in the dataset may look usable. Wait for the Actor's final status before handing those rows downstream as the complete batch.

[Apify's Power Automate integration guide](https://docs.apify.com/integrations/power-automate#handle-long-running-scrapes) documents a 60-second maximum for **Wait for Finish**. A longer run can continue after the action returns. In an existing flow, keep the returned run ID and use it to check status rather than starting the same work again. If you use the [Actor run finished trigger](https://learn.microsoft.com/en-us/connectors/apify/), inspect the event's status and run identity before reading its dataset; a finished event can represent failure too.

| What your existing flow observes | What to do |
| --- | --- |
| Run is `RUNNING`; five rows already exist | Mark the batch pending. If you show the rows, label them partial. |
| Wait expired and the current status is unknown | Check the original run before deciding whether it failed or needs retrying. |
| Run is `SUCCEEDED` and has output rows | Read that run's `defaultDatasetId`. Check all pages and compare usable transcripts with your requested list. |
| Run is `SUCCEEDED` and the dataset read succeeds with zero rows | Record a verified empty result; compare it to the inputs before accepting it. |
| Run is `FAILED`, `TIMED-OUT` or `ABORTED` but some rows exist | Keep them as partial, not a successful whole batch. Report failure separately. |

A [separate Apify workflow report](https://github.com/rocketride-org/rocketride-server/issues/3860) illustrates a related risk: a wrapper can report success even when the underlying run status doesn't support that conclusion. It uses a different timeout from Power Automate.

This is an offline decision table for people who already use the connector. No flow, credential or webhook was created and no Actor was run. Power Automate plan charges and Actor metering are separate.
