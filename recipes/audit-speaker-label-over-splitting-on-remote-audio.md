# Audit excess speaker labels on a split meeting recording

An automatic speaker label is a cluster, not a person. More lines can have labels while the same voice is still split across several clusters. If you have separate local microphone and remote-call recordings, fix only the channel you reviewed.

1. Preserve the original audio and transcript. For the remote channel, record total lines, tagged lines, untagged lines and distinct tags actually used. Report these separately from the number of speaker identities independently confirmed. Do not count unused rows in a legend as active tags. Compare coverage only across the same channel and aligned intervals; if segmentation changed, compare a common set of annotated intervals instead of raw line counts.
2. In an authorized local review, start from representative longer turns you can confidently attribute, then sample short turns near them. Include overlap, a genuine brief third speaker if one exists, and a few untagged lines. Listen to each short turn with its preceding and following context; label size and nearby conversation are clues, not proof of identity.
3. Mark each reviewed turn as same known voice, distinct voice, or unresolved. Merge only assignments supported by the reviewed audio and do not apply a whole-cluster merge from one sample if the cluster may mix voices. Leave unresolved turns unknown. Preserve the local channel and approved timestamps and words; do not automatically retranscribe working content.
4. In the new copy, verify that the edited remote intervals still line up with the audio and that the untouched local channel and prior version remain available. Report tagged coverage and the result of your identity review separately. Share aggregate counts or approved timing notes rather than private recordings or transcript excerpts.

| Example | Decision |
| --- | --- |
| Three short tags, all reviewed as the same known speaker | Consolidate the reviewed assignments only. |
| One small tag belongs to a distinct guest | Keep it separate regardless of frequency. |
| A backchannel is unclear or overlapping | Retain unknown; do not invent an identity. |
| More lines are tagged after reprocessing | Coverage improved; identity accuracy still needs review. |

[NexQ #298](https://github.com/naxhq/NexQ/issues/298) reports 37 used remote speaker labels for two known voices in one meeting. The same report separates 805 tagged lines from 125 untagged lines. This is a static checklist, not a reproduction of that meeting or a claim about what caused the extra labels.
