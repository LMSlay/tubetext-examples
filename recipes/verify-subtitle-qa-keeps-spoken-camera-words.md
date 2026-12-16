# Keep spoken camera terms when checking subtitles for production notes

A spoken line can mention the camera without being a camera direction. Before acting on a subtitle quality alert, compare the text with the approved script or source audio.

| Test cue | Expected decision |
| --- | --- |
| 我们先聊聊镜头语言。 | Keep the spoken sentence. |
| [镜头：切到桌面] | Review as a production label if the script marks it as a nonspoken instruction. |
| 她念出了「镜头：切到桌面」。 | Keep the spoken quotation, even though it contains a label-shaped phrase. |
| A label-shaped line with no source evidence | Flag for review; don't delete it automatically. |

Use a copied fixture, keep each cue's original times, and verify the two error directions independently: normal speech must survive, and actual production metadata must not slip into the delivery transcript. A textual pattern can flag something for review, but the full cue and source context decide what belongs. Keep required accessibility cues, such as descriptive sound captions, separate from editorial instructions; brackets alone don't make text expendable.

Compare the final export with the reviewed cue list. Check that kept lines retain their wording, order and timestamps. Report a pipeline timeout separately from a false match unless you have evidence that one caused the other.

[AutoMedia #833](https://github.com/1StepMore/AutoMedia/issues/833) reported a false match for ordinary narration and was closed when checked. Eight synthetic decision and timestamp-preservation checks used explicit fixture labels. No classifier, encoder, application or live audio was tested.
