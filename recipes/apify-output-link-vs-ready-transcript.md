# An Apify output link isn't a transcript-ready signal

When a run response contains an `output` object with a results link, the link can already exist while the Actor is still running. Don't have your integration mark the transcript complete just because the link is nonempty.

[Apify's output documentation](https://docs.apify.com/actors/running/input-and-output#output) describes `output` as schema-generated pointers, returned at the start of the run. That object isn't the underlying dataset, file, or transcript. Also don't confuse it with a key-value record literally named `OUTPUT`; a record with that name is a different thing.

| Fictional response | What a transcript delivery UI should say |
| --- | --- |
| Run `RUNNING`; an output link exists; no matching row yet | Processing. Keep checking the same run, not a new one. |
| Run `SUCCEEDED`; video row says `no_transcript` | Finished without a transcript for that video. |
| Run `SUCCEEDED`; matching video row says `ok` and has nonempty text | Transcript available for that video. |

Save the exact run ID and track it with [Get Actor run](https://docs.apify.com/api/v2/actor-run-get). A bounded `waitForFinish` can return a nonterminal status when the wait ends. Once the run ends, validate the actual results before telling the user they're ready. [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast/output-schema) documents separate row-level status, video ID and transcript fields; one completed run doesn't imply every input got usable text. If you intentionally surface partial results from an unsuccessful run, label them partial and verify each row.

This is a static contract example, not an execution trace. No run was started, repeated, measured, or charged for the example.
