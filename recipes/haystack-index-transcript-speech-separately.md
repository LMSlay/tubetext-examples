# Index transcript speech separately in Haystack

If users ask “what did the speaker say?”, the video title should not be returned as something spoken. Keep the transcript in the document body and use the video ID, language and transcript origin as metadata.

1. For an earlier TubeText run, use its exact dataset ID with [`ApifyDatasetLoader`](https://docs.apify.com/integrations/haystack#load-data-from-tasks-and-datasets). This loads an existing dataset rather than starting another Actor run. Keep failed or empty rows in a separate QA report.
2. Map valid rows before embedding. The [Apify integration](https://github.com/apify/apify-haystack) can map a generic item to a document containing full JSON; don't embed that JSON unchanged for speech-only retrieval. The [TubeText output schema](https://apify.com/tubetext/youtube-transcript-fast/output-schema) describes the fields used below.
3. Pass accepted results to `haystack.Document(**doc)` before writing to your document store. If you index chunks, carry through the original start/end values only where the source provides them. Keep title search separate if you still want users to find videos by name; avoid including title or error text in the embedding input for speech-only retrieval.

## Offline example

This uses fictional rows, no network, no API token, no embedding model and no Actor run. The example expects a current export with explicit `status`; for older rows, normalize the schema before indexing rather than treating missing status as success.

```python
def transcript_document(row):
    text = row.get("transcript")
    if row.get("status") != "ok" or not isinstance(text, str) or not text.strip():
        return None
    return {
        "content": text.strip(),
        "meta": {
            key: row[key]
            for key in ("videoId", "language", "source")
            if row.get(key) is not None
        },
    }

rows = [
    {"status": "ok", "videoId": "example-01", "language": "en",
     "title": "Quarterly planning", "transcript": "Move the review to Friday."},
    {"status": "no_transcript", "videoId": "example-02"},
    {"status": "ok", "videoId": "example-03", "transcript": " "},
    {"status": "error", "transcript": "provider error"},
]
docs = [doc for row in rows if (doc := transcript_document(row)) is not None]
assert len(docs) == 1
assert "Quarterly planning" not in docs[0]["content"]
assert docs[0]["meta"]["videoId"] == "example-01"
```

A speech-only check should find “Move the review to Friday” in the single accepted document and should not treat “Quarterly planning” as spoken. This verifies mapping, not production retrieval accuracy. Loading data and generating embeddings in a real pipeline can have separate costs.
