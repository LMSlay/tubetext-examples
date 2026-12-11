# Stage existing Apify transcript results before an Airbyte full refresh

A second sync of the same dataset is not a second batch of transcripts. Airbyte's [Apify Dataset source](https://docs.airbyte.com/integrations/sources/apify-dataset) is read-only and supports full refresh, not incremental sync. Use the exact dataset ID from an existing completed Actor run and the `item_collection` stream. The dataset listing stream is not a substitute for finding that run's unnamed dataset, and the website crawler stream is for a different output shape.

## Put the snapshot in staging, not the archive

- Keep the producing dataset ID and sync ID with the snapshot. The source wraps each item under `data`; your warehouse may flatten it or store it as JSON. Inspect the actual shape before mapping. Hold rows with missing source identity or an unexpected shape.
- [Full Refresh Append](https://docs.airbyte.com/platform/using-airbyte/core-concepts/sync-modes/full-refresh-append) can append the same rows each time. [Full Refresh Overwrite](https://docs.airbyte.com/platform/using-airbyte/core-concepts/sync-modes/full-refresh-overwrite) replaces destination contents; use it only for a dedicated staging table if that fits your destination, never on the cross-run archive.
- Use a stable item identity from the export when available. Otherwise define an application key including the producer dataset, source item, language, track/source and output format, and reject collisions instead of assuming those fields are unique. Replays with the same key and content are skips; a different value under the same key needs review. Keep captured outputs from different datasets distinguishable. Merge into the archive only after verifying coverage and expected usable rows. For the [TubeText YouTube output](https://apify.com/tubetext/youtube-transcript-fast/output-schema), verify the requested transcript or optional SRT independently: a loaded row, error row, or empty SRT is not a valid subtitle.
- Never infer original dataset coverage from a deduplicated export alone. The connector can skip empty raw items; reconcile source metadata and any filtered or rejected rows before marking delivery complete.

| Fictional input | Expected result |
|---|---|
| Two identical items inside one sync | One archive item |
| Replay of the same dataset and content | No new transcript in the archive |
| Same video/language in a second dataset | Keep capture provenance |
| Non-object `data` | Hold for mapping review |
| Error row or empty transcript | Not usable text |
| Transcript present but requested SRT is absent | Text available; subtitle not delivered |
| Same application key with different content | Hold the conflict |
| Dataset identity missing | Can't safely archive |

[Airbyte Cloud usage](https://docs.airbyte.com/platform/cloud/managing-airbyte-cloud/manage-credits) can count rows again on each full refresh, even if your archive skips them. Review quota, schedules and [Apify dataset retention](https://docs.apify.com/storage/dataset) separately. These are offline examples: no warehouse connection, sync or paid transcription was run.
