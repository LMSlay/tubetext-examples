# Verify the exact ad variant before accepting a creative label

A report says a competitor's video opens with “20% off.” You can find those words in the archive group, but are they in that video? They might belong to a static card shown alongside it. A label can be plausible, repeatable, and still describe the wrong creative.

Use this checklist before putting a hook or offer in a creative brief. It assumes you already have permission to use the captures. The example is fictional; it does not describe an actual delivered ad.

## Keep one evidence record per observed variant

| Record | What to verify |
| --- | --- |
| Archive group and variant | Record the archive group and the specific card or clip you inspected. If the archive does not expose a stable variant ID, use an internal capture ID and don't report it as a platform ID. |
| Capture context | Keep the capture date, revision, language and placement when known. Keep “unknown” explicit; don't fill it from a sibling variant. |
| Claim and evidence | Tie a spoken hook to the audio at the stated time, an on-screen offer to the frame, and primary text to the captured copy. An offer on the destination page belongs in a separate field. |
| Review status | Record what a reviewer could check and what was unavailable. An unresolved template, inaccessible clip or disputed label stays unknown. |

Meta documents [text, image, video and other creative assets as distinct fields](https://developers.facebook.com/docs/marketing-api/reference/ad-asset-feed-spec/). An asset list doesn't tell you which combination a viewer saw. Meta also [requires prior permission for automated collection](https://about.fb.com/news/2021/04/how-we-combat-scraping/). Use authorized evidence or synthetic examples.

## Run one check before publishing a summary

Suppose group G contains an authorized video A and static card B:

| Evidence | Supported note |
| --- | --- |
| A, audio from 00:00–00:03: “Pack it in a minute.” | A opens with that spoken line. |
| B, visible card text: “20% off.” | B shows a 20% offer. |
| A, unresolved text template | A's templated offer is unknown. This does not prove A has no offer. |

**Reject:** “The video opens with a 20% discount.” None of the inspected evidence supports that statement. If you can verify only two variants, report the two you inspected rather than the whole campaign. Don't infer delivery, performance or viewer response from capture evidence.

Sample high-confidence labels as well as unknowns. Count distinct verified variants, not rows or repeat calls. For example, if classification and review cost $2.40 on 24 returned rows but only six distinct variants pass, the cost is $0.40 per verified variant, not $0.10 per row. With no verified variants, leave that cost undefined. These are illustrative figures, not a vendor quote.

## What the available fields can tell you

In a [published classification pilot](https://adapiguide.com/guides/classify-competitor-meta-ad-library), the authors compared text labels and reported unresolved catalog placeholders. Agreement across repeat classifications isn't independent proof of what the creative actually showed or said. The publisher [discloses a relationship with the service used](https://adapiguide.com/about#relationship).

TubeText's [Meta Ad Library output schema](https://apify.com/tubetext/meta-ad-library-videos/output-schema) documents copy, media and archive fields. Its [Video Ad Analyzer schema](https://apify.com/tubetext/video-ad-analyzer/output-schema) documents analysis fields such as hooks and offers. Use them as review inputs, not as proof of complete variant coverage, viewer delivery, checkout terms, or return on ad spend. If you can't match the label to the exact authorized capture, leave it out of the brief.
