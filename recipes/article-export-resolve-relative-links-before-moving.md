# Keep links working when an article moves into a research archive

A relative link such as `notes.pdf` can point to the correct source on the web and a nonexistent file after the article is saved to a ZIP. Resolve references against the original page **before** moving the content. Keep the raw target and resolved address separately if you need to audit the export.

Use the original loaded page's document base. For an ordinary fetched page that has no base override, start from its final document URL after redirects, not an unrelated canonical URL, the feed URL, or the download folder. The [HTML standard](https://html.spec.whatwg.org/multipage/urls-and-fetching.html#document-base-urls) also defines the effect of a document's first `<base href>`.

| Synthetic input | Correct result |
|---|---|
| `notes.pdf` on `https://publication.example/p/season-one` | `https://publication.example/p/notes.pdf` |
| Same target with `<base href="/resources/">` | `https://publication.example/resources/notes.pdf` |
| `/about` with `<base href="https://docs.example/handbook/">` | `https://docs.example/about` |
| `#sources` on the first page with no base element | `https://publication.example/p/season-one#sources` |
| `notes.pdf` resolved after the move to `https://archive.example/downloads/season-one.html` | `https://archive.example/downloads/notes.pdf`, which is **not** the original target |

For a source link, preserve the resolved web address. Keep a fragment local only when you intentionally link to the exported copy and it contains a matching heading or anchor. Use a separate path for a file you explicitly included in the archive. Don't fetch links or attachments just because they appear in the document, and review unexpected destinations before publishing.

If you use [TubeText Substack Research Archive](https://apify.com/tubetext/substack-research-archive) for permitted public material, keep the source URL alongside any derived links. This guide checks five synthetic URL resolutions with JavaScript's `URL` constructor. It does not claim this Actor rewrites links, follow a live redirect, download a file, or run the Actor.
