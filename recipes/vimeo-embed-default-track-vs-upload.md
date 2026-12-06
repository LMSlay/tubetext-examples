# Vimeo embed starts without captions even though you uploaded them

I maintain TubeText. These are illustrative embed URLs, not tested Vimeo videos.

First open **CC** on the actual embedded player. If your track can be selected and plays correctly, uploading it again won't fix that it starts off. Check the embed's default selection separately.

1. **Track unavailable in CC:** Open the authorized video's settings. Confirm you uploaded an SRT or WebVTT, set its language and type, and activated it. Then reopen the player and try selecting it manually. [Vimeo upload instructions](https://help.vimeo.com/hc/en-us/articles/21956884955537-How-to-add-captions-or-subtitles-to-my-video/).
2. **Track present, but off at startup:** On a site where you control the Vimeo iframe, append Vimeo's `texttrack` parameter to its player URL. Match a track actually present on that video. A requested language that hasn't been uploaded can be ignored. [Vimeo embed instructions](https://help.vimeo.com/hc/en-us/articles/12426275503377-Enable-captions-and-subtitles-in-embeds-by-default).
3. **Different viewing surface:** Check the finished web page in a fresh session. Vimeo documents this default for the embed code, not for ordinary vimeo.com watch pages or apps that don't let you specify the embed code. Viewers can still switch tracks or turn them off.

| Actual situation | Illustrative iframe `src` portion |
| --- | --- |
| An activated English caption track, no existing query | `/video/VIDEO_ID?texttrack=en.captions` |
| A video with the documented English auto-caption track and an existing privacy hash | `/video/VIDEO_ID?h=EXISTING_HASH&texttrack=en-x-autogen` |

Keep the existing hash if your authorized embed needs it. Don't publish a private video's embed URL or copy someone else's hash. If the selected track shows at the wrong times, that's a timing problem, not a default setting.

If the right file already exists, reuse it. [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) can export SRT for supported source audio, but it doesn't activate a track on Vimeo or change an embed. For the separate file-retrieval question, see [Vimeo transcript view vs subtitle download](vimeo-transcript-view-vs-download.md).
