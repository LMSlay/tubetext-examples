# Don't count an unknown diarization label as another speaker

In a live meeting transcript, a recognition update can arrive before the speaker label is ready. If the same phrase appears first with an unknown speaker and later with a final label, it should still occupy one transcript row. If the final label is unknown, preserve that uncertainty instead of assigning the line to the previous speaker.

| Fictional event | What to keep |
| --- | --- |
| 00:12 phrase, intermediate, speaker unknown | One provisional row |
| Same phrase, final, speaker A | Replace the provisional row |
| 00:18 second phrase, final, speaker unknown | Separate row with attribution unresolved |

Key the update to the provider's documented segment identity or another verified correlation in the same session. Don't merge two segments just because the words match. For example, two people can both say “yes.” In the sample above the final transcript contains one known speaker label and one unresolved attribution. The number of actual participants is unknown.

[Microsoft's real-time diarization example](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/get-started-stt-diarization) shows early intermediate results with an unknown speaker and also shows that some final results can remain unknown. Keep transcription status and speaker attribution status separate. Check the audio before attributing a decision or quote to a person; an anonymous speaker label is not a verified name.

For [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript), apply the same rule when reviewing optional speaker labels on authorized podcast audio. The live event example above explains how to reconcile results from a streaming service; it does not imply that the podcast Actor streams those events or was run for this guide.
