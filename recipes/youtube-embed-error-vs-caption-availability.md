# Check what a YouTube embed error says before retrying a transcript

YouTube playback in an embedded player and transcript retrieval are separate checks. Save the exact player error and video ID before rerunning a transcript workflow.

[YouTube's IFrame Player API](https://developers.google.com/youtube/iframe_api_reference#onError) documents these errors:

| Player error | What to record | What it doesn't prove |
| --- | --- | --- |
| 101 or 150 | The owner does not allow this video in embedded players. Respect that setting; check an authorized source for the text or ask the owner. | Every copy of the text is unavailable |
| 153 | The request lacks the HTTP Referer header or equivalent client identification. Check the official integration requirements for your own app. | The owner disabled embedding, or there are no captions |
| 100 | The requested video is no longer available to the player; it may have been removed or marked private. Verify the intended source and stop if you lack access. | A caption search was completed |
| Playback works | The player opened the video. Verify caption availability, language and export authorization separately. | A transcript download succeeded |

In a workflow, keep video ID, surface, exact player status, caption status and caption language as separate fields. For example, `embedError: 153, transcriptStatus: not_checked` is a more useful record than “no captions.” Avoid infinite retries or using a downloader to bypass access or embedding restrictions.

If you already have an authorized, public video and need its caption text, [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast) is a separate workflow; its input alone does not resolve player errors or confer access. If you have a listed caption track but the export fails, see [caption listing vs download permission](youtube-caption-list-vs-download-permission.md). No live playback or Actor run was used here; the error cases are from the official reference.
