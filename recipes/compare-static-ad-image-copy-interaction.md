# Compare static ad image and message interaction

Five images under one ad set do not tell you whether the image or the message is responsible for disappointing results. The delivered audiences, impressions and budgets may differ, and the effect of a message can depend on which image accompanies it. Use a small comparison matrix before interpreting the results.

This is a fictional worksheet for authorized advertiser experiments, not an actual campaign or a claim about Meta's four-arm experiment support. No ads were created, bought or tested.

## Define two factors

Choose two distinct, approved images (`I1` and `I2`) and two approved message angles (`M1` and `M2`). Keep offer, landing page, CTA, audience eligibility, placement rules, time window, measurement event and attribution definition fixed. Record image identifiers and exact copy versions. Avoid other unrecorded creative changes. Use a measurement design that assigns audiences randomly to non-overlapping groups, with appropriate sample sizes and measurement windows. If the available experiment tool only compares two variants, run a properly designed one-variable comparison and do not assume separate tests are comparable across time or audiences.

Meta's [A/B testing guide](https://en-gb.facebook.com/business/measurement/ab-testing) explains that ordinary simultaneous campaigns can receive unequal delivery and that controlled comparisons isolate a variable. The [NIST factorial-design reference](https://www.itl.nist.gov/div898/handbook/eda/section3/eda35i.htm) explains why testing all factor combinations can estimate interactions. These principles do not guarantee a winning creative or remove the need to check measurement validity.

## Fictional matrix

The following counts are deliberately constructed to illustrate a crossover. The unit is a unique randomly assigned eligible person; the binary outcome is whether that person completes one pre-defined qualifying action during a fixed observation window. It is not a count of impressions, repeat events, clicks or platform-attributed purchases. In practice, use an authorized experiment report with the appropriate assignment denominators and consistent outcome definition, not inferred public ad engagement.

| Cell | Image | Message | Assigned people | People with one qualifying outcome | Rate |
| --- | --- | --- | ---: | ---: | ---: |
| A | I1 | M1 | 1,000 | 40 | 4% |
| B | I1 | M2 | 1,000 | 80 | 8% |
| C | I2 | M1 | 1,000 | 90 | 9% |
| D | I2 | M2 | 1,000 | 30 | 3% |

The paired descriptive contrasts, in percentage points:

- Message change with I1 held constant: B − A = +4 pp.
- Message change with I2 held constant: D − C = −6 pp.
- Image change with M1 held constant: C − A = +5 pp.
- Image change with M2 held constant: D − B = −5 pp.
- Difference of message contrasts: (D − C) − (B − A) = −10 pp.

Averaging the two equal-sized image groups gives 6% for I1 and 6% for I2. That aggregate masks the opposite directions within the two messages. Averaging messages gives 6.5% for M1 and 5.5% for M2; that does not make M1 universally better. The largest observed cell rate is C (9%) in this fictional example. Neither that rank nor the interaction is, by itself, a decision about statistical significance, causal certainty, return on spend or expected future performance.

## Keep the experiment separate from the creative inventory

Maintain separate columns for public creative metadata, approved image/copy version, experiment arm assignment, unique assigned users, unique outcome users, spend, time window and attribution. Do not populate private measures using public ad activity, run dates or visible CTAs. Missing denominator means the rate is unknown; zero outcomes with a known positive denominator means observed rate zero. If the treatment groups overlap or there is a material imbalance, investigate the design before interpreting the contrast.

When planning a real test, choose the outcome and minimum useful effect in advance, budget for adequate power, and account for multiple comparisons and interactions. Record the planned stopping rule and confidence intervals. Never treat a small or incomplete sample as proof of a factor's failure. If the business goal is profit, separately account for spend, revenue, fulfillment and other applicable costs; the fictional rate does not measure profit.

## Where TubeText fits

The [Meta Ad Library scraper](https://apify.com/tubetext/meta-ad-library-videos/input-schema) documents optional image, carousel and text creatives as well as video. Its [output schema](https://apify.com/tubetext/meta-ad-library-videos/output-schema) describes public creative metadata, copy, available image URLs, format and landing page. These fields can help build a versioned inventory of authorized materials. They cannot establish a competitor's private assignment, spend, conversion, or profit. The [Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) analyzes video creatives, not static-image experiment performance. The table and arithmetic above are a manual worksheet, not a built-in experiment feature or a tested Actor integration. Check source permissions, pricing, scope and coverage before actual use.

No media was retrieved or recreated, no paid Actor ran and no campaign result is represented here.
