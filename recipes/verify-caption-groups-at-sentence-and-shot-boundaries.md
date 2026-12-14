# Check caption groups at sentence and shot boundaries

Correct words can still appear over the wrong shot. On the final edit, check three things separately: **what is audible**, **which words are on screen**, and **which word is highlighted**. Fix the layer that failed rather than shifting all your timestamps.

## Replay the cut and the first new word

Use the exact picture revision and the final audio mix. Locate the cut in the final render, then inspect the frame before it, the cut frame, and enough frames after it to see the next word activate. Keep the source word times unchanged during the comparison.

| Fictional source | Time in final edit | Expected in a scene-bound short |
| --- | ---: | --- |
| “Mix” / “well.” | 100–250 ms / 300–480 ms | Shot 1 may show its own caption group. |
| Picture cuts to shot 2 | 600 ms | The previous group must not cover the new shot by accident. |
| “Next” / “serve.” | 610–780 ms / 800–975 ms | From the first new word, the old word must not win the highlight. |

A four-word group built from the whole transcript can put “Next serve.” on screen before the cut. A separate 250 ms hold can keep “well.” eligible to highlight until 730 ms. If the renderer chooses the first matching word, that hold can still win at 625 ms, although the audio is already on “Next.” At 30 fps the first frame after the cut is about 633 ms, also inside that conflict window. Splitting the groups alone does not remove the old hold.

## Decide what needs changing

- **Audio correct, text group wrong:** Inspect which words belong to each group and when the group appears. Split on the actual sentence or a verified scene-specific narration boundary, not merely every fixed number of words.
- **Group correct, highlight wrong:** Check how a lingering previous word competes with a newly active word. The presentation rule should not change the underlying word's timestamp.
- **Audio itself over the wrong shot:** Inspect the narration line and picture schedule together. A caption-only change cannot fix the soundtrack.
- **Dialogue intentionally continues through the cut:** Don't hard-split it by default. Preserve the timing evidence and apply the delivery's readability rules. If the export only has cue-level timings, don't invent word timings to force a highlight.

Verify the final pixels and audio, not only the subtitle file or editor preview. Record the exact render revision and the before/after frames so the next edit can be checked the same way.

[Kriangle Studio #125](https://github.com/krishnadhakal03/kriangle-studio/issues/125) documents a real example, and the [pinned grouping and hold logic](https://github.com/krishnadhakal03/kriangle-studio/blob/fc9c31a987b3393e2ed9f56f0a8fd49b873f65cc/remotion/src/Studio.tsx#L50-L61) shows how these two symptoms can arise separately. [Netflix's timing guidelines](https://partnerhelp.netflixstudios.com/hc/en-us/articles/360051554394-Timed-Text-Style-Guide-Subtitle-Timing-Guidelines) distinguish continuous dialogue from cuts that warrant an adjustment. The timings above are a synthetic QA fixture, not a style standard or a reproduced render from that project.
