# Debug a DronaHQ transcript dashboard without logging the transcript

Use a fictional metadata response when you debug a dashboard for [TubeText YouTube transcripts](https://apify.com/tubetext/youtube-transcript-fast). A field hidden in a table can still be present in the network response.

## Preview is not a private data filter

[DronaHQ Preview logs](https://docs.dronahq.com/vibe-apps/console-and-network/) include connector requests and responses. A connected AI client can read the Preview run log through MCP. DronaHQ masks values under some credential-like field names and shortens long responses, but normal business data can still appear. Don't put real captions, private media URLs, source error messages, tokens, or Run and Dataset IDs in an AI-readable preview. A new or cleared view is not proof that nothing was seen or copied.

### Use a mock with just what the screen needs

```json
[
  {
    "status": "ok",
    "language": "en",
    "durationSeconds": 42,
    "wordCount": 98
  }
]
```

These numbers are invented. Treat the status as a fixture value, not a complete set of production statuses. Check the [Actor output schema](https://apify.com/tubetext/youtube-transcript-fast/output-schema) before applying those field names to a real export. Check that the screen reports "metadata shown" rather than "subtitle delivered." This example does not contain exportable SRT.

## For an authorized private deployment, restrict the data before it reaches Preview

1. Verify the existing Run ID, Actor and `defaultDatasetId` in your authorized operator environment outside the AI Preview. [Apify's run lookup](https://docs.apify.com/api/v2/actor-run-get) documents that a hard-to-guess Run ID can allow some run details to be read without a token. Don't share real run links or responses in demos.
2. Map the approved dataset to a fixed read operation such as `GET /v2/datasets/{VERIFIED_DATASET_ID}/items`. Don't accept a full URL from a widget or an AI prompt. Restrict the origin, exact endpoint and exact known dataset before making a request. Keep credentials in the approved credential store, not the query string. This is an application control, not something a prompt enforces.
3. In a [dataset read](https://docs.apify.com/storage/dataset#apify-api), select an explicit list such as `fields=status%2Clanguage%2CdurationSeconds%2CwordCount`. Apify's `fields` selects top-level fields, so leave nested objects and free-form text out entirely. Prefer serving only a sanitized, validated copy through your own approved backend if real identifiers or responses would otherwise appear in DronaHQ logs. Validate expected types and reject unexpected fields at that boundary. If you can't guarantee what reaches Preview, keep using the mock there.
4. A [saved GET operation](https://docs.dronahq.com/dronahq-mcp/connecting-data/#saved-operations) is not automatically harmless. Apify also has a [GET endpoint that starts an Actor](https://docs.apify.com/api/v2/actor-run-sync-get-dataset-items-get). That endpoint is outside this workflow. Never wire a new Actor start into preview, load, or error fallback.

DronaHQ says storing its Preview log doesn't consume a task. This is not a claim that connector calls, private storage, Apify or a new run are free.

## What was checked offline

Twelve fictional route checks covered an allowed projected read, missing or running source run, wrong dataset, Actor start by GET, POST, wrong origin, query credentials, duplicate projection, duplicate field name, a nested metadata field, and a missing projection. These checked local rules, not DronaHQ security, retention, or runtime behavior. No credentials, customer data, installed connector, or paid run were used.
