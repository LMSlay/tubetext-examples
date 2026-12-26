# Compare video challengers under a fixed creative context

New creative can receive very different delivery from the incumbent video, particularly when a campaign mixes multiple videos, copy variants and audiences. A single aggregate conversion rate from that pool is not a controlled comparison of the videos.

## Keep asset evidence separate from experiment evidence

- Assign each exact video file or version an internal ID. Record its duration, opening idea, offer, product, visual treatment and call to action. Keep copy and landing-page versions separate. Do not assume two advertisements with similar opening frames use identical assets.
- Decide the comparison question before evaluating results: for example, replacing the opening video while holding text, offer, targeting, optimization event and other conditions constant. If more than one element changes, label the comparison as a combined creative strategy comparison, not the effect of a single edit.
- Record the actual experiment ID, arm assignment, dates, spend, exposure, clicks, event definitions, attribution settings and outcome counts from the authorized ad account. [Meta's A/B testing guidance](https://business.facebook.com/business/measurement/ab-testing?locale=en_GB) distinguishes ordinary simultaneous ad delivery from randomized, non-overlapping test groups with one variable changed. Validate eligibility, actual delivery and uncertainty rather than assuming all tests are decisive.
- For a dynamic creative pool, preserve the available asset and context breakdowns with their exact scope. If reporting does not identify the joint video/copy/audience combination, don't invent it from separate marginal breakdowns. If a video received too little delivery or outcomes are too sparse, mark the result inconclusive rather than automatically removing the video.

## Fictional example: why the pooled rate reverses

Assume the following invented counts use the same conversion definition and observation window. The two contexts below could be different copy/offer combinations. These are descriptive click outcomes, not randomized experimental data or real buyers.

| Context | Video A clicks | A conversions | A rate | Video B clicks | B conversions | B rate |
|---|---:|---:|---:|---:|---:|---:|
| Context 1 | 900 | 90 | 10% | 100 | 12 | 12% |
| Context 2 | 100 | 1 | 1% | 900 | 18 | 2% |
| Pooled | 1,000 | 91 | 9.1% | 1,000 | 30 | 3.0% |

Video B has the higher observed rate within both contexts, yet video A has the higher pooled rate because their context mixes differ. Neither observation establishes a causal winner: clickers are selected after ad exposure, the contexts were not randomized here and spend is omitted. Even equal total click counts do not correct the imbalance. A controlled comparison should use the experiment's predefined outcome and eligible population, not a selectively chosen conditional rate.

A December-to-January comparison also changes time and possibly the auction, offer and audience. Treat it as a different observation; a later improvement does not by itself identify which factor caused the change.

## Where TubeText fits

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) supports comparing public ad content. Its [documented output](https://apify.com/tubetext/video-ad-analyzer/output-schema) includes optional creative identifiers, ad text, video URL, hook description, angle, offer, claims, CTA and shot list. Use these as a content inventory; verify the exact asset and material claims yourself. A public creative identifier is not your experiment-arm identifier. The tool does not supply the private campaign's spend, random assignment, qualified outcomes, attribution or ROAS, and descriptive suggestions do not establish causality. Use authorized account reports for effect measurement. Applicable Start/fetching/analysis charges may apply.

Static calculations and hypothetical counts only. No ad account, paid campaign or Actor run was used in this example.
