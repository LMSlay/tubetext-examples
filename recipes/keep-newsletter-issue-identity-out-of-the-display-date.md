# Keep newsletter issue identity out of the display date

A publisher can send two issues on the same day, correct the title after sending, or display a Sunday date for an issue that was sent on Monday. None of those is a safe reason to delete or overwrite an archived issue.

[Cassidy Williams's Buttondown-to-Astro archive](https://cassidoo.co/post/static-newsletter-archive/) is a concrete example: the publisher used original issue IDs and source links, normalized dates for display, kept alternate-date redirects, and excluded private and premium material. This is her own migration, not a compatibility guarantee for other ZIP or Markdown exports.

**Keep four fields separate:** publisher and stable post ID (when verified), authoritative URL and observed aliases, publication timestamp with timezone, and an optional display date. If identity is missing or two aliases conflict, quarantine the match instead of guessing from headline or date. Preserve original source links in the archive so a reader can check a quotation.

**Track revisions and access separately.** A changed public slug can be a redirect; a changed capture can be an edit or a different access view. Keep capture time and a content fingerprint or revision record when available. A 200 status and long body do not establish full public text. Label preview, full public content, and unverified scope separately; do not replace previously verified material with a partial capture silently. Apply any usage or retention requirements to your own archive.

[TubeText Substack Research Archive](https://apify.com/tubetext/substack-research-archive) documents public research exports and separate preview classification. This checklist does not claim it imports into Astro or Buttondown or accesses private issues. See the Store instructions for API setup and permissions before planning unattended use.

| Static case | Expected result |
| --- | --- |
| Two source IDs share a display date | Keep both |
| Changed slug redirects to the same verified source ID | Keep old URL as alias |
| Same ID, later corrected public text | Keep revision metadata; not a new issue |
| 200 response returns a paid preview | Preview, not full |
| A second fetch returns a shorter, unclassified body | Keep new capture unverified; don't silently overwrite |

Static examples only; no live Actor run or migration was performed.
