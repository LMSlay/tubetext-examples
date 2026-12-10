# Verify video identity and coverage before accepting a hosted YouTube transcript

A hosted transcript can return readable text and still belong to a different upload or stop halfway through. Check source and coverage separately before displaying the result.

1. **Match the source.** Keep the expected YouTube video ID from the selected video. Compare it with the source video ID or canonical video URL that the provider explicitly associates with the transcript. A job ID, title match, or echo of the submitted URL alone does not establish provenance. Reject a mismatched ID; if the provider supplies no usable evidence, mark identity unverified.
2. **Wait for complete delivery.** For an asynchronous or paginated export, wait for the documented completion state and retrieve every page. Keep timestamps and segment order. An HTTP 200 or the first nonempty page is not enough.
3. **Check the spoken coverage.** Use video duration to choose checkpoints and compare cues with spoken passages near the beginning, middle, and end. Inspect unexplained gaps. A silent outro can be fine; a last cue near the end cannot prove the middle is covered. Spot checks improve confidence but do not prove that every line is present.

**Static example:** A transcript with the right ID and a last cue at 11:50 for a 12-minute video still fails if the speech at 06:00 is missing. A complete transcript with a different ID fails the source check even if the titles match.

YouTube documents the video `id` and `contentDetails.duration` in its [Video resource](https://developers.google.com/youtube/data/reference/rest/v3/videos) and the associated `snippet.videoId` in its [Caption resource](https://developers.google.com/youtube/data/reference/rest/v3/captions). Those are metadata references, not a promise that another transcript provider exposes equivalent fields or that every video's captions can be downloaded.
