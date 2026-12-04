# YouTube captions.update returns 403 when you try to replace an automatic caption track

If you can edit the video but uploading a corrected SRT to the same caption ID keeps returning `403 forbidden`, inspect that ID before retrying. The YouTube Data API does not accept a replacement file for a track whose type is `ASR` (automatic speech recognition).

## Check the operation and track, not just the language

1. For a video you manage, list caption tracks with your existing authorized account. Match the failed update's `id` exactly and record `snippet.videoId`, `snippet.language`, and `snippet.trackKind`. An English regular track and an English automatic track can have different IDs. The list contains metadata, not the caption text.
2. If the update uploaded a file to an `ASR` ID, stop retrying that target. In Studio use **Duplicate and edit**, which creates a new track for your corrections. If Studio offers to overwrite an existing draft, preserve any other editor's work before continuing. For a completed timed file, use Studio's upload option for the intended language after checking whether that language already has a human-edited track.
3. If the failed ID is an existing regular track, the ASR restriction doesn't explain the failure. Check edit permissions, authorized account and scope, and the exact request, rather than deleting or recreating the track. `trackKind` is read-only; changing a JSON label doesn't turn an ASR track into a regular track.
4. After an authorized correction, re-list tracks and record the actual corrected ID. Check that the expected track is serving and isn't a draft, then spot-check the corrected time in ordinary playback. A successful upload alone does not prove that viewers see the correction.

| Fictional update target | Metadata found | What to do |
| --- | --- | --- |
| `auto-A` | English, `ASR` | Don't re-upload to that ID. Use a separate corrected track. |
| `edited-B` | English, `standard` | Don't switch to `auto-A` just because both are English. Investigate why the regular-track operation failed. |
| No matching ID visible | No track metadata established | Recheck the video, account and requested ID; don't assume the video has no captions. |

A `403` from **downloading** is a separate issue; see [download permission versus missing subtitles](youtube-caption-api-permission-vs-missing.md). If the job ends with an external reading copy of authorized public captions, [TubeText YouTube Transcript](https://apify.com/tubetext/youtube-transcript-fast) is a separate export workflow, not a Studio editor or a way to change a YouTube track. Verify the corrected cue in public playback before refreshing that copy.

Static example only. No caption file was uploaded, and no API mutation or Actor was run.

Sources: [YouTube caption update rules](https://developers.google.com/youtube/data/reference/rest/v3/captions/update) · [Caption resource fields](https://developers.google.com/youtube/data/reference/rest/v3/captions) · [Studio caption editing](https://support.google.com/youtube/answer/2734705) · [Studio timed-file upload](https://support.google.com/youtube/answer/2734796).
