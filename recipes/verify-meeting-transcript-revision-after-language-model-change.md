# Check a replacement meeting transcript after changing the language model

Changing a speech model does not necessarily update a saved meeting. In [Oatcake #389](https://github.com/a8cteam51/oatcake/issues/389), for example, importing the same audio again gave the user a second meeting. The original recording, corrected transcript, and notes are separate things to verify.

## Keep the recording and test the replacement

1. Start with the existing meeting ID, its saved audio, and the current transcript revision. If the audio is missing, stop and recover it instead of making a second empty meeting. Keep local recordings on the approved processing path.
2. If your app supports it, generate the corrected transcript as a candidate. Review that it refers to the same recording, covers the intended duration, uses the expected language in sampled passages, and retains usable timing. For mixed-language speech, check more than the opening. Leave the current transcript alone if the replacement fails, is canceled, or has not been checked.
3. Before promoting the candidate, confirm that the source and current revision have not changed since the rerun started. An older job finishing late should not overwrite intervening edits. Verify that the published result lives under the original meeting, with the original recording still playable.
4. Review each generated summary, set of suggested tasks, and follow-up draft against the new transcript revision. If refresh fails, label that one item as based on the old transcript. Preserve personal notes, manual tasks and manual edits unless the person explicitly asks to replace them. [Oatcake's storage guide](https://github.com/a8cteam51/oatcake/blob/main/docs/meetings-folder.md) is an example where notes and tasks share files with generated content, so replacing whole files can discard human work.

| Example result | What to verify or do |
|---|---|
| New transcript passes, all derivatives pass | Original meeting ID still opens; each derivative cites the new revision |
| Candidate is canceled, incomplete or the wrong language | Keep the prior revision and mark the attempt as unsuccessful |
| New transcript passes but draft refresh fails | Publish verified text if appropriate; keep the draft clearly labeled as based on the old revision |
| A person added a task during refresh | Keep the manual task; reconcile generated suggestions separately |
| App can only import a copy | Keep the approved meeting intact; compare in a clearly separate copy and do not claim in-place replacement |

This is a static QA checklist, not a claim that Oatcake or a particular model supports every step. Reuse the same recording and recover an existing approved transcript when available before paying for another transcription.
