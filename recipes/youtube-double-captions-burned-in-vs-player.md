# Why YouTube captions appear twice after a Premiere export

Before editing the transcript, turn **CC off** in the YouTube player and replay the same few seconds. Premiere can render captions into the picture or put them in a separate file. YouTube's CC toggle affects the player's captions, not words already rendered into the picture.

| What you see at one timestamp | What to check next |
| --- | --- |
| One line with CC off; a second line with it on | Open the exported video with nearby subtitle files temporarily moved out of its folder. If the first line remains with player captions off, inspect the Premiere burn-in setting and any text layers. |
| Two lines even with CC off | Check the exported file and the editor's timeline for a caption and a duplicate graphic. Another SRT will not remove visible words from the picture. |
| Neither line with CC off, one with it on | Check the selected language in the YouTube player. The toggleable track is working at that point. |

For a video with optional captions, keep a clean picture export and publish a separate timed caption track in YouTube Studio. Play the uploaded version with CC off and then on, compare an early and a late line, and confirm the selected language. If the video already has permanent subtitles and you must keep them, don't remove an accessible track merely to hide the overlap; decide whether to create a clean master or adjust the editorial layout.

Example: At 00:08, “Open Settings” is visible with CC off; it appears twice after CC is turned on. The local export also shows one copy with subtitles disabled. That points to two presentation layers. It does not show that the SRT contains a duplicate cue. This is a fictional walkthrough, not a Premiere or YouTube upload test.

If you need a starting SRT for a supported public YouTube video you may process, [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast) offers an SRT option. Its output does not remove burned-in text or change a published video's tracks.

References: [Adobe caption export formats](https://helpx.adobe.com/premiere/desktop/render-and-export/export-files/export-caption-tracks.html), [YouTube CC settings](https://support.google.com/youtube/answer/100078), and [uploading a caption file in YouTube Studio](https://support.google.com/youtube/answer/2734796).
