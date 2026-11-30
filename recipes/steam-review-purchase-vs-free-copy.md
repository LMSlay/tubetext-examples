# Separate Steam purchase reviews from the free-copy disclosure

If a review export doesn't match a Steam store score, start with the population, not the positive percentage. [Valve’s review documentation](https://partner.steamgames.com/doc/store/reviews) distinguishes a reviewer's optional free-copy disclosure from whether that same account purchased on Steam. The store score counts qualifying Steam purchases, not key activations. A review from a key user can still provide useful feedback.

In a [TubeText Steam review export](https://apify.com/tubetext/steam-reviews-scraper/output-schema), keep `steamPurchase` and `receivedForFree` as separate nullable fields:

| Fictional review row | How to label it |
| --- | --- |
| `steamPurchase=true`, `receivedForFree=false` | Reported Steam purchase; no free-copy disclosure recorded |
| `steamPurchase=false`, `receivedForFree=true` | No Steam purchase reported; free copy disclosed |
| `steamPurchase=false`, `receivedForFree=false` | No Steam purchase reported; how the reviewer acquired it is not established |
| `steamPurchase=null`, `receivedForFree=null` | Purchase and disclosure both unknown |

For a **Steam-purchase sample**, start with successful review rows where `steamPurchase=true`. For **feedback analysis**, keep all relevant rows and group by the two flags without assuming a free copy bought a positive review. Don't count missing values as false, and don't infer price paid, refunds or sales from the flags. If you show a recommendation rate, state the denominator, date and language filters, and sample cap. A capped export still isn't Valve's store score, even after filtering to Steam purchases.

This is a static field-mapping example, not a live export or an audit of any game’s reviews.
