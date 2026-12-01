# Fix a YouTube Subtitle Editor handoff before regenerating captions

If an invited Subtitle Editor can access the channel but cannot add captions to a particular upload, check that the channel owner or manager has set that video's language. [YouTube documents this prerequisite](https://support.google.com/youtube/answer/11983512). The channel's upload default applies to future uploads; changing it does not set the language on an existing upload.

- **Owner or manager:** Set the video's actual original language in Studio. Do not switch an English video to Spanish just because the editor is adding a Spanish track. [Video language](https://support.google.com/youtube/answer/6304325) describes the original upload.
- **Editor:** Use [Add language](https://support.google.com/youtube/answer/2734796) for the intended subtitle track and select the matching timed file. Keep the source language and translated language distinct in the handoff, and check a cue near the start and one near the end against the exact uploaded cut.
- **If you already have a timed file:** Reuse it when it matches the cut and language. For authorized public sources where an export is needed, the [TubeText YouTube Transcript output options](https://apify.com/tubetext/youtube-transcript-fast/input-schema) include SRT. Verify the returned language; exporting a timed file doesn't translate it or change Studio permissions.

**Fictional example:** An English upload is missing its video language and the editor has `episode.es.srt`. The owner sets the video language to English, and the editor adds the Spanish subtitle track. If the Spanish file was written for an earlier cut, check the timestamps before uploading it. There is no reason to regenerate the file just to fix the permission prerequisite.

No Studio access changes, subtitle uploads or Actor runs were performed for this guide.
