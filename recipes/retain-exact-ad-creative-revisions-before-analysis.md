# Retain exact ad creative revisions before video analysis

A 30-second ad can be edited into several 30-second cuts. Two URLs can also refer to the same file. If you track only the ad ID, duration, or filename, a creative brief may point to the wrong hook, offer, or approved footage.

## Keep three records separate

1. **Asset revision:** a buyer-controlled revision ID, source file or authorized stable media reference, content digest when the file is available, aspect ratio, duration, language, and approval timestamp. A different export is a different candidate for review even if its duration is unchanged. A digest of video bytes does not cover external headline, CTA, destination, or placement settings.
2. **Ad/placement assignment:** platform, account-scoped ad ID, placement, asset revision, applicable copy/CTA, and observed assignment times. Store which source proves each mapping. A configured or approved assignment is not proof of actual delivery.
3. **Analysis and reporting:** input revision, analysis time, source/run reference, status, and extracted opening, offer, claim, CTA, and shots. Leave missing inputs unresolved. Keep delivery metrics in a separate table with their actual reporting granularity and date range.

Do not manufacture a revision ID from an ad ID or from a signed URL that expired. If the original file is authorized and available, use a content hash or a publisher's verified immutable version identifier. Otherwise label the mapping provisional. Do not download or retain media you are not authorized to use.

## Example: review a revised offer without losing earlier evidence

This is a fictional ledger, not an Actor run. All four available videos are 30 seconds long. Times are UTC; dates refer to the observed configuration, not proof of impressions.

| Ad | Placement | Observed from | Revision | Format | Review evidence |
| --- | --- | --- | --- | --- | --- |
| A10 | Feed | Dec 1 | R1 | 1:1 | Original offer, visible cap of $10 |
| A11 | Feed | Dec 2 | R1 | 1:1 | Verified same file, separate ad mapping |
| A10 | Stories | Dec 1 | R2 | 9:16 | Crop obscures a condition; verify the actual frame |
| A10 | Feed | Dec 8 | R3 | 1:1 | Same script length, changed opening shot |
| A10 | Feed | Dec 11 | R4 | 1:1 | Cap changed from $10 to $5 |
| A12 | Stories | Unknown | Unresolved | Unknown | Link unavailable; no match by duration |

Maintain four review targets, five confirmed assignment observations, and one unresolved row. Retain R1 and its prior approval as historical evidence rather than substituting R4. Do not carry forward R1's approval to R4. In this example R3 and R4 need separate analysis; R2 needs separate visual review even if its soundtrack is identical to R1.

If an authorized export reports $100 spend for A10 over December 1–15 and only a combined ad-level metric, do **not** assign $100 to every revision, divide by four, or allocate by duration. Record $100 once at ad level; the revision-level spend is unknown. A verified daily asset-level breakdown, where available, can support descriptive comparisons over overlapping dates, not a causal conclusion.

## Use TubeText for the content review step

[Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) documents direct `adUrls` and upstream `datasetId` inputs. Use authorized, accessible exact-version links; separate unresolved URLs before submitting. It returns AI descriptions of the opening, offer and its conditions, CTA, claims, and visual shots. Inspect the result status and source match; compare material claims against the source. Keep your own revision and assignment ledger. The public interface does not promise immutable per-placement version keys, proof history, complete platform delivery records, or per-revision performance attribution. Its documented duplicate handling is another reason to verify that every intended version actually returned its own applicable evidence.

For planning only, four separately billed short analyses at the published Free-plan price of $0.05 each would cost $0.20 plus the Actor Start event and any applicable fetching/other charges. Actual billed results depend on input, length, account pricing, and outcome; consult [current pricing](https://apify.com/tubetext/video-ad-analyzer/pricing). No run or fee was incurred for this example.

## Sources and boundaries

- [Meta Ad Set Activities reference](https://developers.facebook.com/docs/graph-api/reference/ad-campaign/activities/) documents creative edit and review events, with time-range parameters and pagination. These are modification events, not a guaranteed per-version impression timeline.
- [Motion's mixed creative documentation](https://help.motionapp.com/articles/2658240131-why-is-my-ad-showing-as-mixed-creative) explains that historical asset attribution can be unavailable and same-format reporting may revert to ad-level metrics. Do not recover missing detail by guessing.
- [Australian National Audit Office, 2024, Table 2.1](https://www.anao.gov.au/work/performance-audit/defences-management-recruitment-advertising-campaigns) describes an audit in which the buyer could not establish the placement count for 564 supplied images. Production inventory and delivered media are different evidence sets.
- [Australian National Audit Office, 2025, section 3.41](https://www.anao.gov.au/work/performance-audit/australian-government-advertising-november-2021-to-november-2024) describes concept and post-production audience testing. Content analysis is useful preparation for those evaluations, not a substitute for them.

The ledger and figures above are synthetic; this is a static workflow example. It does not demonstrate automatic asset capture, approval enforcement, ad delivery, or measured advertising results.
