# Reconcile video-ad offer conditions with destination snapshots

**Use case:** A paid-media team reviews an ad promising an introductory price, a discount, or a free trial. The landing page may vary by market, selected product, device, time, or customer eligibility. A successful HTTP response is not proof that the buyer can redeem the advertised offer.

This is a static review recipe with fictional test cases, not a live campaign audit or a compliance certification.

## 1. Make the ad promise an evidence row

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) accepts advertiser references, supported video links or an ad-library dataset. Its [published output schema](https://apify.com/tubetext/video-ad-analyzer/output-schema) includes creative identifiers where available, offer and claims, CTA and scene/script information. Use those fields to locate the original creative evidence, then manually verify exact words, small-print conditions and timecodes against an authorized copy. Keep the original language with any translation. A model summary alone is not evidence that a claim was shown.

Preserve a separate record for each creative revision and offer: ad ID or your own stable revision key; product/variant; advertised amount and currency; introductory vs recurring price; discount basis; qualifying customer, quantity, plan, dates and time zone; destination URL as obtained from an authorized source; and the relevant text/frame/time in the ad. If a condition is not observed, mark it unknown rather than silently treating it as unrestricted.

The Actor's library routes can expose destination metadata, but the public schema does **not** promise a resolved destination chain or a verified local checkout. Do not interpret the advertiser domain, video URL, or requested ad-discovery country as proof of the actual click destination or buyer eligibility.

## 2. Capture destination evidence separately

For your own or explicitly authorized campaign, use its preview or platform URL-test function, not paid clicks. Capture the original destination and observed redirect chain, final domain/path and selected item/plan, market, currency, device, signed-in/customer eligibility state, and observation time. Keep page and checkout-preview evidence separate, including one-time charges, taxes/fees when disclosed, cancellation and renewal conditions. Stop before placing an order. Redact visitor identifiers and session tokens.

Google's [destination mismatch guidance](https://support.google.com/adspolicy/answer/16428020) identifies differences between final and expanded URLs as a possible disapproval reason. Its [landing-page test](https://support.google.com/google-ads/answer/6328603) helps check URL resolution but is not a comprehensive policy check. Background tracking and actual buyer navigation can differ; consult [parallel tracking](https://support.google.com/google-ads/answer/7650215). For Shopping, [price consistency guidance](https://support.google.com/merchants/answer/9773429) addresses discounted availability, product quantities and fee information. TikTok's [misleading-content guidance](https://ads.tiktok.com/resources/help/article/tiktok-ads-policy-misleading-and-false-content?lang=en) addresses inconsistent promotions and missing conditions between the creative and destination.

Do not extrapolate a US guest-session snapshot to a UK returning customer, or a December 24 page to an expired November offer. Don't use access-control bypasses. If a representative checkout or market cannot be observed legitimately, leave the row unverified.

## 3. Review the comparison, not just headline price

Fictional campaign examples (no real domains, orders or prices):

| Ad and intended context | Observed authorized destination/checkout preview | Review state |
|---|---|---|
| US, new customer, Basic monthly, $9 first month, then $19 | US new-customer Basic: $9 then $19, same terms | observed match |
| US, new customer, Basic monthly, $9 first month, then $19 | US new-customer Basic: $9 then $29 | renewal mismatch |
| UK, £9 first month until Dec 31 local time | US landing page, $9 first month | wrong-market / currency evidence |
| All customers, £10 off any item | UK returning customer: discount only on selected SKUs | eligibility mismatch |
| US, $20 off order ≥$100 through Dec 31 | US guest checkout blocked before code application | not observed |
| UK, £9 first month through Nov 30 | Page captured Dec 24 | historical state not observed |
| US, Basic subscription, $9 first month then $19 | Preview routes to a separate, unrelated product domain | destination review required |
| Get results in one week | Same statement on destination, no substantiation provided | wording matches; claim support unverified |

A comparison is valid only for the specified creative, time and buyer context. Equal numbers in different currencies are not equal offers. A matched landing-page phrase is not proof of claim substantiation, correct eligibility in all markets or legal compliance.

## Why the distinction matters

- In its [November 2025 Domestika ruling](https://www.asa.org.uk/rulings/domestika-inc-g25-1309531-domestika-inc.html), the UK ASA upheld a complaint about a discounted course ad with a trial/subscription requirement even though the advertiser described conditions on the destination and payment page.
- In its [September 2025 AliExpress ruling](https://www.asa.org.uk/rulings/alibaba-com-singapore-e-commerce-private-ltd-a25-1291727-alibaba-com-singapore-e-commerce-private-ltd.html), the ASA found an advertised shoe offer misleading; the advertiser attributed its inclusion to an IT error.
- The FTC [announced refund payments in December 2025](https://www.ftc.gov/enforcement/refunds/legion-media-refunds) totaling more than $27.6 million across 1,215,337 payments in a matter involving unauthorized charges and subscription enrollments. This is evidence of consumer harm and remediation, not proof of software purchases, ad-review savings, or returns from TubeText.

For each mismatched or missing observation, assign a human owner and review the creative and destination together. Track the subsequent decision separately from the observed mismatch. A creative analysis is one input to that process; it does not validate the final charge, measure ROAS, infer a campaign's spend, or guarantee that an ad platform will approve your campaign.

**Further reference:** [Actor pricing](https://apify.com/tubetext/video-ad-analyzer/pricing) and [input schema](https://apify.com/tubetext/video-ad-analyzer/input-schema). Actor Start, analysis events, extra video minutes and applicable Meta-fetch costs may be charged. This static example did not run an Actor or access checkout.
