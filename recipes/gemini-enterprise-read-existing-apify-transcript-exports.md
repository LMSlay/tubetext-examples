# Read an existing Apify Reels transcript in Gemini Enterprise without starting another run

You have an Apify run ID from a completed batch and want to review one existing Instagram Reel transcript or locate its SRT. Read that run's output rather than asking Gemini to transcribe the Reel again. This is a static recipe for administrators and reviewers who already have an approved Apify connection. It does not set up Gemini, grant access, or run an Actor.

## 1. Check the connection before asking a question

Google lists Apify under [Gemini Enterprise connectors](https://docs.cloud.google.com/gemini-enterprise/client/enterprise/connectors). The [Apify data store](https://docs.cloud.google.com/gemini/enterprise/docs/connectors/apify) is in public preview and is available in the global, U.S. and EU locations. This is not the personal Google AI Ultra subscription. [Setup](https://docs.cloud.google.com/gemini/enterprise/docs/connectors/apify/set-up-data-store) requires a billing-enabled Cloud project, appropriate admin permissions and Google-managed OAuth with Apify. Existing account permissions still apply. This recipe doesn't assume the connector or data reads are free.

An administrator should check the data store's enabled actions and leave **Call Actor** and **Abort Actor run** disabled for this review workflow. Use [Manage actions](https://docs.cloud.google.com/gemini/enterprise/docs/connectors/manage-actions) to check or change those settings. A prompt is not an access control. If you can't confirm the settings, open the exact run in Apify instead of trying a live connector call.

## 2. Match the saved run and dataset

1. Get the expected Actor identity by full name: [`tubetext/instagram-reels-transcript`](https://apify.com/tubetext/instagram-reels-transcript). Use the Actor ID to verify the record if the displayed run metadata uses IDs rather than names.
2. Use **Get Actor run** with the known Run ID. Check that the returned ID and Actor match. For this recipe, stop unless the status is `SUCCEEDED`. If the ID is missing, don't substitute the latest run.
3. Read **Get dataset items** only for that run's `defaultDatasetId`. Check the specific Reel URL or ID. If only a subset of rows is visible, don't assume a missing Reel wasn't processed. Open the [exact run's dataset](https://docs.apify.com/api/v2/actor-run-dataset-items-get) in Apify and inspect the remaining pages or export.
4. Check the actual fields in the [output schema](https://apify.com/tubetext/instagram-reels-transcript/output-schema). A speech transcript and an SRT are different deliverables. A budget/status row or an error is not a subtitle. Optional `onScreenText` is text detected in the video image, not spoken dialogue. If SRT is missing, report that instead of inventing timing or starting a replacement run.

## 3. Ask for a small, verifiable result

Use a fresh session with only the appropriate source enabled and replace the bracketed examples. Don't put tokens, unrelated private data, or unpublished customer material in the prompt. [Google's data handling notes](https://docs.cloud.google.com/gemini/enterprise/docs/connectors/apify/set-up-data-store#data-handling-and-query-execution) explain that federated queries may be sent to multiple active sources and rewritten with conversation history.

> Read the existing Apify run [RUN_ID] for tubetext/instagram-reels-transcript and inspect only the matching Reel [PUBLIC_REEL_URL] in that run's default dataset. Do not start or abort any run. Return the exact Run ID, dataset ID, and whether the row contains spoken transcript and SRT. If the run, dataset, or row can't be verified, say what is missing and stop. Don't quote the transcript.

## What was checked

Nine fictional cases checked the decision rules offline: missing Run ID, wrong Actor, running status, failed status, wrong dataset, status-only output, on-screen text without speech, transcript without SRT, and a valid transcript with SRT. No Google account, OAuth flow, live connector query, or Apify run was used. Verify connector behavior and permissions in your own approved environment before relying on it.
