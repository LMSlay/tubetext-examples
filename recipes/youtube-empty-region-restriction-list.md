# An empty YouTube region list can mean blocked everywhere

If a video has captions but a viewer in one country cannot open it, don't label the captions as missing yet. Inspect the video's regional metadata separately from caption retrieval. This is a diagnostic for authorized use, not a way to bypass a restriction.

[YouTube's video resource](https://developers.google.com/youtube/v3/docs/videos#contentDetails.regionRestriction) distinguishes two lists in `contentDetails.regionRestriction`. Check whether the key **exists** before looking at its contents. An empty allow list excludes every country; an empty block list excludes none. Missing metadata does not prove worldwide playback.

| Synthetic metadata | For Canada (`CA`) |
|---|---|
| No `regionRestriction` object | No regional restriction reported |
| `{"allowed":[]}` | Blocked by region |
| `{"blocked":[]}` | Not blocked by region |
| `{"allowed":["US"]}` | Blocked by region |
| `{"blocked":["CA"]}` | Blocked by region |
| `{"allowed":["CA"]}` | Not blocked by region |

A minimal check for the documented response shape:

```python
def region_state(content_details, country):
    r = content_details.get("regionRestriction", {})
    if "allowed" in r:
        return "not blocked by region" if country in r["allowed"] else "blocked by region"
    if "blocked" in r:
        return "blocked by region" if country in r["blocked"] else "not blocked by region"
    return "no regional restriction reported"
```

Run this check on returned `contentDetails` from [`videos.list`](https://developers.google.com/youtube/v3/docs/videos/list) with that part requested. Keep an empty response or a failed request separate from a returned video with no regional metadata. For a caption export, record video availability, target caption language, and the actual retrieval result separately. A country not blocked by this check can still face other playback restrictions; `contentDetails.caption` doesn't identify a particular language or deliver the transcript.

If you need an export for accessible videos, [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast) is a separate retrieval option. Check the actual returned result before adding it to a batch. This guide verifies six synthetic metadata examples only; it does not test YouTube playback, call the Actor, or claim that the Actor exposes this regional field.
