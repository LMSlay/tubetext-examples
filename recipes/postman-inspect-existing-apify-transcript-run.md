# Check an existing Apify transcript run in Postman without starting it again

If a caller loses its connection after starting a run, a second start could start new billable work. If you already saved the original run ID, inspect that run first. This [Postman-importable collection](https://learning.postman.com/docs/getting-started/importing-and-exporting/importing-data) uses two GET requests only. It never starts an Actor.

```json
{
  "info": {
    "name": "TubeText examples: inspect one existing Apify run",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "auth": {
    "type": "bearer",
    "bearer": [
      {
        "key": "token",
        "value": "{{apifyToken}}",
        "type": "string"
      }
    ]
  },
  "item": [
    {
      "name": "1. Get the existing run",
      "request": {
        "method": "GET",
        "url": "https://api.apify.com/v2/actor-runs/{{runId}}"
      }
    },
    {
      "name": "2. Read one page of the existing dataset",
      "request": {
        "method": "GET",
        "url": "https://api.apify.com/v2/datasets/{{datasetId}}/items?format=json&limit=5"
      }
    }
  ]
}
```

1. Import the JSON as raw text into a private workspace. Use an existing token that can read the run; keep the value local/private, and don't save it into the collection, an exported environment, the URL or a screenshot. Supply the original `runId`.
2. Send **Get the existing run** on its own. The [run endpoint](https://docs.apify.com/api/v2/actor-run-get) returns a `data` object. If the run is still running, don't treat an empty dataset as missing results. When it reaches a terminal state, copy that run's `data.defaultDatasetId` into your private `datasetId` variable. If the ID is missing or the endpoint rejects access, stop and check the run reference and account permissions rather than starting another run.
3. Send the second request only if the dataset is yours to inspect. [Dataset items](https://docs.apify.com/api/v2/dataset-items-get) returns a page of stored rows; five rows here is deliberately not an inventory of the entire job. A terminal run or a 2xx response doesn't say every input produced a transcript. Check output row outcomes against the input count and keep partial/failed results separate. See [stored item pagination](apify-transcript-dataset-pagination-vs-export-rows.md).

This example has no credentials, data, automation scripts or POST requests. The two request methods and URL placeholders can be checked offline. Postman import and API execution against a live account were not part of this example. Existing API/data access remains subject to the provider's terms and any applicable storage/API usage costs.
