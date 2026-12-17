# Check that a batch uses the correct subtitle for each episode

A batch preview can show the wrong subtitle source even when the exported files are correct. Test the preview, automatic selection, and final output separately.

Use three owned synthetic videos with the same subtitle language and cue position. Keep the embedded subtitles distinct. Put just one corrected external subtitle in the batch folder, scoped to episode 01.

| Episode | Embedded cue | External cue | Expected automatic output under a sidecar-first-per-episode policy |
| --- | --- | --- | --- |
| 01 | Blue cup | Blue mug | Blue mug |
| 02 | Green book | None | Green book |
| 03 | Red kite | None | Red kite |

1. Record the episode and season for each source. Check that the automatic preview shows the corrected sidecar for 01 and the embedded track for 02 and 03. A sibling's sidecar may be available in a manual picker without being the automatic match.
2. Run a test export only on the owned fixtures. Open or extract each produced track and check the cue text at the expected time. Where both original and corrected tracks are intentionally kept, check the actual default selection too, rather than counting tracks alone.
3. In a separate test, apply an explicit manual override if your workflow permits one. Confirm the override affects only the intended episode and clear it before repeating the automatic test.
4. If the preview is wrong and the exported tracks are right, report a preview mismatch instead of remuxing the whole batch. If the exported text belongs to a sibling episode, check matching and routing before changing or regenerating any subtitles.

This is a static fixture motivated by [MKV Anime Batch #311](https://github.com/Si-Forces/mkvanimebatch/issues/311). The reporter described a preview discrepancy and correct exports for their sample, not a confirmed export failure. No application or media run was performed.
