# Join YouTube search results to transcript candidates by video ID

A successful search is a list of leads. It can contain channels and playlists as well as videos. Before queuing transcripts, identify the videos, attach metadata by ID, and mark anything the metadata lookup did not return.

[YouTube's search resource](https://developers.google.com/youtube/data/reference/rest/v3/search) describes the kind and resource ID in each hit. If your search should only return video hits, request `type=video` as documented by [search.list](https://developers.google.com/youtube/data/reference/rest/v3/search/list). For a mixed result, read `id.kind`; the top-level kind identifies the search result, not the video.

## Keep three stages in your export

1. **Discovery:** Save the query, rank, kind and source ID. Deduplicate chosen video IDs while preserving the rank of the first occurrence. A channel or playlist is a separate input scope; do not silently expand it during a video-only search.
2. **Metadata:** [videos.list](https://developers.google.com/youtube/data/reference/rest/v3/videos/list) accepts up to 50 IDs per request and may omit invalid or inaccessible IDs. Join by ID. Never zip the results to the input list by position. If an expected ID was omitted, record that metadata was not returned without assuming why.
3. **Transcript:** Decide which verified videos meet your policy (for example, duration), then attempt a transcript. Video metadata does not establish usable captions, matched language, or successful delivery. Retain lookup outcomes separately.

## Offline fixture

The short IDs and durations below are fictional; no search or transcript service is contacted.

```python
def candidates(hits, metadata):
    keyed = {row["id"]: row for row in metadata}
    seen = set()
    output = []
    for hit in hits:
        ref = hit["id"]
        if ref["kind"] != "youtube#video":
            continue
        video_id = ref["videoId"]
        if video_id in seen:
            continue
        seen.add(video_id)
        row = keyed.get(video_id)
        output.append((video_id, row["seconds"] if row else None))
    return output

video = lambda token: {"id": {"kind": "youtube#video", "videoId": token}}
hits = [video("a"), video("b"), video("a"),
        {"id": {"kind": "youtube#playlist", "playlistId": "p"}}, video("c")]
assert candidates(hits, [{"id": "c", "seconds": 9}, {"id": "a", "seconds": 40}]) == [
    ("a", 40), ("b", None), ("c", 9),
]
```

With a stable watch link in hand, [TubeText's YouTube Transcript Scraper](https://apify.com/tubetext/youtube-transcript-fast) is one option for the separate transcript step. The example doesn't establish any caption coverage, charge or run result.
