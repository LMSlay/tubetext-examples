# Reconcile an Idealo offer snapshot with merchant availability

An unusually low comparison-site price should be a candidate to verify, not an automatically actionable purchase or repricing signal. If the seller's page has changed, the two observations can disagree even when the product identity is correct.

A [November 2026 shopping discussion](https://www.reddit.com/r/xboxDE/comments/1y9jsdg/idealo_wieso_wird_759_angezeigt/) describes a shopper questioning advertised console prices; commenters hypothesized distinct links or stock changes. None independently proved the reason. Idealo's [own FAQ](https://www.idealo.de/unternehmen) explains that sellers send offer data at varying update frequencies, so a comparison listing may temporarily differ from its merchant page.

## Separate the two clocks

Start with comparison-site data obtained through an authorized export or other permitted access. Existing users of [TubeText Idealo Price API](https://apify.com/tubetext/idealo-price-scraper) can use their permitted saved dataset. Respect source terms; this example does not propose automated merchant-page collection or bypassing access restrictions.

- Identify the exact product, variant, condition, market, and currency. Where available, preserve `productId`, `shopName`, `offerTitle`, `offerUrl`, `price`, `totalPriceWithShipping`, `deliveryTime`, and your observation time.
- Manually verify a shortlisted offer with the actual merchant, or use a merchant-authorized quote. Record the merchant verification time separately and confirm the seller, selected variant, price basis and availability for the intended location before comparing.
- Preserve the raw comparison price rather than overwriting it. A time recorded when your export was obtained is not the merchant feed's own last-update time.

The [published output schema](https://apify.com/tubetext/idealo-price-scraper/output-schema) does not promise a stable merchant offer ID, verified inventory, final checkout price, or merchant feed freshness timestamp. The product summary describes returned offers. Consult the [input limits](https://apify.com/tubetext/idealo-price-scraper/input-schema) before interpreting an omitted offer as a market change.

## Worked example: six invented observations

All rows use the same fictional marketplace product, market, currency and price basis, except where a mismatch is explicitly noted. Times below are imaginary UTC timestamps. No site or checkout was tested.

| Shop | Comparison at 10:00 | Merchant at 10:02 | Same item? | Outcome |
|---|---:|---|---|---|
| A | €320 | €320, purchasable | yes | matched at check time |
| B | €300 | €350, purchasable | yes | €50 discrepancy |
| C | €290 | price listed, purchase unavailable | yes | unavailable at check time |
| D | €280 | verification blocked | unknown | unresolved, not out of stock |
| E | €270 | €270, different capacity | no | excluded, identity mismatch |
| F | no offer returned: source error | no check | unknown | collection failure, not no inventory |

A is the lowest **verified matching observation** at the merchant check time, not necessarily the lowest available price in the market. B is still purchasable at its observed price; the €50 difference is not proof of a stale feed, manipulation, or final charged amount. C's apparent lower price should not trigger procurement. D and F stay unknown. If A's page has changed when you actually order, recheck it instead of assuming the old observation still holds.

## Report useful denominators

Of five returned offer candidates, two were confirmed as the same item and purchasable, one was confirmed unavailable, one had unknown verification, and one was excluded for wrong identity. There was also a separate failed collection. Track those counts, price discrepancies for verified matching items, and the time between observations. Only compare totals with identical cost components. Do not turn one failed fetch into an inventory outage, or automatically change a store's prices from an unverified comparison listing.

Use this as a review sheet; it is a static method, not live stock monitoring or a guarantee of price at checkout.
