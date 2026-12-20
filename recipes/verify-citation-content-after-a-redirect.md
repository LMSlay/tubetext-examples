# Verify citation content after a redirect

A link can return 200 after redirecting to a homepage, consent screen or unrelated post. For a research export, the test is whether the linked page still supports the cited statement.

1. Keep the original submitted URL, final observed URL, capture time and any publisher canonical URL as separate fields. A canonical tag can be a hint, not proof that two items share content. Preserve a stable source ID when verified.
2. Check the rendered export link and the final content separately. Match the title and a short cited passage or a verified stable ID in context. If the link works but the quotation is missing, mark the citation unverified. A verified alias can be recorded without overwriting the original.
3. Distinguish access and revision. If a page now shows only a preview, require appropriate access for further verification; don't mark it full or infer deletion. If an old, lawfully retained capture supports the quote, label it as a historical capture, not the present page.
4. [TubeText Substack Research Archive](https://apify.com/tubetext/substack-research-archive) documents public source-linked exports. Apply these checks to the exported links and evidence; do not assume every redirect or citation is validated automatically.

| Static evidence | Report |
| --- | --- |
| Old slug redirects; same verified source ID and quote | Alias, original link retained |
| 200 ends at site homepage; quote unavailable | Citation unresolved |
| Markdown contains a URL but renders a broken link | Export link fails; inspect rendered target |
| Current version has edited passage; kept authorized capture supports old quote | Historical capture only |
| Final page is a paid preview without the cited passage | Access/completeness unverified |

The [Harvard Law Review link-rot study](https://harvardlawreview.org/forum/vol-127/perma-scoping-and-addressing-the-problem-of-link-and-reference-rot-in-legal-citations/) shows why final HTTP status can't stand in for the cited content. These are static cases, not a live Actor run or legal determination.
