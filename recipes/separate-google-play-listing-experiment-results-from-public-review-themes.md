# Separate Google Play listing experiments from public review themes

An app's store listing experiment may show a better acquisition outcome for a new icon or description while recent public reviews contain more complaints. These are different populations. The reviews are valuable for investigating product or expectation gaps, not a substitute for identifying which experimental listing a particular reviewer saw.

[Google Play's experiment documentation](https://support.google.com/googleplay/android-developer/answer/12053285) describes configurable listing variants, eligible languages, audience allocation and distinct install, open and pre-registration metrics. Its experiment result uses the selected target, confidence interval and minimum effect setting. A review created while an experiment is active is not evidence of variant exposure. The [review resource](https://developers.google.com/android-publisher/api-ref/rest/v3/reviews) describes review identity, text, rating, device, locale and app-version fields, not a listing-experiment assignment.

## Keep the two reports separate

For your own authorized experiment results, preserve experiment ID, listing ID, exact change, eligible language, target metric, control and experimental audience, actual observation dates and reported outcome. A localized listing or localized graphic can have different eligibility from the default experiment. Do not assume every storefront impression is included.

For public reviews, preserve package ID, review ID, observed timestamp and scope, rating, original text and available app version. Deduplicate edits rather than counting repeated observations as new complaints. Record the text-sample limit and any missing version or language information. Keep a review's written language separate from the display locale or device language.

## Fictional example: one screenshot variant

These made-up aggregate counts are merely a descriptive arithmetic example, not a real Play Console export or a test of statistical significance.

| Report | Population | Outcome |
|---|---|---|
| Control listing | 1,000 toy observed opportunities | 100 installation events (10%) |
| Variant listing | 1,000 toy observed opportunities | 120 installation events (12%) |
| Public reviews in the preceding window | 50 unique sampled written reviews | 5 mention missing features (10%) |
| Public reviews during experiment | 60 unique sampled written reviews | 12 mention missing features (20%) |

The illustrative acquisition-rate difference is +2 percentage points (20% relative); the sampled complaint-share difference is +10 percentage points. Neither the sample nor overlapping dates attribute the 12 complaints to the variant. Some reviewers may have installed before the experiment, seen another language or updated from an older app version. If none of the 60 reviews carries a verified exposure assignment, the assigned variant counts are unknown, not zero complaints in the control or 12 in the variant. Do not infer a product retention or revenue effect from either observation.

If an authorized experiment result is inconclusive, retain that status rather than declaring a winner from public star ratings. Review complaints can guide separate QA or a listing-accuracy review: check whether the advertised feature exists and whether the app version mentioned supports it, without changing assignments or inventing a link between visitors and reviewers.

## Apply to public review exports

[TubeText Google Play review scraper](https://apify.com/tubetext/google-play-reviews-ai) documents public review collection and analysis. It does not supply private Play Console experiment cohorts, install counts, assignment or causal effects. Use the official developer report separately if you have authorized access, and export only the aggregate evidence needed for this comparison.

This is a static educational example; no experiment, review collection, product change or live test was performed. Related: [version and release date](google-play-review-version-vs-release-date.md), [review edits and new counts](google-play-review-edits-vs-new-review-count.md), and [language scope](google-play-reviews-compare-languages-in-one-country.md).
