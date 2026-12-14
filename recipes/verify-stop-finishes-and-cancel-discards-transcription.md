# Verify that Stop finishes transcription and Cancel discards it

Stopping the microphone is not the same as receiving the last transcript. An interface can mark recording as finished before the recorder flushes its final audio, before the transcription response arrives, or before the draft reads it. Check each handoff with a deliberately delayed result.

## Expected behavior

- **Finish:** Stop recording, show an understandable processing state, and accept the final result for that recording once. Place it in the draft or other destination the user actually requested. Finishing a recording is not permission to send a message.
- **Discard:** Invalidate that recording's result so a late callback cannot restore deleted content. If a provider request already started, suppression in the interface does not prove the remote job stopped or that there was no charge.
- **Start again:** Retain a different identifier for the new attempt. A success that belongs to the old attempt must not overwrite its draft.
- **Error or empty speech:** Show a clear outcome, not a blank success. Before retrying a timed-out request, check whether the original attempt ever completed.

| Invented sequence | Expected result |
| --- | --- |
| Finish → final audio arrives → delayed response contains text | One draft update, even though the mic is already off. |
| Finish → two copies of the same final response | One update, not two draft insertions. |
| Discard → delayed response contains text | No draft or send. |
| Finish A → start B → late response from A | B stays untouched. |
| Finish → error → retry | Distinguish the new attempt; don't let late results from the first one commit again. |

Test with a fake provider response first. Record the attempt identifier and the order of recorder stop, final result and draft commit, without saving actual speech. Run once with a fast result and again with the response deliberately arriving after the UI stops listening. Check the destination or draft, not merely a success status from the transcription call.

[evoyage #239](https://github.com/duypham9895/evoyage/issues/239) reports a mocked successful transcription that never reached chat. In the pinned revision, [the stop hook](https://github.com/duypham9895/evoyage/blob/5b1dd70acba5f0e65056d0343b4014091f952178/src/hooks/useSpeechInput.ts#L179-L182) changes listening state while [the recorder callback](https://github.com/duypham9895/evoyage/blob/5b1dd70acba5f0e65056d0343b4014091f952178/src/lib/speech/whisper-engine.ts#L191-L222) still has work to do. The [consumer](https://github.com/duypham9895/evoyage/blob/5b1dd70acba5f0e65056d0343b4014091f952178/src/components/EVi.tsx#L200-L206) only hands off text if it is present at that listening transition. That's a handoff failure mode, not proof a transcription provider failed or charged for the example.
