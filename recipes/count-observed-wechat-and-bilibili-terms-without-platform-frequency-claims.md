# Count observed WeChat and Bilibili terms without claiming platform-wide frequency

For a research brief or brand-monitoring spreadsheet, a keyword match, a document containing that phrase, and the total occurrences of the phrase are three different measurements. For example, a published [WeChat cross-sectional study](https://www.frontiersin.org/journals/public-health/articles/10.3389/fpubh.2025.1666853/full) screened 196 retrieved items down to 125 eligible articles; it excluded 61 duplicates and retained the earliest published version among duplicate texts. That specific search and eligibility workflow is not a complete archive of WeChat.

## Record scope first

- Fix the query set, source, sort mode, collection window, cutoff, observed-at time and returned row count.
- Save a permitted source link and original-publication timestamp when available. Keep duplicate source links for provenance, but count identical content once when the question is unique content coverage. Do not assume the earliest *observed* copy is the actual original.
- Count title, description, complete article text and observed comment text separately. A title and its Markdown body are not two independent articles. Do not include UI labels, link URLs or generated summaries in the source-text count.
- Use an explicit lexical rule: here the non-overlapping literal phrase `便携咖啡` in simplified Chinese. Different spellings or translations need a separately specified matching rule. A phrase mention alone does not imply endorsement, a sale or purchase intent.

## Static examples (fictional data)

### WeChat article body observations

| Source label | Body text | Literal occurrences | Inclusion |
|---|---|---:|---|
| W1 | 便携咖啡 便携咖啡 冲泡 | 2 | unique body |
| W2 | 便携咖啡 便携咖啡 冲泡 | 2 | duplicate body |
| W3 | 滤杯 选购 | 0 | unique body |
| W4 | unavailable | unknown | not readable |

Four input records; two distinct readable article bodies after content deduplication; one of those two bodies contains the phrase; two occurrences within those bodies. The unavailable body is **not** a zero. If studying circulation rather than distinct content, report the two observed copy links separately, not as two independent original posts.

### Bilibili video observations

| Video label | Title | Description | Observed danmaku |
|---|---|---|---|
| V1 | 便携咖啡 | 滤杯 便携咖啡 便携咖啡 | 好用; 便携咖啡 |
| V2 | 户外滤杯 | 便携咖啡 | observed empty sample |
| V3 | unavailable | unavailable | not collected |

One of two readable titles contains the phrase. Three literal matches appear in the two readable descriptions, and one of the two observed danmaku records contains it. V2's empty sample does not establish no danmaku on that video; V3's unavailable data stays unknown. If V1 appears for two search queries, retain both discovery paths and use the same verified video identity once within the chosen deduplicated metadata sample. Do not conflate comment rows with unique people.

## Use documented exports

- [TubeText WeChat Article Scraper](https://apify.com/tubetext/wechat-articles-scraper/output-schema): title, account, article URL, publication date, body and image links where available. The full-text option and article type matter. A temporary search URL or missing body needs its own status; neither proves an article is deleted. Only use permitted public content, and do not collect or republish entire protected articles merely for ranking.
- [TubeText Bilibili Scraper input](https://apify.com/tubetext/bilibili-scraper/input-schema) documents a 1,000-video keyword ceiling, selectable sorts, limited top comments (up to three for anonymous visitors), and optional danmaku up to 3,000 per video, with newest items retained before time sorting. [Output](https://apify.com/tubetext/bilibili-scraper/output-schema) includes input, rank, BV identity, title, description, text samples and collection time. The published fields do not establish an exhaustive, random corpus or full coverage of every video part. If exact part/time matters, validate the part separately; see a [December 2026 public CLI issue in an unrelated project](https://github.com/jackwener/bilibili-cli/pull/42), where a proposed fix for part mismatches remained open. Do not treat that as a tested TubeText defect.

Report the denominators, excluded and unknown records, and match definition with each statistic. A selected search corpus or recent-comment sample cannot support platform-level market share, user prevalence, or an unbiased comparison between platforms. Keep the original sources accessible for a human reviewer without exposing commenters or private account data.

This is a synthetic example, not a live run, revenue result or verified platform-wide sample. Sources checked 2026-12-23.
