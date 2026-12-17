# Verify speaker names in localized summaries

A transcript can contain correct speaker IDs while the rendered overview still says “Speaker 1.” Check the saved identity, the name mapping and the visible summary separately. In some languages, the name can sit directly beside surrounding characters without a space.

## Use stable IDs, not a global text replacement

For a synthetic fixture, map ID 1 to Mika, ID 2 to Jin and ID 10 to Ari. Keep ID 4 unmapped. Where the destination supports it, represent speaker references as structured IDs separate from ordinary text. If the actual interface only accepts plain text, record that constraint and verify it separately; this is not an instruction to replace all matching text.

| Input parts | Expected visible output |
| --- | --- |
| ID 1, then `が確認しました。` | `Mikaが確認しました。` |
| ID 2, then `이 확인했습니다.` | `Jin이 확인했습니다.` |
| ID 10, then a separator and ID 1 | `Ari → Mika` |
| Unmapped ID 4, then a note | The documented fallback, represented here by `Speaker 4 (unmapped)`. |
| Literal `Speaker 1`, then a real ID 1 reference | Leave the literal text alone; render only the real reference as Mika. |

Compare the stored IDs and mapping to the label the reader sees, then check the relevant delivery surface: overview, detail view or export. Do not assume one renderer passing means the others pass. A rename should not alter cue timing, source text or attribution to a different ID. Cases above check substitution only, not broader translation or grammar.

The [public overview report](https://github.com/tsushanth/SummaryAI/issues/246) motivates the adjacent-character cases. This is a synthetic check, not a test of that application or a root-cause diagnosis. TubeText outputs can provide transcript inputs for supported sources; whether speaker fields exist and how the next tool displays them depends on the chosen formats and tools.
