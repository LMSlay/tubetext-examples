# Read saved subtitles without sending a full transcript into an AI chat

A dataset can contain just one video row and still be too large for a tool reply: one row may hold the full transcript, segment list and multiple subtitle formats. Use two reads of the **same completed dataset**: first a small status check, then the subtitle field you actually need. Do not start another Actor merely because the chat reply was truncated.

1. Read an authorized page from the original dataset with only `videoId,status`. Check the expected video and status. For multi-video datasets, page stored items (not cues) and retain the item’s offset. See [dataset pagination versus exported rows](apify-transcript-dataset-pagination-vs-export-rows.md).
2. For the matching item, project `videoId,status,srt` (or `vtt` if that is what the player needs). [TubeText's YouTube Transcript output schema](https://apify.com/tubetext/youtube-transcript-fast/output-schema) lists these fields; they are optional. [Apify's MCP reader](https://docs.apify.com/mcp#find-and-call-any-actor-on-demand) supports field filtering and pagination, but a single subtitle field can still be long.
3. If you need the whole file, read the selected fields directly through the [dataset REST API](https://docs.apify.com/api/v2/dataset-items-get) and keep the response outside the model conversation. Extract the actual subtitle string to a file; do not rename the JSON response to `.srt`. Give the model only the few cues used for the task.

For example, for one video at a known item offset, the authorized request is `GET /v2/datasets/<DATASET_ID>/items?offset=<ITEM_OFFSET>&limit=1&fields=videoId,status,srt`. Confirm the returned video ID before saving the file. Keep the credential in your client, never in a shared link or prompt. An item limit of one limits rows, not bytes.

If the subtitle field is absent, it may not have been requested when the Actor ran. If the existing item has usable timed segments, you may be able to format those locally, preserving the source clock; plain text alone is not enough to reconstruct exact cue timings. If a new run is necessary, review the [input options](https://apify.com/tubetext/youtube-transcript-fast/input-schema) and [pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing) first. An existing dataset read is not another transcription run, but [storage usage may still apply](https://docs.apify.com/actors/store#pricing-models).

This is a static walkthrough. No dataset, model context limit, token savings, or billing was tested.
