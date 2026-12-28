# Share app-review theme counts with a client without sharing the raw reviews

A product consultant may need a handoff that contains the recurring issues and praise found in a competitor review sample, but not the reviewers' words or identity. Hiding the raw worksheet is not the same as removing it.

## 1. Keep the evidence and the handoff separate

Work only with review data you have permission to use. Keep the working evidence in a restricted location. Record the app identifier, store and storefront, collection time, date window, language setting, rating selection, sort and review cap. Do not infer a reviewer's residence from the storefront. Exclude diagnostic and summary records from written-review counts; preserve unknown or failed coverage separately.

The [TubeText review Actor output schema](https://apify.com/tubetext/google-play-reviews-ai/output-schema) documents separate review, app and insights rows, including written text, rating, date and developer reply fields. If using an already collected dataset, [Apify's export field selector](https://docs.apify.com/storage/dataset) supports an explicit list of top-level fields. A field list can reduce the working export but does not anonymize a free-text field. Optional insights can include direct quotes; do not copy that report unchanged to a client.

## 2. Report matching cohorts, not the contents of individual rows

Fictional example: the same Android storefront and date window, newest-first, target cap 100 written reviews per app. The usable text rows were 80 for app A and 60 for app B. The team classified each usable row once per theme.

| App | Sample | Theme | Matching review rows | Share of that sample |
| --- | ---: | --- | ---: | ---: |
| A | 80 | Login difficulty | 12 | 15% |
| B | 60 | Login difficulty | 9 | 15% |
| B | 60 | Clear onboarding | 18 | 30% |
| C | Unavailable | Not measured | — | — |

The different absolute counts for A and B describe the sample, not more login difficulty in A. A single row can have multiple themes; percentages across themes need not sum to 100%. A failed collection is not zero complaints. If a separate low-star sample was selected, label its star range instead of treating its share as the overall customer rate. Verify actual pricing and paywall behavior separately through authorized product inspection.

## 3. Build a new deliverable from aggregates

Use only the aggregate fields and general theme labels: no individual review text, title, name, profile, review ID, per-review timestamp, private client notes, or verbatim example quotes. Review theme labels themselves for identifying or unique details; combine or withhold unusually small or potentially identifying groups. No particular numerical threshold guarantees anonymity.

Create a fresh report from those values rather than sharing a working workbook with its raw rows simply hidden. Microsoft [documents the risks of hidden workbook content and metadata](https://support.microsoft.com/en-gb/office/collab-files/remove-hidden-data-and-personal-information-by-inspecting-documents-presentations-or-workbooks). Check the final file for hidden sheets, notes, metadata, embedded objects, links and raw-review attachments. For a PDF, inspect the printed pages and extractable text, too. Check the actual recipient and sharing scope. Keep a private reconciliation record only as long as needed.

This is a synthetic handoff example, not a live review collection, built-in report generator or guarantee of anonymization. See [sample versus AI report](app-reviews-ai-report-sample-vs-export.md) for denominator checks and the [current pricing](https://apify.com/tubetext/google-play-reviews-ai/pricing) before running any Actor.
