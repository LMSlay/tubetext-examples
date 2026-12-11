# Flag repeated transcript phrases before batch cleanup

If the same odd sentence appears across many recordings, start with a review list. A text match can flag a candidate, but it cannot tell you whether someone said it.

An [American Archive of Public Broadcasting workflow issue](https://github.com/WGBH-MLA/mla-tickets/issues/511) describes recurring unwanted text in a large set of already-generated Whisper transcripts. The checklist below is for reviewing saved output, not rerunning the full archive.

1. Keep an unedited copy of each SRT or timed JSON file. For each candidate, record the media ID, cue ID or start time, phrase, and number of affected files. For matching only, ignore casing, whitespace, and punctuation. Do not strip timing from the review list.
2. Sample the source audio around each kind of match. Listen to the selected cue and the nearby cues. Be especially careful with common intros, refrains, and real repeated dialogue.
3. Record a decision for each reviewed span: keep spoken words, remove confirmed invented text, or set aside unclear audio. Similar text in other files is a reason to review, not permission to apply the same edit everywhere.
4. Export a separate cleaned copy plus the change log. Leave unaffected cue times unchanged. If a cue mixes real and invented words, correct the text without deleting the audible content. If a cue is entirely invented, remove that cue without shifting later cues. Reopen the export and replay edited spots.

| Synthetic review cue | What you hear | Decision |
| --- | --- | --- |
| “Thanks for watching” in four files | Room noise, no speech, in the selected span | Remove only the reviewed invented cues |
| “Thanks for watching” in four files | The host says it in a recurring outro | Keep the cues |
| “Again, again” in one cue | A speaker repeats the word | Keep the cue |
| “Thanks for watching” in one file | Audio is muffled; speech can't be ruled out | Keep unmodified and flag for a second listen |

Use this on an existing subtitle export, including output you obtained through TubeText. It is a static review method; it does not run an Actor, detect hallucinations automatically, or prove a transcription engine has this behavior on your files.
