# Verify that a transcript import opens the right review item

Import two authorized audio files with the same displayed filename, such as `session.wav`, but different sample transcripts. After each import, the review action should open the pending item identified by that import's result, not the first row with a matching name.

1. Use a synthetic queue with distinct IDs, identical display names and a third item that's already reviewed. Give the two pending transcripts obviously different first lines so the tester can spot a wrong selection immediately.
2. Finish each import and click its review action. Compare the returned ID to the item that opens. Repeat after the review list is sorted differently or refreshed. A name or row position is not an identity.
3. Try a missing ID, an ID absent after refresh, a duplicated ID, a resolved item and a refresh failure. The safe fallback is the ordinary review list or an explicit unavailable state, without highlighting a different item on the user's behalf. Don't treat a failed refresh as proof an item is still pending.
4. Open the correct item and confirm that the transcript, course/date fields or any similar approvals still await explicit review. Navigation should not confirm them.

[Syllva #108](https://github.com/Just-Simple0/Syllva/issues/108) documented the request and was closed when checked. Nine synthetic selection checks covered same-name items, duplicate and stale IDs, refresh failure, and preserving pending state. No actual app, recording, network import or installation was tested.
