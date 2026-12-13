# Preserve recording order when transcripts finish out of order

Two transcriptions can both be accurate and still produce a misleading draft. If a correction finishes first, appending text as each job completes can make the original instruction look like the correction.

## Try a correction that finishes first

Use fictional clips. Record A: “Set the export label to bronze.” Then record B: “Use silver instead.” Make B finish first. Before A is ready, the draft should show which recording is pending. When both are available, it should show A then B, or a deliberately reviewed edit that leaves only the intended instruction. It should never send B then A simply because of completion order.

- **Assign order when you capture the clip.** Tie its slot to the correct draft and revision before starting transcription. The two clips can both start at 00:00; their local timestamps don't establish which was recorded first.
- **Keep pending input visible.** Check Send both while both clips are pending and after B is visible but A is pending. If someone chooses to send an incomplete draft, make the omission explicit and lock the version they reviewed. Don't block an unrelated draft.
- **Keep late results in their place.** Dropping a clip, editing its slot or sending a snapshot should not let a late result silently restore deleted content, overwrite newer edits or cause a second send. A duplicate result should not create a second slot.

[Taskdesk issue #2187](https://github.com/taskdeskdev/taskdesk/issues/2187) describes this failure and illustrates why a sorted preview isn't enough: some text may already be in the draft while other clips are still pending. The scenario above is a static acceptance check, not a reproduced app test.

For supported, authorized recordings, [TubeText Any Video](https://apify.com/tubetext/any-video-podcast-transcript/output-schema) documents draft transcripts and timestamps within a source. The receiving workflow still needs its own recording order, draft identity and reviewed send state. Reuse approved text when it meets the need; another transcription does not repair draft ordering.
