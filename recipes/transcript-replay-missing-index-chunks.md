# Replay missing index chunks without retranscribing the video

A transcript may have been created successfully even if only some chunks made it into your search index. Retrying from the video URL can repeat the transcription charge and still insert duplicates. Instead, identify the saved transcript revision and replay only the unwritten chunks.

## Keep a receipt at the handoff

Record the source video ID, language, transcript revision, and a reference to the existing completed output. For a fixed revision, save a manifest of expected chunks, their exact text/time intervals, and the chunking settings. Use an upsert key such as `videoId:language:transcriptRevision:chunkingVersion:index`; do not key on rounded timestamps alone. Version a changed chunking policy or corrected transcript rather than mixing two sets under one revision. Use an actual revision ID or hash of a canonical persisted output, not a mutable “latest” URL.

When an index update fails, compare the manifest with **committed** keys. A request timeout may still have written the row. If the sink is eventually consistent, query once it has settled or use an idempotent upsert deliberately. If an existing key has different content, reconcile it before replay rather than silently counting it as a match.

## Static check

| Original revision manifest | Destination readback | Action |
|---|---|---|
| r7/0, r7/1, r7/2 | r7/0 and r7/2 committed | Replay r7/1 from the saved output |
| r7/0, r7/1, r7/2 | r7/1 timed out but readback matches | Do not insert a second row |
| r8/0, r8/1 | Only r7 keys present | Import r8 separately; switch the active index only after r8 is complete |
| No persisted output | No matching revision on record | Inspect the original run/output first; retry transcription only if needed and approved |

[YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast/input-schema) documents optional timed chunks via `chunkWords`; inspect [its output schema](https://apify.com/tubetext/youtube-transcript-fast/output-schema). Replaying a retained result is the downstream application's job. A new Actor run may incur charges; the index or embeddings can have separate costs even when you don't retranscribe. All rows above are synthetic; no Actor, embedding service, or search index was run.
