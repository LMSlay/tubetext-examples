# Read a completed Apify transcript in Postman without starting another run

Use this when you already know the exact Run ID. If your original request timed out, check that run before submitting again. The examples below are fictional; no live run or collection import was used to produce this guide.

## Two manual requests

Create a private collection with no inherited authentication or scripts at the collection, folder, or request level. Disable automatic redirects. Read the sample first without sending requests. For an authorized lookup, use the Postman desktop app and set Bearer Token separately on each request from an existing credential in [Postman Local Vault](https://learning.postman.com/latest-v-12/docs/use/postman-vault/manage-vault-secrets), restricted to the Apify API domain. Keep it out of URLs and shared environments. Do not save real responses or customer IDs into public examples, and do not send credentials through a cloud runner or monitor.

| Order | Request | Verify before continuing |
|---|---|---|
| 1 | `GET https://api.apify.com/v2/actor-runs/{{runId}}` | Match `data.id` to the Run ID in your submission record and `data.actId` to your expected Actor ID. Require `data.status` = `SUCCEEDED` and a nonempty `data.defaultDatasetId`. |
| 2 | `GET https://api.apify.com/v2/actor-runs/{{runId}}/dataset/items` | Keep the same Run ID. Apify resolves that run's default dataset. Verify the JSON array contains the requested media and the documented transcript or subtitle field for your Actor. |

A fictional first response: `{"data":{"id":"RunDemo01","actId":"ActorDemo01","status":"SUCCEEDED","defaultDatasetId":"DatasetDemo01"}}`. Both requests use `RunDemo01`, not `DatasetDemo01`.

## When to stop

- **Ready or running:** check the same ID later. Even a nonempty dataset can be partial.
- **Failed, timed out, or aborted:** report the status; do not treat rows as a complete result.
- **Wrong Actor / Run ID, unauthorized, or missing:** stop and reconcile access or the original request. Do not use the latest run as a substitute.
- **Succeeded, but empty or missing the requested transcript:** report it explicitly. Check pagination when the dataset spans pages. A successful run does not guarantee subtitles for every input.

Do not use `run-sync` or `run-sync-get-dataset-items` here; documented GET variants can start work. The two requests above are for readback only.

References: [Apify Get Actor run](https://docs.apify.com/api/v2/actor-run-get), [Apify default dataset](https://docs.apify.com/api/v2/default-dataset), [Apify synchronous-start GET](https://docs.apify.com/api/v2/actor-run-sync-get-dataset-items-get), [TubeText YouTube Transcript API](https://apify.com/tubetext/youtube-transcript-fast/api).
