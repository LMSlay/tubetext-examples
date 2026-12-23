# Keep idealo shop-rating windows separate from all-published review counts

A shop's score and its displayed number of reviews can describe different periods. Multiplying them together may create a convincing but unsupported statistic.

On an [example German idealo shop page](https://www.idealo.de/preisvergleich/Shop/286835.html), the platform explains that its score and rating distribution use published ratings from the previous 180 days. The page separately shows the number of all published reviews and a six-month count in the history section. The platform also says it cannot guarantee that every review came from a customer who actually ordered. These are different measurements; neither is a verified transaction count. The displayed values can change over time.

This distinction matters for competitive-price research and sourcing: a user can choose a slightly more expensive offer based on perceived merchant quality. See [idealo's merchant guide](https://partner.idealo.com/de/idealo-academy/blog/verkaufsstrategien/shopbewertungen-bei-idealo). Do not apply historical direct-buy ranking rules described in that older guide to today's marketplace: it notes that direct buying ceased in 2022.

## Start with your actual data

The [TubeText idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper) documents offer fields `shopName`, `shopRating`, `shopReviews`, `totalPriceWithShipping` and `offerUrl` in its [output schema](https://apify.com/tubetext/idealo-price-scraper/output-schema). The schema does not label the rating period, count period or buyer-verification status. Keep the raw values; don't assume these are all-time ratings, recent rating counts, or reviews of a particular marketplace seller. Its readme explains marketplace offers are identified by marketplace name, not individual sellers.

If a permitted independent shop-page check matches the same merchant, market and observation period, capture the score window, the number of ratings for that same window if explicitly supported, and the separate displayed all-reviews count. A six-calendar-month chart is not automatically an exact 180-day denominator. Do not combine different cached observations or guess a merchant identity from a similar name.

## A static example

All shops and amounts below are invented. Extra scope fields are downstream annotations, not Actor output. Assume the scores for A, B and C have been independently confirmed to refer to the past 180 days; only B and C have counts explicitly verified for the exact score window.

| Shop | Score | All-published count | Same-window count | Treatment |
| --- | ---: | ---: | ---: | --- |
| A | 4.8 | 1000 | unknown | recent score, sample size unknown |
| B | 4.6 | 200 | 32 | recent score with matching count |
| C | 4.9 | 10 | 2 | recent score with small matching count |
| D | unknown | 90 | unknown | score missing |
| E | 4.9 | unknown | unknown | score and count scope unverified |

Only B and C have the evidence needed even to describe a rating with a matching sample size. Their rounded averages are not individual observations: B's 4.6 × 32 is not an exact sum of stars. Do not compute a confidence interval or weighted ranking from rounded averages and an incompatible count. A's 1000 all-published reviews do not imply 1000 recent ratings. D has no observed score; don't replace it with zero. E's unsupported window cannot be labeled a recent score. High rating and count do not guarantee fulfillment, returns, or quality.

## Keep the decision record

- Record merchant identity (or unresolved marketplace seller), product/market, source URL, retrieval time and raw score/count.
- Preserve each scope: score window, all-published review count, same-window count, verification status. Use null for unverified values.
- Compare offers on product and delivered price separately from merchant rating evidence. Additional shipping, return, and product-condition checks can still change a purchase decision.
- Do not treat a change in a cached rating as a confirmed event; compare fresh, same-scope observations. Do not infer verified purchases from public review totals.
- Reuse an existing export where possible. This is a downstream review pattern, not a promise of merchant verification or a live Actor test. See [current pricing](https://apify.com/tubetext/idealo-price-scraper/pricing) before a new paid check.
