# Audition the selected narration take before rendering

When one paragraph has several recorded takes, check the audio actually selected by the edit. A strong transcript match can still miss a changed number, a dropped “not,” or a clipped last word.

## Make a short review list

1. **Identify the cut.** For each paragraph, record the approved script revision, paragraph ID, source recording and revision, audio track, selected take, and source in/out times. Don't substitute the transcript timestamp or the final timeline position for source time.
2. **Play just that selection.** Put the intended script beside the words the reviewer hears. Listen first to the exact cut, then to each boundary with a little neighboring audio. That extra context is for review only; it isn't part of the selected cut.
3. **Keep mismatches visible.** Start with re-recorded, low-confidence, added, or omitted lines, then review the rest in order. If the selected audio changes the meaning, choose a verified alternate take or obtain explicit approval for a script change. Leave missing audio or ambiguous cuts unresolved rather than assuming they passed.
4. **Check the exported preview separately.** A passed audition verifies the selected source span, not the final output. Recheck the rendered words, order, and joins. A change to the source revision, track, take, or boundaries invalidates that span's earlier review.

## Example (fictional)

The approved line says “Set the timeout to **15** seconds.” The cut points to take B, which says “**50** seconds,” even though its automatic alignment score is higher than take A's. Don't approve the cut on score. Play take A and its two boundaries. If its audio says “15” and both edges are intact, update the selection, audition the new cut, and confirm that the rendered preview contains that same line.

**When a timed draft helps:** If you have permission to process the recording and it genuinely lacks usable timed text, [TubeText Any Video's output schema](https://apify.com/tubetext/any-video-podcast-transcript/output-schema) describes timed transcript outputs you can use as a draft. It doesn't choose your take or verify the edit; listen to the selected audio yourself. Keep private source audio within the tools you've authorized for it.

**Why this check matters:** This [public audition request](https://github.com/lmorchard/lmorchard-agent-skills/issues/18) describes having to render a full preview or play timestamps manually to check selected takes. It's a feature proposal, not a claim that the tool already implements this guide.
