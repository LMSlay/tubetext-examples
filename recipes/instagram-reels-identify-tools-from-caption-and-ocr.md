# Identify a tool shown in a public Reel that has no link

A creator may name a tool in the post caption, pronounce it differently in the video, or show only part of its README on screen. Keep those clues separate before picking a product or repository.

## Collect the clues

Give [TubeText Instagram Reels Transcript](https://apify.com/tubetext/instagram-reels-transcript/input-schema) the public Reel URL. Inspect `caption` for the post text, `transcript` or `timestampedText` for what was said, and `onScreenText` for visible words when `includeOnScreenText` is enabled. Save the source Reel URL and raw clues. The [output schema](https://apify.com/tubetext/instagram-reels-transcript/output-schema) describes OCR as text lines, not verified frame timecodes. Open the Reel to check a reading before quoting it or assigning a time.

## Confirm the match

Search the exact name, then compare a distinctive phrase or command with the project's official documentation or repository README. Check who publishes the project and whether the documentation actually describes the feature shown. If two candidates still fit, keep both marked unresolved instead of choosing by stars or by name alone.

Fictional example: the caption says “ClipIndex,” the transcript hears “clip index,” and the video appears to show `clipindex build --chapters`. Two projects called ClipIndex are candidates. The public README matching the command and chapter feature is stronger evidence than a name match, provided the frame confirms the command. If the frame shows only “ClipIndex,” leave the project URL unconfirmed.

A missing speech transcript doesn't rule out a visible label. On-screen text is an optional separate billable event when text is found, including where no transcript event is billed. Check the [current Pricing tab](https://apify.com/tubetext/instagram-reels-transcript/pricing) before running. This example is fictional and was not run; the Actor extracts clues, not verified project identities.
