# Verify podcast timestamps when ads shift the audio

The same episode can have different audio on different downloads. [Overcast’s developer](https://marco.org/2024/07/16/overcast-rewrite) describes requests that get different ad breaks. [Apple Podcasts](https://podcasters.apple.com/support/5316-transcripts-on-apple-podcasts) may omit transcript segments when dynamically inserted audio has changed since transcription. A missing cue is therefore not proof that the listener heard no ad. An episode GUID and total duration alone are not proof that two recordings share a timeline.

## Record which recording you cited

- Save the episode identifier or public page, capture date, duration and the audio version you actually transcribed. If you may keep the underlying file, store a local hash or another stable version identifier. Do not publish a private RSS link, signed audio URL or source audio you are not allowed to share.
- Tie the transcript or SRT to that version. When citing a passage, listen to it on that audio and note precisely what you heard: a spoken mention, an ad segment, or unclear. One recording does not establish the sponsor’s contract, delivery to other listeners, or the ad bytes another client received.

## Move a timestamp only within a confirmed region

1. If the destination is verified to use the same audio and clock origin, use the existing transcript timestamp and still check the target passage.
2. If the audio differs, find the same distinctive spoken lines before and after the target **within one uninterrupted segment**. Measure both offsets. If one recording says an anchor at 310s and the other at 330s, the local offset is +20s; confirm the second anchor and listen around the mapped passage. Do not extend this offset across an ad insertion or edit. Equal offsets at widely separated anchors can hide intervening changes.
3. If the lines differ, there is only one anchor, or offsets vary, mark the old timestamp as variant-specific or unverified for the new version. Use new anchors in each affected segment or check the new recording directly. If Apple or another client has missing captions, report what you could verify from audio, not what you infer from blank text.

| Fictional case | Safe conclusion |
|---|---|
| Same captured bytes and clock | Existing timings refer to this capture; listen before citing |
| Two matching anchors in one checked segment, both +20s | Map only the checked segment and verify the passage |
| Same duration but offsets before, between and after ads are 0s, +30s, 0s | No global offset |
| One common anchor only | Not enough for remapping |
| Ad heard in capture A, missing from capture B’s captions | Confirm A only; B audio remains to be checked |
| Neither receipt nor transcript identifies the capture | Cannot verify the reference clock |
| Two agreeing anchors straddle an unchecked edit | Hold; verify anchors around the target within one segment |

The checks use fictional audio variants. This is a workflow for validating existing exports, not a claim that a transcription service identifies dynamic ad variants or verifies sponsorship.
