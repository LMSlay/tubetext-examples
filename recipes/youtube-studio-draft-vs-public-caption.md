# YouTube Studio has a caption draft, but viewers still see the old words

A subtitle visible in Studio is not necessarily being served to viewers. Check the track on the watch page before rerunning a transcript export.

## Compare the same timestamp in two places

1. In **YouTube Studio → Subtitles**, open the video and confirm the language and the track you edited. If you used **Duplicate and edit** on automatic captions, you are editing a new track. Click **Publish** when that version is ready.
2. Open the same watch URL signed out if the video is public. In the player, explicitly select the intended subtitle language and check the corrected cue. Note whether you are seeing an auto-generated track, a translated track, or the intended published track.
3. If Studio says the track was published but the playback still differs, record the video ID, track language, timestamp and visible cue first. For a channel owner already using the official API, `snippet.isDraft: true` means the track is not public; `snippet.status` also distinguishes `serving`, `syncing` and `failed`. These are separate checks.

## Static example

At **00:42**, the automatic track says “gate five.” In Studio the corrected draft says “gate nine.” A signed-out viewer still sees “gate five.” That observation does not show the public extractor was stale: “gate nine” was only in a draft. Publish the edited track, confirm “gate nine” in playback, then refresh only this video if you need the corrected text in an external archive. Preserve the old export separately if it was cited elsewhere.

If you just need the owner-only draft for review, work from the source subtitle file or Studio rather than asking a public exporter to retrieve it. [TubeText YouTube Transcript Scraper](https://apify.com/tubetext/youtube-transcript-fast) is for extracting available public transcripts; it is not a way to read private Studio drafts. This example is fictional; no video, caption edit, or Actor run was performed.

Sources: [YouTube Studio caption editing](https://support.google.com/youtube/answer/2734705) · [YouTube Data API caption fields](https://developers.google.com/youtube/v3/docs/captions).
