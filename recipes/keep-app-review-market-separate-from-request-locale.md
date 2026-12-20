# Keep app review market separate from request locale

An English review returned for a US storefront request is not proof that its author is a US customer. The same review can appear in multiple storefront queries. Counting it once per query in a regional chart inflates both volume and confidence.

1. **Keep request provenance.** Record store, application ID, requested country, language, filter, and retrieval time. Those fields tell a teammate how you obtained the result. They do not describe the author.
2. **Keep the row's actual evidence.** Store returned review language if supplied, whether the displayed text is translated, and any source-native reviewer market with its documented meaning. If the source does not supply it, mark it unknown. A market is not necessarily physical residence.
3. **Count cohorts on the right field.** A storefront visibility report can count appearances by request and label them that way. A regional feedback report needs verified row-level territory; publish an unknown bucket. If a native ID is verified, deduplicate with store and app identity, but retain every query in which it appeared. Without one, don't force a merge on text alone.
4. **Separate source surface from product coverage.** [TubeText App Reviews](https://apify.com/tubetext/google-play-reviews-ai/input-schema) documents country/language inputs for App Store and Google Play. This checklist does not claim Chrome Web Store or Microsoft Store support, or guarantee row-level market attribution.

| Static result | Report decision |
| --- | --- |
| US and AU requests return the same native review ID | One review, two query appearances |
| Requested language English, English text, no market | Language observed; market unknown |
| Requested market US, verified row territory CA | Keep both fields; don't overwrite CA |
| Two reviews have identical short text but no native identity | Do not assume they are one reviewer |
| AU request returns no rows after an upstream error | AU visibility unknown, not zero market feedback |

These are synthetic examples, not a live Actor run or proof of either store's backend behavior. An [open scraper discussion](https://github.com/JoMingyu/google-play-scraper/issues/234) illustrates the risk of drawing geographic conclusions from overlapping requests.
