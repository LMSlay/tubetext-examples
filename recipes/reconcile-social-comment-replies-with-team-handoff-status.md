# Reconcile public social comments with team handoff status

**Static example, not a live inbox integration.** A community manager may reply in the native YouTube interface while a teammate sees an open task in another dashboard. Conversely, a task marked reviewed may have been hidden, removed, or dismissed without answering a question. Do not confuse any of these with the customer's issue being resolved.

## Why this workflow matters

The City of Vancouver's [2013 Hootsuite evaluation, subsequently released through FOI](https://vancouver.ca/files/cov/Hootsuite_Enterprise_Records_May_2014.pdf#page=3) describes moving from a free trial to monthly paid use and identifies limitations on cross-department task assignment. This is historical buyer evidence, not current pricing. The [Dallas College December 2024 check register](https://www.dallascollege.edu/about/financial/reports/check-registers/2024-2025/2024-december-check-register/) records a $24,985.20 payment entry for Sprout Social on December 19; it does not establish which feature was purchased.

[Agorapulse's review guidance](https://support.agorapulse.com/en/articles/10441656-how-to-assign-and-review-items-in-the-inbox) confirms the specific synchronization problem: native replies do not automatically change its review state. Its [export guidance](https://support.agorapulse.com/en/articles/11197848-how-to-export-inbox-items-from-agorapulse) explains that CSV exports group replies under a parent, carry filters and item links, and are restricted to eligible roles and plans. Count rows as top-level items, not individual messages.

For general TikTok intake and sample disappearance, see [public questions versus the inbox queue](tiktok-public-comments-vs-inbox-queue.md). This worksheet addresses a narrower problem: a native reply and an internal review or assignment can disagree even for the same verified item.

## Two different sources of evidence

Use data only for accounts and content you are allowed to process under the platform's rules. For public audience research, [TubeText's YouTube & TikTok Comments API](https://apify.com/tubetext/youtube-tiktok-comments-api) offers raw comment rows or a summary of themes and reaction signals for supported video URLs (YouTube, TikTok, Bilibili, not Instagram). Preserve the sample coverage and time of collection. Replies are sampled on some YouTube threads, not sampled on TikTok, and Bilibili coverage is limited. The anonymous authorKey is regenerated per run, so never join people across exports with it. The documented output does not promise stable native comment IDs, assignment status, or a moderation audit log.

For operations, obtain an authorized owner-side export or native lookup. [YouTube's comment resource](https://developers.google.com/youtube/data/reference/rest/v3/comments) defines opaque native IDs and parent relationships; [commentThreads.list](https://developers.google.com/youtube/data/reference/rest/v3/commentThreads/list) describes visibility and authorized moderation filters. These are not customer support case statuses. Keep private exports within your organization; the example does not request private messages, new permissions, or personal identifiers.

## Handoff worksheet (fictional)

Store platform, account scope, post ID, native item ID (if verified), observation time, coverage, public reply evidence, owner-side inbox status, responsible role, and documented business outcome as independent fields. If the public sample has no verified native item ID, use the theme as an aggregate research input, not as an exact item match. Do not match on text, anonymous authorKey, or rounded timestamps alone.

| Fixture | Public reply evidence | Owner-side review / assignment | Business outcome | Next review |
|---|---|---|---|---|
| A | Native owner reply verified | Open / support | Unknown | Check native reply before any further action |
| B | Not observed, sample partial | Reviewed / none | Unknown | Check why marked reviewed; do not count as answered |
| C | Not observed, replies unavailable | Assigned / billing | Pending | Keep open for owner; assignment does not resolve |
| D | Native owner reply verified | Reviewed / support | Refund confirmed in authorized record | Mark resolved from outcome evidence |
| E | Two distinct verified native owner reply IDs | Reviewed / support | Unknown | Inspect context; multiple replies need not be duplicates |
| F | Similar text in two samples, no stable ID | Unknown | Unknown | Theme only; no item-level join |

For case E, duplicate delivery of one native reply ID is one observed reply, while two distinct IDs are two observed replies, not necessarily a mistake. For case F, even identical text on the same post is not proof of the same comment. Keep timestamps and source separately; a late export must not overwrite a newer verified state.

### Review rules

- Separate **observed reply**, **inbox reviewed**, **assigned**, and **resolved**. A verified owner reply does not prove that the customer received the requested service.
- Report unobserved replies as unknown unless an authorized, appropriately scoped native check verifies the state. A sampled export cannot prove that no reply exists.
- Deduplicate only exact, scoped, stable item IDs where actually available. Use source/capture time to retain observations rather than blindly overwrite; keep opaque IDs as strings.
- Use authorized, documented business outcomes for closure. For other rows, route evidence for human review without automatically sending another response.
- Compute counts only over the explicitly scoped fixture or export. In this toy set, one case has verified resolution, not a platform-wide resolution rate.

## Acceptance and limitations

Review the fictional rows against the rules above, including an incoming partial export, repeating the same reply ID, and distinct reply IDs. Source permissions, native reply coverage, cross-system identifier mapping and live synchronization need separate validation against an authorized account. No Actor, live inbox or reply API was executed for this example. Do not use the sample for bulk messaging, suppressing valid complaints, or estimating full platform-wide coverage.
