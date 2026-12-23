# Verify a WeChat article export before handing it to a remote agent

A successful collection job is not the same as a readable file. When a research agent runs on a different machine, returning a local log directory is especially unhelpful. Check the records and the actual export independently.

*TubeText Labs. Static, AI-written workflow example for public articles you are permitted to retain. No live collection, PDF conversion, image download, or remote-agent integration was performed for this guide.*

## 1. Define the handoff

Keep the job identifier, the requested article links or search terms, and the result reference from your own authorized account. For a remote worker, use a result reference it is actually authorized to read; do not share credentials, private dataset links, signed URLs or session parameters publicly.

The [TubeText WeChat Articles API](https://apify.com/tubetext/wechat-articles-scraper/api) documents programmatic result access. In a workflow using asynchronous runs, preserve the run identifier and retrieve the corresponding dataset rather than relying on a log line. A terminal run status alone does not prove every input yielded a usable article.

## 2. Check each returned record

The [current output schema](https://apify.com/tubetext/wechat-articles-scraper/output-schema) lists optional fields such as `input`, `status`, `articleId`, `content`, `contentMarkdown`, `urlIsTemporary`, and `error`.

- For a text-export job, require `status=ok` and the requested nonempty body field.
- Count repeated article IDs as one article but keep each input association. A missing ID is unresolved identity, not permission to merge articles by title.
- Keep skipped, no-result, and error records separate. A missing input in a downloaded dataset is unverified; it is not proof that the source contained no articles.
- If the job intentionally requested overview data only, use a separate acceptance rule. A snippet is not a full article.
- If search returns temporary links or remote image references, preserve that distinction. Neither a returned Markdown string nor a link establishes offline image storage.

## 3. Verify the actual handoff artifact

Create your own small manifest after exporting. Example manifest fields: job ID, original input, stable article ID (when present), exported filename, expected byte count and SHA-256 of the UTF-8 body, observed byte count and digest after reopening the file, outcome. These are **consumer-side fields**, not additional Actor output fields.

For a plain-text or Markdown export of the exact body, a matching digest verifies the bytes you reopened against that body. It does not prove the body is complete or factually correct. If you intentionally transform the content, compare against the approved transformed representation instead, separately retaining provenance.

### Fictional acceptance example

| Returned record | File check | Handoff outcome |
|---|---|---|
| A, ok, text present | Exact matching bytes | Ready |
| A from a second keyword | Same article and same body | Repeat association; do not count another article |
| B, ok, text present | File left from an earlier body | Mismatch; not ready |
| C, ok, text present | No output file | Missing artifact; not ready |
| D, ok, empty body | No usable text | Missing body |
| Search E, no_results | No article expected from that record | No results; not a delivered article |
| F, ok, text present, no article ID | Bytes match | Identity unresolved; keep separate |

This deliberately small example has one verified unique identified article, one repeated association, two file failures, one missing body, one no-result record, and one identity-unresolved record. It is not an observed completion rate.

An offline check with invented strings reproduced the ready, mismatch and missing-artifact outcomes. No external system was exercised.

## 4. Report delivery rather than success alone

Return the manifest or a permitted result reference to the consuming agent, with counts of usable unique articles, unresolved identities, missing bodies, row errors and actual file-check failures. Do not describe a run as fully delivered until the consumer can read the expected output.

If you want PDF or a self-contained image archive, handle conversion and permitted image preservation as separate steps with their own verification. This Actor documents structured text and Markdown; it does not promise native PDF, local packaged images, or a fix to another downloader.

Relevant public discussions: [download success with only logs](https://github.com/qiye45/wechatDownload/issues/594) (21 Dec 2026) and [remote MCP result handoff](https://github.com/qiye45/wechatDownload/issues/570) (25 Aug 2026). These describe another tool's reported behavior, not TubeText failures or verified customer migrations.

Optional paid extraction: [WeChat Articles Actor](https://apify.com/tubetext/wechat-articles-scraper). Review the [current pricing](https://apify.com/tubetext/wechat-articles-scraper/pricing), including Actor Start and applicable optional features, before running. Respect author rights and access controls; never rerun or share restricted content merely to fill an export gap.
