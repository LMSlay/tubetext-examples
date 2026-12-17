# Verify timing when two source tokens become one caption word

Caption typography and the original word timing need not have the same token count. A spelling correction should neither discard timing evidence nor add hidden layout items.

Use a synthetic Spanish caption:

| Original token ID | Recognizer text | Start–end (s) |
| --- | --- | --- |
| w1 | Puedes | 0.10–0.35 |
| w2 | decir | 0.40–0.65 |
| w3 | me | 0.65–0.78 |
| w4 | eso | 0.86–1.05 |

If an editor approves the corrected display text `Puedes decirme eso`, map the single visible word `decirme` to both w2 and w3. In a first-token anchor policy, it appears at 0.40 s, and its supporting source spans still cover 0.40–0.78 s. That interval is supporting metadata; the visible highlight's end follows the chosen renderer policy, which should be checked separately. The neighbor anchors stay at 0.10 s and 0.86 s.

1. Compare the corrected text and original token IDs, then test an accented spelling such as `dímelo` against an approved transcript. Don't blindly join every adjacent recognition token.
2. Inspect the caption plan and check the rendered output at the intended viewport. There should be one visible item for the corrected word and no invisible spacer item before or after it. Test both text and actual alignment; a plain-text export alone cannot prove centering.
3. Check adjacent anchors, seek behavior, and the final video rather than just the timeline preview. If the format can't express per-word animation, keep plain cue timing separate from any promised word-level delivery.

Static fixture only. [allfitone-tools #4](https://github.com/allfitone/allfitone-tools/issues/4) motivates this check. No recognizer, renderer, or app was run.
