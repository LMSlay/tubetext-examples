# Quarantine shared podcast GUIDs before exporting transcripts

A GUID identifies an episode through a documented host move. It does not prove that two records from unrelated feeds refer to the same recording. If the wrong file gets attached to an approved transcript, even accurate words can have the wrong timecodes.

## Build a preflight manifest

Keep the feed snapshot URL and time, exact episode GUID, observed enclosure, and the transcript source and language. Use a publisher-confirmed feed redirect or documented mapping to connect an old feed to a new one. Do not use matching names, titles, or GUIDs alone to establish that relationship. Keep original provenance when reusing a transcript.

| Fictional feed records | Preflight decision |
| --- | --- |
| Original feed and documented successor share `ep-42`; the enclosure host changes, and the recording is confirmed identical. | Carry the reviewed transcript forward with both feed references. No second transcription. |
| Two unrelated feeds share `ep-42`; one links to a different recording. | Hold the match. Keep two source-specific records and do not copy cues between them. |
| A documented successor shares `ep-42`, but the new audio has a different opening. | Keep episode continuity but review the recording version and cue clock before releasing transcripts. |
| A feed has no GUID and both its feed and enclosure URLs changed. | Do not automatically merge. Resolve the match against publisher evidence or retain both for review. |

Identical audio bytes are useful evidence. Byte differences are not proof of a different edit, because encoding and tags can change. For timecoded exports, compare the beginning, one middle spoken cue, and the ending if the file has been replaced or re-encoded. Mark an unresolved mismatch instead of treating a failed check as a new episode.

For public RSS or Apple Podcasts links that still need a transcript, see [TubeText Podcast Transcript on Apify](https://apify.com/tubetext/podcast-transcript). Keep the manifest separately: this checklist does not claim the Actor performs identity reconciliation, version matching, or cross-feed deduplication. Review the live Store pricing and the selected episode before running.

Sources: [Apple Podcasts host-move guidance](https://podcasters.apple.com/support/3965-how-to-change-hosting-providers) and the [Podly cross-feed ambiguity report](https://github.com/podly-pure-podcasts/podly_pure_podcasts/issues/210). The four rows above are synthetic, not a live Actor run.
