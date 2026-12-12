# Prioritize a YouTube caption inventory before rerunning transcription

A report that flags a video as “not captioned” can be useful for triage. It does not tell you whether there is an approved caption file, an unpublished draft, an automatic track, or no usable text. Those cases should not all go into the same transcription queue.

The [University of Washington's caption inventory report](https://www.washington.edu/accessibility/academic-course-content-action-team/video-audio-report/) notes that unedited automatic captions can be counted as not captioned. Read your inventory's definition before using it to decide what to redo.

## Give each video and language a next action

| What you verified | Next action |
| --- | --- |
| A reviewed track plays for the intended audience, matches the edit, and is in the requested language | Keep it. Do not rerun speech recognition. |
| A reviewed file exists for that edit, but the track is not visible to viewers | Ask the authorized owner to check publishing or reattach the matching file. |
| The current track is automatic and not reviewed | Queue a review. Listen for names, technical terms, overlap and important omitted sounds before relying on it. |
| Captions are processing, or you cannot access the owner's version | Wait for processing or ask the owner to verify. Do not record “no captions” from that check alone. |
| No usable caption file exists for the requested edit and language | With permission, make a draft from an appropriate source and review it before publishing. |

Record the video ID, edit or version, target language, what a viewer can select, and how review was verified. One video may have a usable English track but still need Spanish captions. A translation is a separate task; rerunning English transcription won't supply a verified Spanish track.

## Use metadata to prioritize, then check playback

[YouTube's captions.list documentation](https://developers.google.com/youtube/data/reference/rest/v3/captions/list) describes which public caption track metadata can be listed with an API key. It does not return the caption text, and unavailable tracks may be omitted. [Downloading a caption track through the official API](https://developers.google.com/youtube/data/reference/rest/v3/captions/download) requires permission to edit the video. The [caption resource](https://developers.google.com/youtube/data/reference/rest/v3/captions) distinguishes automatic and standard track types; a standard track is not proof that a person reviewed it.

For a sample of each state, open the intended playback view and select the requested track. Check an identifiable spoken line near the beginning and end, and around a known edit. If the text matches a different cut, keep the old file and resolve the mismatch instead of marking it reviewed.

If an authorized, supported public video genuinely lacks usable source text, [TubeText's YouTube transcript Actor](https://apify.com/tubetext/youtube-transcript-fast) can produce draft text or SRT for review. Check [event pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing), including Actor Start and any enabled AI fallback, before budgeting a batch. This checklist is not a live run, a track-publishing tool or an accessibility compliance determination.
