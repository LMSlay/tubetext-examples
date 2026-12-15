# Verify unsaved transcript segment edits before leaving

A transcript can load correctly and still lose a correction that was never committed. Test the editor using synthetic text and a disposable recording rather than running speech recognition again.

1. **Use two recordings and two segments.** Give each segment distinct text; let one segment in each recording share the same local segment number. Confirm the draft belongs to the exact recording and segment, and that a draft in one recording never appears in the other.
2. **Try each exit separately.** Change a segment without saving. Then switch to another segment, collapse the transcript panel, or navigate away and reopen it. Each path should either retain the draft or ask before losing it. Repeat without changing anything; the unchanged editor should not warn.
3. **Verify the choice.** Cancel a leave prompt and check that your text is still present. Confirm discard deliberately and check that reopening restores the last saved text. Save instead, reopen, and check that the exact correction is committed to the right segment. A keyboard shortcut must not unintentionally discard a dirty draft.
4. **Make saving fail in the test fixture.** Simulate an error and a delayed response. The editor should not clear the draft or claim success before confirmation. If a save returns after a segment switch, check that it cannot update the newly opened segment by mistake.
5. **Check the destination.** If export is involved, distinguish the committed transcript from a draft in the editor; verify what the downloaded file actually contains. Check that warning and discard actions are clear in every supported language.

[Eclume #660](https://github.com/holetz/eclume/issues/660) reports that switching segments, collapsing the transcript or navigating away can discard an unsaved correction. This static TubeText checklist uses synthetic decisions; the app and issue were not reproduced or fixed here.
