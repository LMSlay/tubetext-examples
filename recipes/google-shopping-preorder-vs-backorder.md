# Separate Google Shopping preorders from backorders

A price can be comparable while availability is not. [Google Merchant Center](https://support.google.com/merchants/answer/6324448?hl=en) distinguishes a preorder for an unreleased item that accepts orders from a backorder for an existing item that is not currently available but still accepts orders. Both need an [availability date](https://support.google.com/merchants/answer/6324470?hl=en) in the feed. The date describes expected shipment availability, not a guaranteed doorstep delivery date.

| Fictional observed offer | What the seller says | How to record it |
| --- | --- | --- |
| New edition, $39 | Accepting orders; first shipment expected June 12 | Preorder |
| Existing edition, $34 | Awaiting restock; accepts orders, estimated shipment June 18 | Backorder |
| Existing edition, $38 | In stock, comparable destination and terms | Candidate for a buy-now comparison |
| Existing edition, $32 | Listing price visible; seller availability could not be verified | Availability unknown |

For a restock report, compare the same edition, variant, seller and shipping destination. Record the source label, expected ship date, time checked and whether you saw the seller page. If people are comparing purchase options for today, report availability alongside the total instead of treating every displayed low price as immediately actionable. A disappeared row is [not proof of a stock change](product-stock-missing-row-vs-out-of-stock.md).

[TubeText Google Shopping Scraper](https://apify.com/tubetext/google-shopping-scraper) can supply observed listing prices for a shortlist. A snapshot does not verify a seller's release or restock promise, checkout eligibility, or the merchant's private feed. Review [pricing](https://apify.com/tubetext/google-shopping-scraper/pricing) before running. TubeText Labs maintains the Actor. No live scrape, checkout, or product tests were used for this example.
