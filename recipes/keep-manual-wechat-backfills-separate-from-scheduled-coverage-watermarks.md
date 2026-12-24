# Keep manual WeChat backfills separate from scheduled coverage watermarks

When an editor manually adds an already-readable public article to a research archive, its presence should not cause the next scheduled collection to skip other articles. A [December 6, 2026 feature request in we-mp-rss](https://github.com/rachelos/we-mp-rss/issues/491) explicitly asks for this separation. Its author describes a fork implementation, but the upstream issue is in backlog.

This recipe addresses reconciliation of already obtained, authorized records. It is not a replacement feed collector and does not bypass quotas, access restrictions, or collection failures.

## Maintain two independent records

**Article catalogue:** keep one canonical record per verified stable article ID with publisher identity, publication date, observed link, retrieval status and provenance. When the same article is observed manually and through the scheduled source, retain both observations rather than creating a duplicate or silently overwriting the first content version.

**Scheduled coverage ledger:** for each authorized source, retain the last confirmed coverage anchor, scope, page evidence and a provisional run state. Manual imports do not advance the scheduled source anchor. A new anchor is committed only after the configured range has been verified against the old anchor, including outstanding failures. Treat IDs as opaque; do not derive chronology from an ID's characters.

### Fictional example

Assume the scheduled feed lists newest-to-oldest, and the previous fully verified boundary is article A. The names below are artificial identifiers, not numeric offsets or real WeChat IDs.

- Monday: scheduled coverage finished through A.
- Tuesday: an editor manually saves F from an authorized public link.
- Wednesday: the authorized feed provides G, F, E, D, C, B, A in that order.
- G is new. F already exists: add scheduled provenance to it and keep traversing. E, D, C and B are new. A is the old boundary.
- New catalogue records from Wednesday: five (G, E, D, C, B). F is not counted twice. The new coverage anchor G can be committed only after the full interval is confirmed.
- If a page between D and C fails, or an article expected in the interval cannot be identified, preserve verified rows but leave the range incomplete and the previous confirmed anchor A in place.

A bounded keyword search is not necessarily a chronological account feed. If using search exports, record per-query coverage instead of inventing an account-wide cursor. Keep unresolved observations in a pending list when the identity or source is missing.

[TubeText's WeChat article output](https://apify.com/tubetext/wechat-articles-scraper/output-schema) documents optional `articleId`, `accountId`, `publishedAt`, `status`, source link and text. Its [input documentation](https://apify.com/tubetext/wechat-articles-scraper/input-schema) supports public article links and bounded keyword/album requests; `skipAlreadyScraped` remembers delivered articles across the account. That setting is not an independently verified feed-coverage checkpoint. Save a separate ledger for your own authorized source and do not infer completeness from a deduplicated export or an empty result.

This is a static handoff example using fictional records, not an RSS integration, live Actor run, or claim of complete WeChat history.
