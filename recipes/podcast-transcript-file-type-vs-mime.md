# Check what a podcast transcript URL actually serves

A transcript URL ending in `.vtt` can still lead to an HTML page, an expired link, or an old file on a CDN. Before regenerating your transcript, check the feed tag, the final response after redirects and the file itself.

| Layer | What to verify for a WebVTT transcript |
| --- | --- |
| RSS item | The correct episode points to the intended URL and declares `type="text/vtt"` on its `podcast:transcript` tag. See the [Podcast Namespace example](https://github.com/Podcastindex-org/podcast-namespace/blob/main/example.xml). |
| Download | A signed-out request succeeds at the final URL, without a sign-in page. A WebVTT file should be served as `text/vtt`. |
| File | The UTF-8 body begins with the WebVTT header and contains timed cues for this version of the audio. [W3C documents the format](https://www.w3.org/TR/webvtt1/). |

For a feed you own, inspect a small known public transcript using a browser's Network tab or a signed-out HTTP client. If the RSS says `text/vtt` but the final response is an HTML login page, fix the file link or hosting configuration before retranscribing. If the right cues are served under the wrong type, fix the hosting metadata and recheck. A clean response is only one checkpoint: Apple's [transcript guidance](https://podcasters.apple.com/support/5316-transcripts-on-apple-podcasts) also requires a supported transcript format and the proper episode setting. Test the intended player after the feed refreshes.

For a public episode you are authorized to process, [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) can help create a replacement when the original timed file is genuinely missing or wrong. It cannot repair the RSS tag or response headers. This is a diagnostic checklist, not a test of a live feed or an Actor run.
