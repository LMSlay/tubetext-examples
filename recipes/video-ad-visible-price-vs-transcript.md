# Verify the price card in a finished video ad before publishing

Check the final render against the approved offer, even if the script and captions already passed review. The same voiceover can go with two different end cards, and a square cut can crop text that fits the vertical version. [W3C's caption guidance](https://www.w3.org/WAI/WCAG22/Understanding/captions-prerecorded.html) describes captions as an alternative for audio. Visible-only price text needs its own check.

1. **Name the exact export.** Record the asset ID or filename, revision, aspect ratio and intended placement. Keep the approved price, currency, variant and offer terms next to it. Make separate review rows for exports with different crops or end cards.
2. **Find the price in that export.** Read the dialogue and review the actual playback around the price card and CTA. Capture the timestamp and exact visible wording, including any qualifiers. If a price flashes briefly, pause and step through neighboring frames. Preview in the intended placement when possible, where overlays may cover text.
3. **Make a decision per export.** Record `matches`, `mismatch`, or `unverified`. Keep mismatches and unreadable or obscured prices out of the publish queue until corrected or reviewed. If a rerender changes the visual, review that revision rather than copying approval from the old one.

### Fictional approval example

The plan approves **“Starter $29/month”**. The audio in both exports only says “Try Starter today.”

| Export | Playback evidence | Decision |
| --- | --- | --- |
| Starter v3, vertical | 00:12.4, end card reads “Starter $29/month” | Matches the approved price in this export |
| Starter v3, square | 00:12.4, end card reads “Starter $39/month” | Mismatch; hold this export for correction |

For an authorized public clip, [TubeText Video Breakdown AI's documented output](https://apify.com/tubetext/video-breakdown-ai/output-schema) includes shot timing and on-screen text; use it to shortlist moments for review. A missing price in the output is not proof that the final video never showed one. For private drafts, inspect the local render. The example is static; no material was uploaded, no Actor was run, and no ad was published.
