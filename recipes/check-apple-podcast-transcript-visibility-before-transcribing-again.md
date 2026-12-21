# Check Apple Podcasts transcript visibility before transcribing again

An episode can play normally while its transcript is not visible. [Apple's transcript documentation](https://podcasters.apple.com/support/5316-transcripts-on-apple-podcasts) says transcripts are not displayed for explicit episodes when content restrictions are enabled. That is different from a missing transcript file.

1. Identify the exact episode and cut. Record the catalog link, episode identifier if available, duration and publication time. For a publisher-provided transcript, check the matching RSS item, not another edition of the episode.
2. Check display conditions. Record the episode's own explicit setting, the viewer's authorized content settings, app version, language, and whether the episode is distributed in the Apple Podcasts catalog. Apple says private RSS episodes outside the catalog do not display transcripts in its app. Don't change content controls to force a transcript to appear. If you can't make an authorized comparison, leave the cause unconfirmed.
3. If you manage the show, read the episode transcript setting and any processing or quality notices in Apple Podcasts Connect. For a new episode, allow for Apple's processing time. If using a publisher file, check the displayed attribution and the correctly scoped transcript tag. Audio already playing isn't proof the transcript has finished processing.
4. Separate **hidden in this viewer context**, **processing**, **unsupported**, **not checked**, and **file absent**. A file that exists but isn't displayed should not automatically trigger a fresh transcription order.

**Fictional check:** A publisher finds the correct episode transcript in Connect. A content-restricted listener can't see it. This is consistent with Apple's explicit-episode display rule; it is not evidence that transcription failed. Correct metadata only if the current label is genuinely wrong.

[TubeText Podcast Transcript](https://apify.com/tubetext/any-video-podcast-transcript) is a separate export option for supported sources you may use. It can't change Apple Podcasts' viewer settings or verify private Connect status. This checklist is not an Actor run or an Apple account change.
