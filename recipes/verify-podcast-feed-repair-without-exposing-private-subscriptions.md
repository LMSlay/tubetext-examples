# Repair a podcast subscription without exposing a private RSS link

A podcast that stops refreshing may have moved hosts. A similarly named public show is not necessarily the replacement, especially if the original feed included member-only episodes. [Earshot #1128](https://github.com/payown/earshot/issues/1128) describes this problem: repair the existing subscription without losing downloads or listening history.

## Verify the replacement before making a change

1. **Classify the old subscription.** If it came from a membership account, contains individualized access details, or you cannot tell whether it is public, treat it as private. Do not paste the URL into an external search box, crawler, transcription service or support ticket. [Patreon’s RSS security guidance](https://support.patreon.com/hc/en-us/articles/360001830391-RSS-feed-security-protection) explains why a member’s private feed link should not be shared. Look up a fresh link through the publisher or the original membership account.
2. **Confirm the show and access scope.** For a known-public feed, use a publisher announcement, official show page or other source controlled by the publisher to confirm the replacement. Compare episode dates and the intended catalog, including bonus or paid episodes when applicable. A show title, artwork or one matching episode identifier is not sufficient alone.
3. **Keep the original subscription while comparing.** If supported, take a local backup or note what the app stores: listening position, downloads, playlists, and any saved transcript tied to the old audio. Keep access URLs secure. Review the recorded differences and approve the replacement before switching. If you accept a public feed instead of a private one, label it as a different catalog choice rather than calling it a repair with full continuity.
4. **Test continuity and retain an undo path.** Check recent and older items, downloaded playback and resume position. If an episode in the new feed uses a different audio edit, don't reuse old caption timestamps blindly. Keep the original link available to the authorized listener and don't remove old history until you've verified the repair.

| Situation | Next step |
|---|---|
| Private or unknown original, similar public show found | Keep the original; get an authorized replacement from the publisher |
| Known-public original, no official evidence despite a matching title | Treat as a candidate only; no replacement yet |
| The publisher confirms a public migration but the replacement is missing a season | Record the gap and review it before switching; preserve old downloads |
| Publisher-confirmed feed, expected catalog and permissions, listener approves | Replace only if the app can preserve or restore history, then verify playback |
| The new feed contains another cut of a saved episode | Preserve old transcript provenance, and check timing against the new audio |

This is a static listener-side checklist, not an automatic discovery or merge tool. If you only need a transcript, start with a public episode or another explicitly authorized recording; do not expose a private feed to find it.
