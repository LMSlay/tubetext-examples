# Is text in a YouTube thumbnail actually in the video?

A cover is useful for cataloging. It is not evidence that the video shows the same text, mentions it aloud, or shows it at 00:00. YouTube provides thumbnail images as metadata and lets creators supply a custom image. Its video API documents the custom-thumbnail flag as owner-only; a public response without that flag is not proof that a cover was generated from the video.

## Keep three different observations

1. **Cover:** store the thumbnail URL and any text read from that image as `thumbnail_text`. Do not attach a playback timestamp.
2. **On-screen:** seek to an actual frame in the public or authorized video. Record the video ID, a playback time, and what is visible at that time. If you only sampled frames and missed it, record `not_verified`, not “never appears.”
3. **Spoken:** listen to the relevant interval or verify the caption against the audio. A visual-only title card does not belong in a spoken transcript.

**Static example, not a live run:** A cover says “40% OFF.” The player at 00:00 shows a title card with no discount, and at 00:12.4 the video shows “15% OFF.” Record 40% as cover copy and 15% as on-screen evidence at 00:12.4. Unless the speech was checked and matches, assign neither value to the spoken track. The presence of a high-resolution thumbnail does not change this decision.

Use [TubeText Video Breakdown AI](https://apify.com/tubetext/video-breakdown-ai) when you need candidate scenes or visual text from an authorized video, then verify important claims against the actual frame. Use a transcript for spoken words rather than borrowing cover text as context. No Actor run was used in this example.

Official references: [YouTube thumbnail fields and variants](https://developers.google.com/youtube/data/reference/rest/v3/thumbnails), [custom thumbnail upload](https://developers.google.com/youtube/data/reference/rest/v3/thumbnails/set), and [video resource fields](https://developers.google.com/youtube/data/reference/rest/v3/videos#contentDetails.hasCustomThumbnail).
