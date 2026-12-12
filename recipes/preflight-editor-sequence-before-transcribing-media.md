# Preflight audio before transcribing an editor sequence

A selected sequence may contain nested clips, muted tracks, duplicated takes, and out-of-scope audio. Resolve what will actually be submitted before requesting transcription. If the selection resolves to nothing, stop. Don't silently upload the whole timeline or every original file.

## Choose the clock before export

| You need | Submit only with permission | Read timestamps as |
|---|---|---|
| Captions for the edited sequence | An audio export of the exact approved edit, range, and intended mix, after reviewing that exported audio for content and permission. | Time in that specific export. Record its start relative to the edit. |
| A transcript that follows original clips | Exact approved source clips or time slices. Do not send an entire source file simply because a small piece appears in the edit. | Source-clip time, or slice-relative time if you trimmed it. Keep the offset and revision. |

Record the edit revision, intended scope, correct enabled audio sources, and what was actually exported. Check how the editor handles nesting, muted tracks and alternate microphones. Listening to the resulting export is a separate check from trusting the track list. Avoid including background music, private conversation, or other tracks that you aren't allowed to send.

## Count the real input

- For **one sequence export**, estimate minutes from that exported file. Repeated phrases and inserted silence can change its duration.
- For **source slices**, count unique exact source revisions and ranges, plus any relevant audio-track identity. Same filename doesn't mean same take. Repeated uses of an identical approved slice may share one result, but keep all timeline placements in a separate map. Two different ranges of one file are not the same job.
- Check actual provider units, start charges, duration limits and budget on that submitted scope. If identity, permissions, intended tracks or price are unclear, don't start a job. If an earlier submission is unresolved, check its status separately before retrying.

Fictional example: the first approved 20 seconds of Take A appear twice, and an approved 15-second slice of Take B appears once. Those approved slices total **35 source seconds** to prepare for source transcription, with three placements to map. That is not the same as a sequence export's duration or billing. If the current edit adds a different revision of Take A, verify and approve that file before counting or submitting it.

For supported and authorized audio URLs, see [TubeText audio input](https://apify.com/tubetext/podcast-transcript/input-schema) and [current pricing](https://apify.com/tubetext/podcast-transcript/pricing). Don't make a private edit publicly reachable as a workaround. [Filmcraft #5966](https://github.com/storytold/filmcraft/pull/5966) illustrates the difference between selection and resolved audio; [#5954](https://github.com/storytold/filmcraft/pull/5954) discusses whole versus resumable parts. These are references, not TubeText integrations. No footage, editor instance, or live API run was used for the fictional example.
