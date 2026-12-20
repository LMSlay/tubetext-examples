# Keep ad offer records when deduplicating shared video

Two ads can use identical footage while showing different copy, calls to action and destination pages. Analyze the video once if it is the same capture, but keep both ad records so the offer comparison remains valid.

- **Video table:** one row by verified media identity or fingerprint, with capture date, observed shots and a reference to the analysis. If similarity is only inferred from a thumbnail, keep the relationship unverified.
- **Ad table:** one row per source ad ID plus the source, with observed copy, CTA, reported destination, placement if known and capture time. Link each to the media record only when the match is verified.
- **Destination evidence:** if you lawfully observe a landing page, keep its final URL, observed offer and time distinct from the reported URL. Do not infer a universal redirect or infer the ad actually delivered this page to all viewers.
- **Export:** when an analysis is skipped for a duplicate video, link it to the analysis row rather than copying another ad's offer into the skipped row. Treat absent destination or copy as unknown.

[TubeText's Meta Ad Library source output](https://apify.com/tubetext/meta-ad-library-videos/output-schema) documents ad-level identifiers and source fields. [Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) documents duplicate-video skipping; verify your actual output before assuming that a skipped row carries every ad-level field. This workflow is a downstream check, not a new feature claim.

| Static input | Report |
| --- | --- |
| Two ad IDs, one verified video, different product pages | One video analysis, two offer records |
| Same ad ID repeated in a crawl | One ad identity; separate captures if changed |
| Same reported URL, two observed split-test pages | Keep both observations and conditions |
| Grouping count is three; two ad IDs collected | Two collected; full group not verified |
| Second record omits its CTA | Unknown CTA, not copied from first ad |

[Flighted's Ando case](https://www.flighted.co/case-studies/scaling-ando-to-3-5-meta-ads-roas-in-30-days) describes a team testing different destinations without changing existing ad URLs. The examples here are synthetic, not proof of an Actor run or campaign performance.
