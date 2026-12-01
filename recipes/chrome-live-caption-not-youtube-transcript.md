# Why Chrome shows captions when YouTube has no transcript

If captions appear in a floating Chrome bubble but YouTube has no **Show transcript** entry, you're probably seeing two different features. Chrome can caption the audio playing now; it doesn't add a caption track to the YouTube video.

| What you see | What you can use |
| --- | --- |
| A floating bubble, including with the YouTube CC button off | Chrome Live Caption. Use it to read along. Google says normal Live Caption is processed on your device and isn't stored. Live Translate is a separate setting that can send captions to Google for translation. |
| **Show transcript** in the YouTube video description | YouTube's own caption-backed view. Click a cue to seek. For your own upload, check **Subtitles** in YouTube Studio for the track and download it if available. |

[Chrome caption controls](https://support.google.com/chrome/answer/10538231?hl=en) · [YouTube transcript controls](https://support.google.com/youtube/answer/15930243?hl=en) · [YouTube Studio subtitle controls](https://support.google.com/youtube/answer/2734705?hl=en)

## A quick check before exporting

1. For the same video and playback language, look for a caption track in YouTube and a **Show transcript** entry in its description.
2. If the floating text disappears when you disable Chrome Live Caption in Accessibility settings, that text was browser-generated. It is not a YouTube transcript export, even if it matches the speech.
3. Need a file? Prefer an existing authorized track. If the track is missing and you have permission to process the audio, [TubeText's YouTube Transcript Scraper](https://apify.com/tubetext/youtube-transcript-fast) can extract supported existing captions or use its AI fallback when enabled. That fallback creates a new machine transcript; it doesn't export Chrome's text. Check names and timestamps against the original audio before reuse. Don't send private calls or local-only material to a hosted service.

This is a troubleshooting checklist, not a browser or Actor run. For a YouTube livestream whose **YouTube** captions differ from the replay, see the [replay transcript check](youtube-live-captions-vs-replay-transcript.md).
