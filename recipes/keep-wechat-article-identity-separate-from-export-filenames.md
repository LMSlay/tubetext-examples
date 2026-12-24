# Keep WeChat article identity separate from export filenames

A Chinese-market research team may export licensed article text to a shared folder. If a long article title is shortened, punctuation is removed, or two publishers use the same headline, the filename is no longer a reliable key. A real [historical downloader request](https://github.com/qiye45/wechatDownload/issues/492) raised the long-title and punctuation problem in April 2026. Its maintainer increased the filename limit in version 4.6 and closed the issue in May. It is not an outstanding support request, nor evidence that TubeText lost any files.

## Use the dataset as the manifest

The [TubeText WeChat article Actor](https://apify.com/tubetext/wechat-articles-scraper) exposes `articleId`, `title`, `account`, `accountId`, `publishedAt`, `url`, `urlIsTemporary`, `status`, and text/Markdown fields in its [output schema](https://apify.com/tubetext/wechat-articles-scraper/output-schema). Do not treat a temporary discovery URL as a durable identifier. Save the original title unchanged in the manifest. The title does not need to be a filename.

For content you own or are authorized to retain:

1. Keep the exact nonempty article ID as the platform-scoped identity. Do not lowercase, truncate or normalize it. Two different IDs remain distinct even when titles coincide.
2. Record the original title, publication time, publisher, observation time, run/dataset identifier, URL and temporary-link flag separately. Publication time is not observation time.
3. Derive a short, ASCII-safe storage filename from the exact ID, not the headline. Keep the full ID-to-file mapping in the manifest. Microsoft [documents Windows filename constraints](https://learn.microsoft.com/en-us/windows/win32/fileio/naming-a-file), including reserved characters and names. Check the target filesystem and total path length.
4. If text is delivered, calculate its hash separately. A repeated ID with identical stored bytes can reuse the artifact. If bytes differ, retain a distinct observation/revision record rather than overwrite. A difference does not prove the publisher edited the article; extraction or normalization may have changed.
5. Missing ID, unavailable content or a non-`ok` status goes into a review queue, not an invented identity or a successful file count.

A safe deterministic storage name example (Python, static sketch):

```python
from hashlib import sha256

def artifact_name(article_id, markdown):
    if not isinstance(article_id, str) or not article_id.strip():
        return None
    if not isinstance(markdown, str) or not markdown.strip():
        return None
    identity = sha256(("wechat:" + article_id).encode("utf-8")).hexdigest()
    version = sha256(markdown.encode("utf-8")).hexdigest()
    return f"wx-{identity[:24]}-{version[:24]}.md"
```

Before writing, compare the **full** hashes and exact keys with the manifest; any shortened hash collision must be quarantined and resolved, not silently overwritten. Validate source status before calling the function. Do not publish stored article content without permission; retain only authorized materials and only as long as necessary. Keep the path rooted in the designated directory, never use a title or embedded path as a destination.

## Synthetic audit (not a live scrape)

| Observation | Expected |
| --- | --- |
| ID A, headline “Research / update?”, content V1 | file A/V1 |
| ID B, identical headline, identical content V1 | distinct file B/V1 |
| ID A, renamed headline, same bytes | same file A/V1, separate observation |
| ID A, content V2 | separate file A/V2 |
| Missing ID | review |
| Error or empty text | review |
| IDs `Abc` and `abc` | separate identities |

The manifest retains the original headlines even if the filename is short. A file can be locally present while its source link has expired; it is not proof of a current public page. Conversely, a successful run does not establish all articles from a publisher were collected. Keyword search and album collection have documented scope limits. Do not try to retrieve inaccessible content or bypass login/access controls.

The example uses invented values, not publisher content, and is independent of the Actor. The Actor does not automatically implement this local file-naming or version-ledger policy; the receiving workflow does. No Actor run or paid processing was performed for this example. See the [current pricing](https://apify.com/tubetext/wechat-articles-scraper/pricing) before running it.
