# A Steam review count is not a language-specific store score

**If two readers see different Steam review scores for the same game, check which language and cohort the store is showing before treating either score as a data error.** Steam's [Language-specific Review Score announcement](https://store.steampowered.com/news/posts/?enddate=1761086709) describes showing the score for a reader's primary language when there is enough data. The rollout describes games with more than 2,000 publicly visible reviews and at least 200 written reviews in at least one language. Passing a game-level threshold does not mean every language has its own displayed score.

## Example: one app, unequal language samples

Synthetic counts, not a Steam listing or Actor export. Assume 2,500 public reviews overall, of which these are three language counts:

| Language | Public reviews in example | What to do |
| --- | ---: | --- |
| English | 1,400 | Check whether the storefront explicitly labels the score as English. |
| German | 230 | Check the storefront independently; don't reuse the English score. |
| Polish | 70 | Don't assume a Polish score. You can still analyze the 70 reviews separately if that's the sample you actually have. |

Don't use a sample limit of 70 to prove that only 70 reviews exist. And don't use the 2,500 overall public count as the denominator for a Polish complaint rate.

## Keep three fields distinct

1. Record the storefront score **as displayed**, alongside its label, the reader language, the period shown, and when you observed it. If the page shows an overall score, label it overall rather than assigning it to the selected language.
2. Record the **review export** separately: app ID, review-language filter, date bounds, purchase cohort, other active exclusions, and the actual number of distinct rows. [Steam's review API](https://partner.steamgames.com/doc/store/getreviews) documents language and purchase filters; a filtered export isn't proof you've reproduced the store's displayed score.
3. Calculate your analytical rates with the matching sample denominator. Eighteen reports among 70 Polish reviews is about 25.7% of that synthetic sample, not a fraction of all Steam owners, and not a store score.

[TubeText Steam Reviews Scraper](https://apify.com/tubetext/steam-reviews-scraper) can supply public review rows for analysis. Verify the options in your export and the visible storefront label before comparing. This example does not run the Actor or estimate any game's actual rating.
