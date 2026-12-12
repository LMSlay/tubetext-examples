# Before you merge interview audio, check whether the tracks overlap

A guest who joins 12 seconds late may say the first line at 00:04 in their raw audio file, but that puts the line at **00:16 in the full interview**. If the export already added those 12 seconds of silence, the line is already at 00:16. Adding the offset again would move it to 00:28.

## Pick the right relationship before exporting a transcript

| What you have | What to do |
| --- | --- |
| Separate interviews | Keep separate transcript and recording IDs. Don't give them a shared clock just because the file names match. |
| Consecutive parts of one interview | Confirm order, edits and any gap against the approved timeline. Move each cue by the actual part's start on that timeline, not the previous file's nominal duration. |
| Host and guest recorded at the same time | Align them to one session clock. Don't append one track after the other. Keep overlapping speech and uncertainty visible in the working transcript. |
| Backup audio of the same speaker | Use it to check coverage or patch a verified gap. Don't make the duplicate voice a second speaker or repeat the same quote. |

[Riverside describes](https://support.riverside.com/hc/en-us/articles/6518046195613-What-is-the-difference-between-an-aligned-track-and-a-raw-track) when aligned exports add leading blank space and notes that some device recordings offer raw tracks only. Rev's [legal transcription API documentation](https://support.rev.com/hc/en-us/articles/26412023354125-Legal-Transcription-API-with-Rev) separately describes sequential and simultaneous merge options. These are distinct operations, not interchangeable settings.

## Check two points, not just the start

1. Keep the original files. In a separate edit, note each source, whether it was padded, its local time origin and the corresponding time in the approved interview.
2. Compare an identifiable shared cue, such as a clap audible on both tracks or the same cut on video. Check another cue near the end. If the difference grows, don't apply one offset to every cue: [a fixed shift does not fix growing lag](https://support.riverside.com/hc/en-us/articles/24552483204637-Sync-audio-and-video).
3. Listen around a late join, any pause or edit, and one place where both people speak. Check that you haven't duplicated a quote, hidden a real gap or attributed cross-talk to the wrong speaker.
4. Open the exported transcript or caption file against the actual delivery edit. Keep the prior approved copy; replace it only after verifying the corrected timeline.

If an approved transcript already covers the session, you don't need to transcribe it again. If authorized audio genuinely has no transcript, [TubeText's podcast and video transcript Actor](https://apify.com/tubetext/any-video-podcast-transcript/input-schema) can draft text for supported media links. Do the alignment and speaker review in your own workflow. The numbers above are fictional; this is not a live Actor run or a claim of automatic track alignment.
