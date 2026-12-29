# Separate Google Ads conversion dates from interaction-cohort CPA

Competitive video research and a performance report answer different questions. When comparing two creative tests in your own authorized account, keep the date basis of the spend and the attributed conversion credit aligned. Otherwise a newer creative can look better simply because conversions from an older cohort happened this week.

[Google Ads Help: Understand your conversion tracking data](https://support.google.com/google-ads/answer/6270625/) explains that the primary conversion columns refer back to the ad click, whereas the conversion-time columns group by when a conversion occurred. It also notes that conversion-time columns omit some store-related conversion types, that attribution credit can be fractional, and that reconciliation with another system may still differ. [Google Ads Help: conversion delay](https://support.google.com/google-ads/answer/6239119) recommends examining older date ranges (at least 30 days, longer if the conversion window is longer) to understand lag. [Google Ads API campaign fields](https://developers.google.com/google-ads/api/fields/v26/campaign) documents the conversion-date metrics; confirm your account's API version and supported report grain before using them.

## A fictional comparison

For this arithmetic example, pretend all credit comes from clicks, one qualifying action is counted per conversion, and batches are otherwise comparable. No real ad was served.

| Click cohort | Ad spend | Conversions occurring W1 | W2 | W3 | Eventual conversions attributed to cohort |
|---|---:|---:|---:|---:|---:|
| W0 (earlier) | Not provided | 2 | 0 | 0 | Not established |
| W1 | $300 | 5 | 3 | 0 | 8 |
| W2 | $200 | 0 | 4 | 2 | 6 |

The eventual **interaction-cohort** cost per conversion is $300 / 8 = $37.50 for W1 and $200 / 6 = $33.33 for W2. At the end of each cohort's launch week, only 5 and 4 of their conversions had arrived respectively, so the premature CPAs would have been $60 and $50.

By **conversion occurrence** week, the column totals are 7 in W1, 7 in W2 and 2 in W3. Dividing W1 spend by W1's seven occurrence-date conversions gives $42.86, and dividing W2 spend by W2's seven gives $28.57. Those are mixed-denominator ratios, not the acquisition CPA of the W1 or W2 creative cohort. W0's two conversion events are known here, but its full cohort total and spend are not.

## Before making a creative decision

- Export the exact ad or campaign identifiers, account timezone, spend period, conversion action definition, attribution model, report date basis and snapshot date. Keep the same definitions across comparison groups.
- Use interaction-based attributed conversions and corresponding cost for cohort efficiency. Mark recent cohorts as immature; revisit at an observation age supported by your conversion-window and lag evidence, including adjustments.
- Use conversion-occurrence totals to reconcile event arrivals against compatible CRM or analytics data; align action scope, timezone and reporting lag. Do not add the two date views together, coerce fractional credit to whole people, or treat an unavailable metric as zero.
- If campaign mix, bidding, landing page, audience, placement, or conversion action changed, label the comparison as observational, not a causal creative-lift result.

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) documents public creative research by brand/domain or eligible video links, with hook, angle, offer, CTA, script and shot-list fields. Keep a library creative ID, source, observed date and descriptive tags separately from your **own authorized** ad metrics. The public creative listing does not establish competitors' private spend, conversions, attributed CPA, ROAS, audience outcomes or causality. Do not assign another advertiser's revenue to a video because it appears in a public library.

**Scope:** Static educational example only. Twelve arithmetic assertions checked the fictional date buckets and ratios. No ad account was connected, no Actor was run, no campaign was launched and no performance, payment, or attribution outcome was independently measured.
