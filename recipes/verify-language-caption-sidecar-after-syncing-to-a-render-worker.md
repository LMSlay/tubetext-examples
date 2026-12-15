# Verify the language caption sidecar after retrieving a remote render

A finished MP4 and a render ID do not establish that the language-specific captions came back with it. Before regenerating anything, compare what the renderer produced with what actually reached the delivery folder.

1. **Identify the delivery pair at the source.** Record the render ID, exact cut and revision, expected language and caption role, and approved media and sidecar names. Use a producer manifest or other trustworthy evidence that lists what was created. If there is no producer record, mark production unknown rather than assuming a file went missing in transit.
2. **Check what arrived.** A ready MP4 does not imply that its separate SRT arrived. Compare each expected artifact with the receiving inventory and compare recorded byte checksums when available. A matching filename is not enough if the revision, cut or language is wrong. If identical bytes are verified, that proves transfer fidelity, not timing or translation quality.
3. **Check the delivered pair together.** Confirm the sidecar is readable and in the intended language and sample expected cues near the start, a chapter boundary and the end in the destination player. Do not pair a locally generated file with a remote cut based solely on filename or duration.
4. **Resolve the narrowest gap.** If the producer has a verified matching sidecar, retrieve that existing file under the approved workflow. If the source truly did not produce it, confirm that the inputs and revision match before regenerating. Keep the release check in place; a missing or mismatched caption should not be promoted by bypassing it.

| What you can verify | What to report |
| --- | --- |
| Source lists a sidecar, destination lacks it | Transfer incomplete |
| No source evidence of a sidecar | Production unverified |
| Both files arrive, but language or revision differs | Pair mismatch |
| File identity and bytes match, sample cues not checked | Transfer verified; playback unverified |
| Correct pair, sample cues and release checks verified | Ready for the approved delivery step |

**Example:** A fictional render revision R-7 produces an MP4 and a Vietnamese SRT. Only the MP4 reaches the receiving folder. An R-6 SRT is present locally, but it starts a later chapter at a different time. Keep it separate and verify the original R-7 sidecar instead of publishing the older track.

[vietneu-tts issue #842](https://github.com/nguyent0810/vietneu-tts/issues/842) reports a remote render handoff where the expected Vietnamese SRT did not arrive and publication was blocked. It is not an independently reproduced diagnosis. This checklist was exercised against 12 synthetic decisions; no worker, file transfer, render, or player was run.
