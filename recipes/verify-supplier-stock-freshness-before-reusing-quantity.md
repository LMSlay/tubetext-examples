# Verify supplier stock freshness before reusing quantity

A feed returning HTTP 200 tells you the file was delivered. It doesn't tell you the supplier refreshed it, your parser accepted all its rows, or the destination applied the updates. Don't use one green check to cover all three.

1. **Record the source receipt.** Keep the supplier and offer key, source timestamp or revision when supplied, fetch time, and expected freshness window. A new fetch time for unchanged bytes does not prove fresh supplier inventory. If the source version is unavailable, report freshness as unknown rather than substituting the fetch time.
2. **Reconcile each stage.** Count rows expected when known, received, parsed, mapped to a destination SKU and successfully applied. Record rejects. Missing quantities and explicit zeroes mean different things. If a sync reports zero applied, distinguish a verified no-change reconciliation from an incomplete transfer or all writes rejected.
3. **Keep freshness and historical rates separate.** An observed-stock rate should state its lookback, sampling cadence and denominator. Report missed observations on their own. Do not fill unknown periods with the last known outcome just to produce a continuous trend.
4. **Separate competitor observations from owned stock.** Public availability seen via [TubeText Taobao/Tmall Scraper](https://apify.com/tubetext/taobao-tmall-scraper) is an observation, not an authoritative supplier quantity, nor evidence that a destination inventory update succeeded. For production updates, use your authorized supplier data and verify the exact destination result.

| Static receipt | Decision |
| --- | --- |
| Transport 200, source revision yesterday beyond agreed interval | Stale source, not fresh sync |
| New source file, quantity missing | Unknown quantity; no automatic zero |
| Explicit zero on verified same supplier SKU and cycle | Observed zero; verify destination if applying |
| 50 mapped rows, 0 applied, no write readback | Apply outcome unresolved; not successful sync |
| 8 observed in-stock, 2 observed out-of-stock, 2 missed | 80% of 10 observations; separately report 2 missed |

[Dorel's retailer availability case](https://go.rithum.com/rs/485-FSD-368/images/NA-Dorel-CS-Q42020.pdf#page=2) illustrates longitudinal use of availability data. The cases above are synthetic; no feed, inventory write, or paid Actor run was performed.
