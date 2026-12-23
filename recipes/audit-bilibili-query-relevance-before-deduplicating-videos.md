# Audit Bilibili keyword search relevance before deduplicating videos

When building a topic backlog, do not treat a video's position in Bilibili search as a human judgment that the video answers your research question. A video can appear for multiple queries while being useful for only one.

*TubeText Labs. AI-written static method guide, checked against public documentation on 23 December 2026. The rows below are invented. No live search, pricing test or Actor execution was performed.*

## 1. Define the job and keep the observed search data

Suppose your content team wants mechanical-keyboard reviews and desk-organization examples. These are different questions, even when the same video appears in both searches. Before collecting anything, define which topics qualify and what evidence a reviewer needs. A title that merely names a product is not automatically a review.

The [Bilibili Scraper input documentation](https://apify.com/tubetext/bilibili-scraper/input-schema) describes keyword search, a sort choice such as relevance or newest, a duration filter, and a cap per keyword. The [output schema](https://apify.com/tubetext/bilibili-scraper/output-schema) documents optional fields including `input`, `rank`, `bvid`, `title`, `description`, `tags`, and `publishedAt`.

Record the exact query, sort, requested cap and actual observation time in your own run record. Preserve returned row status, original position and video ID. If the same video appears under multiple queries, retain each observed relationship. If the position is absent, leave it unknown.

Sorting by relevance is a source ordering, not a relevance score you have independently validated. A no-login search is not proof of neutral rankings or absence of recommendations. A small or empty result set does not demonstrate that no matching videos exist. Do not reconstruct missing search ranks or bypass access limits.

## 2. Make relevance a separate review column

For each query-video observation, use explicit criteria:

- **Relevant:** available evidence supports the specific query goal.
- **Not relevant:** evidence shows it is outside that goal.
- **Unresolved:** evidence is insufficient to decide.

Check the title, description or other permitted source context as needed. A video can be relevant for desk organization but not for a mechanical-keyboard review. Do not assign a judgment solely from search position, views, or uploader popularity. Keep unreviewed results visible rather than quietly counting them as relevant.

### Fictional, manually labeled example

The symbols A–D are invented video identities, not valid Bilibili IDs. All six rows are illustrative observations from two hypothetical queries.

| Query | Original rank | Video | Example content | Review |
|---|---:|---|---|---|
| Mechanical-keyboard review | 1 | A | Switch and typing review | Relevant |
| Mechanical-keyboard review | 2 | B | Desk cable routing | Not relevant |
| Mechanical-keyboard review | 3 | C | My new setup | Unresolved |
| Desk organization | 1 | B | Desk cable routing | Relevant |
| Desk organization | 2 | D | Drawer organizing guide | Relevant |
| Desk organization | 3 | A | Switch and typing review | Not relevant |

There are six observations and four distinct video identities. Three observations qualify, two are excluded, and one is unresolved. The qualifying list contains A, B and D. Video B is excluded for the keyboard query and accepted for the desk query.

Do not renumber the mechanical-keyboard shortlist to claim it had three source results in scope. It has one confirmed match and one unresolved row among the three observed positions. Similarly, the desk query's two qualifying rows remain at positions 1 and 2.

A local check of these invented labels verified the observation count, distinct identity count, per-query ranks and three review categories. This is a data-handling check, not a test of Bilibili's search service.

## 3. Use two views for the handoff

**Search-observation view:** keep each query, rank, video ID and review decision, associated with the collection time and sort. This preserves why a candidate entered the backlog.

**Video-shortlist view:** group only the reviewed relevant observations by stable video ID, retaining the keywords and ranks for which each qualifies. If a returned ID is missing, keep that identity unresolved rather than deduplicating by title.

If you run further video-detail or transcript collection, choose the exact eligible video links instead of searching again and assuming the new result ordering matches. Any missing detail, inaccessible video or failed extraction needs its own recorded outcome. Do not infer a missing metric is zero.

## Source and access notes

The [PiliPlus search feature request #3702](https://github.com/bggRGjQaUbCoE/PiliPlus/issues/3702), dated 14 December 2026, describes unwanted personalized recommendations in search and asks for a different search mode. It is a user report about another client, not independent proof of how TubeText's search behaves.

Optional paid collection: [TubeText Bilibili Scraper](https://apify.com/tubetext/bilibili-scraper). Review the [current pricing](https://apify.com/tubetext/bilibili-scraper/pricing) before running, including startup and optional operations. This workflow does not provide an unbiased ranking, exhaustive search coverage, guaranteed relevance, or access to private data. Respect the original platform and content rights.
