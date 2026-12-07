# YouTube lists a caption track, but the download returns 403

A caption-track ID is an inventory record, not a subtitle file. Google documents different access rules for listing and downloading captions. Check which operation failed before changing export settings or regenerating the transcript.

| What you observed | What it means | What to try next |
| --- | --- | --- |
| `captions.list` returns HTTP 200 and one public English track | The response contains track metadata, not the words or timecodes | Save the track ID, language and status separately. Do not mark this as an exported transcript. |
| `captions.download` with that ID returns `403 forbidden` | That request does not have sufficient permissions to download the track | Have the channel owner export the file or use an already authorized integration with edit permission. Changing SRT to VTT does not fix access. |
| Listing a private or unlisted video without authorized caption access returns `404 videoNotFound` | Google documents this response for callers without access; it does not prove the source was deleted | Confirm the video and visibility with its owner. Do not change the video's visibility just to export the captions. |

**Fictional migration check:** An export inventory shows one serving track for video A. The API list call succeeds, but the download is forbidden. Record **1 track found / 0 files downloaded**, not “1 transcript backed up.” The owner then produces an SRT locally; after confirming its language and comparing one early and one late cue against the right cut, record **1 file verified**. An invited Studio Subtitle Editor role by itself is not authorization to use the owner's YouTube API.

For a public video whose available captions you are authorized to export, [TubeText's YouTube Transcript Scraper input](https://apify.com/tubetext/youtube-transcript-fast/input-schema) offers `includeSrt`. Check that the [output](https://apify.com/tubetext/youtube-transcript-fast/output-schema) actually contains a nonempty SRT before counting it. It does not grant access to private videos or unpublished drafts. This guide uses a static example; no credentials, video data or paid Actor run were used.

Sources: [YouTube captions.list](https://developers.google.com/youtube/data/reference/rest/v3/captions/list), [captions.download](https://developers.google.com/youtube/data/reference/rest/v3/captions/download), [YouTube API errors](https://developers.google.com/youtube/data/reference/rest/v3/errors), and [YouTube channel permissions](https://support.google.com/youtube/answer/9481328?hl=en).
