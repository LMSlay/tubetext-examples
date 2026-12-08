# Debug a video timestamp link that opens at 0:00

A transcript timestamp can be accurate while the corresponding video link opens at 0:00. Before marking up Google Search key moments, open an actual deep link and check where playback starts.

## Choose what the markup should tell Google

| Goal | Markup | What to verify |
| --- | --- | --- |
| Name a few editorially chosen scenes | `Clip` in `VideoObject.hasPart` | Each label describes what is at that point. Each clip has a distinct starting second and a URL that opens the correct position. |
| Describe how the player accepts a timestamp | `SeekToAction` in `VideoObject.potentialAction` | Substitute a number into the template, then check that the opened page seeks to that second. Google must be able to fetch the video for this option. The template does not supply scene labels. |

For an owned YouTube upload, timestamps and labels in the YouTube description are another route. YouTube chapters have separate requirements. See [Google's video markup guide](https://developers.google.com/search/docs/appearance/structured-data/video) and [YouTube's chapters guidance](https://support.google.com/youtube/answer/9884579).

## Test the URL in a fresh player session

1. Pick two distinct points in the same published video revision, for example 42 and 85 seconds. Open each link directly rather than seeking from an already open player.
2. Compare the final URL and the player's position after it becomes ready. If the redirect drops the timestamp, fix the link or redirect. If the timestamp remains but the player still opens at zero, check the player's handling of that parameter. Either way, regenerating the transcript won't fix it.
3. Keep the source cue's exact offset for traceability. If your link format accepts whole seconds, choose and document how you round it, then verify the moment still lands on the intended scene.
4. Validate the markup separately. Google's [video indexing requirements](https://developers.google.com/search/docs/appearance/video) still apply. For these two markup options the video must run at least 30 seconds. A valid URL or valid markup does not prove indexing, display of key moments, or traffic.

## Offline example

This synthetic check compares the requested second, final URL, and a recorded player reading. It does not visit the example URLs or check Google indexing.

```python
from urllib.parse import parse_qs, urlparse

def result(second, final_url, playback_second):
    if parse_qs(urlparse(final_url).query).get("t") != [str(second)]:
        return "timestamp dropped or changed"
    if playback_second is None:
        return "player not verified"
    if abs(playback_second - second) > 1:
        return "player missed timestamp"
    return "seek verified"

url = "https://example.com/watch/demo"
assert result(42, url, 0) == "timestamp dropped or changed"
assert result(42, url + "?t=42", 0) == "player missed timestamp"
assert result(85, url + "?t=85", None) == "player not verified"
assert result(85, url + "?t=85", 85) == "seek verified"
```

The one-second tolerance is an example for the check, not a Google rule. If you cannot verify the seek, link to the whole video and label it accordingly rather than presenting it as a timestamped citation. A timestamp from [Video Breakdown AI](https://apify.com/tubetext/video-breakdown-ai) can help a reviewer find a candidate scene. Review the timing and write a meaningful label before using it on a page you control.
