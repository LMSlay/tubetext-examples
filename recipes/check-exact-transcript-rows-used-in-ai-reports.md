# Check which transcript rows went into an AI report

A report can show the right meeting and time range but list the wrong transcript rows. When several rows share a timestamp, a time cutoff cannot tell you which ones fit in the request. Keep the full transcript separate from the evidence of what you sent.

## A three-row acceptance check

Give three fictional rows the same start time, 00:20. Your report workflow selects A and C; B is filtered out. The report's input view should show **A, then C**. A and B has the same count and time range, but it is wrong. If the request included only the first sentence of C, show that sentence in the input view. The full transcript can still show A, B and all of C in a separately labeled view.

The reporter in [VoxBento issue #1545](https://github.com/fossasia/voxbento/issues/1545) described a similar edge case: one omitted row appeared in the transcript view because it shared a cutoff timestamp with an admitted row. That's a reported reproduction, not an error-rate estimate.

## What to preserve

1. **Identify the exact source.** Associate the report and attempt with the source revision, audio track and language. Use stable row IDs within the source revision; a timestamp or displayed line number isn't an ID.
2. **Record the selection in request order.** Keep the ordered row IDs and any exact slices or edited text revisions. If the workflow sends several chunks, including overlaps, record membership for each request, not just the first and last row for the meeting.
3. **Check the boundary you can actually observe.** A selected draft buffer isn't proof of a request. Use authorized evidence of what the application sent to support a “Sent in request” label. Don't call it “received” without receiver evidence or “used by the model” without a way to establish that. A request ID alone does not establish the payload, and retries can move different text.
4. **Keep the audit private.** Use permission-checked source references and retention limits, not raw meeting text in routine logs. If exact evidence expired or was never collected, label the old input unknown rather than reconstructing it from the current transcript.

Test two rows sharing a time, filtering in the middle, partial rows, chunk overlap, changed text and a retry after a source revision. The report view should follow the exact attempt that produced the displayed report. Starting a fresh transcription won't prove what was sent last time.

For authorized video sources, [TubeText Any Video's output schema](https://apify.com/tubetext/any-video-podcast-transcript/output-schema) documents a plain transcript and timestamped sentences. These are source material. The downstream workflow still needs its own stable row references and request evidence. This is a static example, not a VoxBento integration or a live provider test.
