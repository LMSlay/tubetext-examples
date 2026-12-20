# Keep a public reply separate from support resolution

A creator can acknowledge a comment without resolving the issue. A teammate can assign a case internally without replying in the thread. Keep these signals apart when turning comments into a support report.

1. **Label visibility before measuring.** A public export covers only what its source returned. [YouTube's moderation documentation](https://support.google.com/youtube/answer/9483359) says held comments aren't publicly visible unless approved. A comment absent from your public sample may be outside the sample or unavailable for another reason. Don't call it deleted, held, or never posted without direct evidence.
2. **Record actor and event evidence separately.** Use the public comment or thread reference and observation time. Mark a public owner reply only when authorship and its link to the thread are verified. If a private workflow is authorized, record its ticket or assignment separately. Never guess owner identity from wording.
3. **Define three measures.** Measure public acknowledgement from verified reply evidence; support assignment from the internal workflow; and resolution from its verified closing evidence. If one is unavailable, mark it unknown rather than carrying status across measures. A held-to-published transition is not a reply.
4. **Keep scope visible.** An export from [TubeText's comments Actor](https://apify.com/tubetext/youtube-tiktok-comments-api) can help identify themes in the sampled public comments. It isn't a moderation queue, support inbox, author verification service or SLA report. Don't mix private notes or personal details into a public report.

| Static evidence | Report |
| --- | --- |
| Verified owner writes “looking into it” | Public acknowledgement; resolution unknown |
| Ticket assigned internally; no public response verified | Assigned; public reply not observed |
| Comment not returned by a capped public sample | Visibility unknown |
| Held item gets approved and appears publicly | Publication change, not a reply |
| Technical issue tested and closed internally, no public follow-up | Resolved internally; no verified public follow-up |

[Atlassian's Sprout case](https://sproutsocial.com/insights/atlassian-customer-story/) describes using tagged inbox records and reply times to identify technical support bottlenecks, with internal handoffs as a separate operation. These are synthetic cases; no moderation action, Actor run or support SLA was measured.
