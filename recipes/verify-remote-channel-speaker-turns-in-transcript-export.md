# Verify remote-channel speaker turns in transcript exports

A remote audio channel can contain several speakers. A channel label such as “Other” tells the reader where speech was captured; it does not identify the person. If speaker separation is enabled, verify the turns against authorized audio and keep uncertain identities uncertain.

[Zabit issue #4](https://github.com/Metrohan/Zabit/issues/4) proposes optional diarization of the remote channel while retaining a lighter Me/Other default and exporting speaker turns. This guide draws on that proposal, not a shipped feature or an accuracy benchmark. [Issue #5](https://github.com/Metrohan/Zabit/issues/5) discusses a separate offline/no-LLM preference; this guide does not certify offline behavior.

## Compare the capture and the export

1. Pick approved audio with one local speaker, two remote speakers, a returning speaker, a short interruption and one overlap. Mark reference times and use neutral labels such as Remote 1 and Remote 2. Only map those labels to real names when independently verified and explicitly desired.
2. Test channel-only and optional speaker-separated modes on the same fixture. Check whether both preserve the local/remote distinction. In speaker-separated mode, confirm obvious remote turns and reconnects. Don't silently merge a new voice into a previous label or assign an identity to an indistinct turn.
3. Compare the exact TXT and Markdown deliverables. Check equivalent text, speaker labels, order and time anchors in formats that support them. Preserve overlap and ordering rather than forcing one speaker per timestamp. If a format can't represent overlap, mark the limitation without silently deleting a turn.
4. Test the declared local/private mode separately. A disabled speaker feature or explicit offline choice must not trigger a hidden alternate route in the test. A check of file output or labels alone does not prove absence of network requests. Check that separately in an approved environment before promising it.
5. Review conflicting or uncertain labels against only the needed source spans. Correct a label without rewriting the dialogue or moving cue boundaries unless those changes have their own review. Keep the previous export and check the revised revision at the same times.

## Synthetic acceptance cases

These are expected decisions, not live audio tests or measurements of model performance.

| Fixture | Expected decision |
| --- | --- |
| Two remote speakers in default channel-only mode | Report remote channel, not two verified identities |
| Same two clearly separable voices in optional mode | Check distinct neutral labels against reference |
| A remote speaker returns after a pause | Preserve the same label when supported by the reference |
| A third remote voice is too short to distinguish | Mark unknown rather than assign a known identity |
| Local and remote speech overlap | Preserve both turns or document format limitation |
| The volume rises but the speaker doesn't change | Do not treat loudness alone as a speaker change |
| Remote channel reconnects with no evidence of identity continuity | Do not infer identity from channel reuse |
| TXT and Markdown contain conflicting labels for the same time | Hold the export and check the mapping |
| Label correction changed unrelated timestamps | Hold and restore unaffected timing |
| Optional speaker feature is disabled | Use the advertised default; don't run it silently |
| Explicit offline mode has no authorized external path | No external fallback; verify connection behavior separately |
| Export labels include actual names without verified mapping | Use neutral labels pending verification |

Record the fixture, selected mode, reference turn times, uncertainty decisions and export revision. Passing a label check does not establish diarization accuracy for other recordings.
