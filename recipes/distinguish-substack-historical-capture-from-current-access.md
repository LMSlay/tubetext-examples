# Distinguish a Substack historical capture from current access

An article can retain the same identity and URL while its public visibility changes. Incremental archive collection is useful for detecting additions, but it is not necessarily a current-access audit.

[Substack's freewall help](https://support.substack.com/hc/en-us/articles/54386371692052-How-do-I-add-a-freewall-to-my-Substack-post) documents changing access on a published text post, including limiting full content to subscribers. Emails that were already delivered do not change. [Its paid-to-free help](https://support.substack.com/hc/en-us/articles/7737934503828-How-do-I-change-a-post-from-paid-to-free) explains unlocking a previously restricted post, including scheduled unlocks. These changes do not create a new article identity merely because availability changed.

## Maintain two evidence fields

Keep an authorized historical capture's article ID, URL, retrieval time, content hash and observed access label, alongside the *latest independently verified public access at its own observation time*. Do not let an old capture or a skipped ID populate the new access label. Use only material you have the right to access, retain and share; past accessibility does not establish present permission to publish or distribute the full text.

## Example reconciliation

Fictional article identities and access states. No article bodies are included.

| Post | Baseline capture | Next incremental run | Latest explicit public observation | Interpretation |
| --- | --- | --- | --- | --- |
| A | full at 09:00 | skipped historical full | no fresh observation | prior full; current unknown |
| B | full at 09:00 | skipped historical full | preview at 12:00 | same article, changed visible access |
| C | preview at 09:00 | rechecked, now full at 12:00 | verified full at 12:00 | previously known article unlocked, not a new article |
| D | full at 09:00 | old record copied by continuation | no fresh observation | preserved capture, current unknown |
| E | not previously captured | new full row at 12:00 | verified full at 12:00 | newly collected; not proof of recent publication |

The sample contains five distinct identities, four known from the baseline, and one newly collected. At 12:00 only two full public observations, one preview observation and two unknown current states are supported. Treat the two unknown states as unknown, not full or unavailable. A changed access label is not an edit timestamp. A newly visible old post should not be counted as a newly published post based on that observation alone.

## Fit with TubeText

The [Substack Research Archive listing](https://apify.com/tubetext/substack-research-archive) documents explicit `postId`, `contentStatus`, `retrievedAt`, `contentHash` and source URLs. Its incremental mode skips IDs already delivered as full text and rechecks previews; continuation can carry previous records into a later bundle. The labels describe the source response observed at collection, not perpetual access. If a workflow requires current availability, maintain a separate permitted current observation and check the actual public or authorized publisher view, respecting any restrictions. Do not attempt to bypass a wall or reveal formerly public content in a new export. Reused historical copies remain subject to access, retention and rights requirements.

This guide uses entirely fictional metadata. No Substack content, subscriber email, historical restricted article or paid Actor run was accessed.
