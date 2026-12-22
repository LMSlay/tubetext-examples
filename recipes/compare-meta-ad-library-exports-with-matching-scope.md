# Compare Meta Ad Library exports with the same filters

If an ad disappears from your export, record **not observed in this export**. That is not evidence that the advertiser paused it. The country used in a search is not a list of countries where the ad delivered.

Save the Page or advertiser, the archive ID, country searched, status filter, capture time, row cap and whether the export returns only newly seen IDs. Treat a blank row, a search error and an explicit inactive label as different observations.

| Fictional comparison | What you can report |
| --- | --- |
| An ad appears in a Germany historical search but not a U.S. active-only search. | The searches returned different results. The scopes differ; neither proves where the ad is running today. |
| An ad appears on Monday; an incremental export omits it on Tuesday. | The second export did not return it. A previously seen record may be filtered out. |
| The same archive ID is explicitly labeled inactive in a comparable capture. | Record the label as observed then. Do not turn it into a timestamp for the last impression. |

[Meta describes retaining ads targeted to people in the EU for one year](https://about.fb.com/news/2023/08/new-features-and-additional-transparency-measures-as-the-digital-services-act-comes-into-effect/). A retained record does not count as a currently running ad. Even [Meta's separate ad-account count of running or in-review ads](https://developers.facebook.com/docs/graph-api/reference/adaccount/) includes some ads that have not started serving. Use authorized delivery metrics if you need actual impressions.

[TubeText's Meta Ad Library export schema](https://apify.com/tubetext/meta-ad-library-videos/output-schema) labels `country` as the country searched. Keep that meaning in downstream spreadsheets. The examples are illustrative, not an Actor run or evidence of spend.
