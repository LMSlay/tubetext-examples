# Check Steam's positive-review count before adding a game to a catalog

“At least 100 positive reviews” is not the same as 100 reviews overall, one full response page, or a positive score label. Check the game type and the review count separately.

1. Confirm the candidate is a released base game from its store metadata. Exclude DLC and demos if the catalog allows only base games. [Valve's DLC documentation](https://partner.steamgames.com/doc/store/application/dlc) notes that a DLC can have its own AppID, so a valid ID alone isn't proof. A title-script filter is separate from the language readers used in their reviews.
2. Record the intended review cohort, including language, purchase type and off-topic treatment. In [Valve's current GetAppReviews documentation](https://partner.steamgames.com/doc/webapi/IUserReviewsService?l=english), the score summary includes `total_positive` on the first page when the review type is **All**. `num_reviews` counts returned rows for the current page, and `total_matching` counts matches for the query. Do not use either number as `total_positive` without establishing that it measures the exact same thing.
3. Save the app ID, date, cohort and actual positive count with the decision. An omitted summary or failed lookup is **unknown**, not zero. If the catalog gets its threshold from a verified summary, page through written reviews only when you also need examples or feedback analysis.

| Fictional candidate | Decision for the 100-positive rule |
| --- | --- |
| Released base game, 99 positive and 21 negative | Exclude: 99 positive. |
| Released base game, 100 positive, only 20 rows in the first page | Include: verified summary is 100. |
| DLC or not-yet-released listing with 500 positive in the input | Exclude under the release/type rule. |
| Released game, summary missing | Unknown: hold for a valid summary. |

[One open catalog request](https://github.com/Zean7272/GitOpdracht/issues/9) combines these conditions. [TubeText Steam Reviews](https://apify.com/tubetext/steam-reviews-scraper) can support a downstream review sample, not prove that the catalog is complete or that the sample row count is Valve's store-wide count. The examples are synthetic and did not run a paid export.
