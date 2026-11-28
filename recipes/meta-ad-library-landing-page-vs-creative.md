# Group Meta Ad Library rows by landing page without losing creative variants

The same destination can appear on several ads. Conversely, the same opening can send people to several destinations. Keep **ad records**, **creative observations**, and **destination groups** separate.

1. Save the original export, capture date, country searched, advertiser page and Ad Library ID when available. If the same ID appears in two exports, keep both observations but don't count them as two different IDs. Don't substitute the destination for a missing ID.
2. Compare ad copy, CTA, format and the actual first few seconds of any video you are authorized to inspect. One destination is not evidence of one creative. A temporary media URL also isn't a stable creative identifier.
3. If you need a destination grouping, keep the raw URL and make a separate comparison column. Remove only parameters you have confirmed are tracking-only for your purpose. Keep parameters that could change the product, offer, locale or landing experience. If there is no destination, mark it unknown.
4. Label the scope. A public Library search depends on selected country/category and time; [Meta's Ad Library](https://business.facebook.com/ads/library) explains what it exposes. Counts in a saved export do not establish conversion, spend, or a winning creative.

## Fictional example

| Ad Library ID | Opening | Exported destination |
| --- | --- | --- |
| demo-01 | Screen recording | `https://example.com/demo?utm_source=meta` |
| demo-02 | Customer question | `https://example.com/demo?utm_source=instagram` |
| demo-03 | Screen recording | `https://example.com/demo?lang=es` |

For this example, the first two are two ad records with different openings and the same destination group if `utm_source` is tracking-only. Keep the third locale separate. This is a grouping rule, not a performance comparison.

The [TubeText Meta Ad Library output schema](https://apify.com/tubetext/meta-ad-library-videos/output-schema) documents optional `adArchiveId`, `adCopy`, `ctaText`, `landingPage`, `country`, and `collationCount`. Treat a missing count as unknown and don't add it to the number of distinct exported IDs: a group size isn't a count of extra rows in your file. This static example uses no live ads and did not run the Actor.
