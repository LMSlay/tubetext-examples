# Check what a hosted WebVTT track actually returns

A subtitle file can work on your computer and disappear in a web player. Before editing the cues or rerunning transcription, check whether the player actually receives the file.

1. Open the browser's Network panel, select the subtitle track and inspect the request for the exact track URL. If there is no request, start by checking the player's selected track and configured URL.
2. Check the final status, response headers and body. An HTTP 200 is not enough: a missing-file route can return your site's HTML shell with status 200. A WebVTT file should be UTF-8 and served as `text/vtt`, with a `WEBVTT` header after an optional UTF-8 BOM. See [W3C WebVTT file structure](https://www.w3.org/TR/webvtt1/#webvtt-file-structure).
3. If the browser shows a cross-origin rejection or the URL needs access, fix the authorized hosting/configuration. A public test URL or direct navigation may behave differently from the embedded player's request. Do not make private captions public just to get the track working.
4. If the player is receiving the correct bytes, play at a time when a cue should appear and check both the track selection and that the media matches the caption version. Only then investigate individual cue timings or transcript generation.

## Example (fictional)

| Final status | Response type | Starts with | What to check |
| --- | --- | --- | --- |
| 200 | `text/html` | `<!doctype html>` | URL/path and whether the site routed it to a page |
| 200 | `text/vtt` | `WEBVTT` | Check the selected track and an expected cue time |

The second response is a plausible subtitle file, not proof that every cue matches the video. Keep the original export and test delivery separately.

[TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/input-schema) documents optional WebVTT for supported inputs; generating a file does not configure the host or player. Related: [attach separate subtitle languages](webvtt-separate-language-tracks.md). This is a static troubleshooting example, not a browser playback or Actor run.
