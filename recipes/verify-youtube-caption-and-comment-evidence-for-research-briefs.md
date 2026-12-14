# Verify YouTube captions and comments used in a research brief

A caption and a viewer comment can point to useful material, but they answer different questions. A caption can help you find what the creator said. A comment can tell you what one viewer reported. Neither automatically proves a policy, a product limit or a claim about the audience as a whole.

[This public workflow request](https://github.com/guohaonan-shy/harold-skills/issues/767) describes combining transcripts and sampled comments for research briefs. Treat the result as a collection of leads until each statement has the right evidence.

| What the brief says | Evidence to retain | What not to conclude |
|---|---|---|
| The creator said a feature had changed | Video URL and revision if available, verified playback timestamp, and enough context to retain any exception | That the creator's statement is current or correct |
| Viewers reported difficulty with the new feature | Video URL, retrieval date, sort order, cap, and examples that include disagreement | That all viewers had difficulty or that the top comments represent the audience |
| The current rules require a particular step | The independent primary policy, its effective date, and the relevant region, version or account type | That agreement between a caption and several comments makes the claim official |

## Review before publishing

1. Open the video at the cited position. Compare the words and the surrounding context with the caption. Verify the track language; an auto-generated or translated subtitle is a lead, not a verbatim quotation until checked. If playback is unavailable, say that the statement could not be independently verified.
2. Label comments as reports from the retrieved sample. Preserve the query order and the date. Save a native comment link when available and appropriate, or label the evidence as video-level instead of inventing a link or identifier. A comment tool may return only top-level records or a selected window. Google's [comment thread documentation](https://developers.google.com/youtube/v3/docs/commentThreads) distinguishes the thread from a complete set of replies.
3. Check official facts separately. If a caption says a form is required, look for the current form instructions and any exceptions. If those are unavailable, attribute the claim to the video rather than stating it as a rule.
4. Keep the source list next to the brief. For each assertion record its type, URL, date or playback timestamp, scope and a status: verified, attributed, or unknown. Avoid publishing unnecessary personal details or using a viewer's experience as a testimonial without permission.

**Static example:** One old tutorial says a step is mandatory. Two top comments say they skipped it. If the current official documentation says it applies only to one plan, report that rule with its scope. Keep the video and comments as historical or anecdotal context instead of combining them into a vote.

Reuse already available authorized captions and comments when they meet the evidence requirement. A missing timestamp or clipped discussion is a reason to check the source, not automatically a reason to pay for another full scrape or transcription. This checklist does not assert tool output completeness or representativeness.
