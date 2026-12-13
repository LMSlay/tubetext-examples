# Check missing or repeated transcript words at audio chunk boundaries

A repeated word in the finished transcript does not tell you which step caused it. The speaker might have said it twice, two overlapping chunks might each contain the same utterance, or an editor might have copied a line twice.

## Compare the same passage at each step

1. **Start with the original audio.** Verify its revision, audio track and language. Mark the reported passage on the source clock. If the process exposes actual chunk boundaries and overlaps, note those too. Sentence timestamps and editing cuts don't locate hidden processing boundaries.
2. **Compare the two raw drafts and the merged text.** Where raw chunks are available, map their local times back to the source clock. Check a few passages inside chunks, not just near joins. If the same faults also appear in the middle, the evidence doesn't isolate the join.
3. **Change only what the evidence supports.** Correct confirmed omissions and duplicates. Keep true repetitions in a verbatim transcript. Separate capitalization or punctuation changes from speech-content changes. Save the raw draft and the reviewed version with the relevant time ranges.

| Fictional observation | What to do |
| --- | --- |
| The audio contains “keep four copies” once; both overlapping drafts contain that same event | Keep one occurrence in the merged copy. |
| The speaker audibly says “no, no” twice | Keep both in the verbatim copy. |
| A raw draft has “not,” but the merge drops it | Inspect the merge and verify the original audio before correcting. |
| Neither raw draft contains “not,” or raw drafts aren't available | Verify the audible word; don't assign the cause to the merge. |

An [Utterlane user](https://github.com/Utterlane/Utterlane/issues/4) reported having to correct missing and repeated words. The report suggests chunking but does not isolate it. If the evidence shows an error but not a cause, record the time span and leave the cause unknown.

The [TubeText Any Video output schema](https://apify.com/tubetext/any-video-podcast-transcript/output-schema) documents a plain transcript and timestamped sentences for use as draft material from authorized sources. It does not expose the internal chunk boundaries or raw chunk drafts described here. Use existing approved text where possible; this is a static review example, not a live test or a claim that a particular model caused the problem.
