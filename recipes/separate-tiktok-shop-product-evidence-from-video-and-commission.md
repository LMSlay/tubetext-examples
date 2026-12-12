# Keep TikTok Shop product, video and commission evidence separate

If you're making a shortlist of US TikTok Shop products, use public listings to decide what to inspect. Use an exact video to review a creative claim. Use your authorized commerce reports to measure orders or commissions. Those are different records, even when they point to the same product.

| Question | Record to keep | Don't infer |
|---|---|---|
| What did the listing show? | Market, shop and product ID, observation time, currency, price, and SKU only if the detail record verifies it | A missing stock field means zero units; the displayed sold count is your orders this week |
| What did the video actually say or show? | Video ID or URL, exact reviewed version, timestamp, and separately recorded spoken or on-screen claim | The listing copy appears in the video; views mean orders; missing media means zero views |
| What orders or commission did I receive? | Authorized report, shop/account scope, date range/time zone, currency, order status and payment status | Gross orders mean cash received; a commission marked settled is a bank deposit |

## A small workflow

1. **Shortlist with public cards.** Save a row per product and observation time. Preserve quoted currency and keep unavailable fields as unknown. If comparing snapshots, record both timestamps; a change in the displayed sold count is not a count of verified orders in that window.
2. **Fetch details only for shortlisted products when you need SKU-level stock.** Match the exact variant. If a listing says $19 but you haven't selected a variant, don't attach that price to a specific SKU. If the detail row returns an explicit stock value of zero, keep zero; if missing, keep unknown.
3. **Review an authorized playable copy of the video.** Save the timestamp for each claim and label whether it was spoken or shown. If it is unavailable, leave video evidence blank; don't drop the product row or copy a listing claim into the video column.
4. **Measure commercial results from a separate report.** Compare the same account, market, range, currency and status. Track orders, settled commission and money received separately. If two records can't be joined by verified identifiers, keep them separate rather than matching titles.

**Fictional example:** A US product card shows $19 and a displayed sold count rising from 1,207 to 1,219. The selected blue SKU detail returns zero stock, the red SKU's stock is missing, and the associated clip can't be played. Report those observations separately: the card's count rose by 12, blue showed zero, red is unknown, and the video claim is unverified. Paid sales and commissions are unknown until you have the relevant authorized reports.

## Where TubeText fits

[TubeText TikTok Shop Data API & Scraper](https://apify.com/tubetext/tiktok-shop-product-scraper) covers **US public product data**. It is the listing and SKU evidence source in this workflow, not the source for your orders, creative claims or payouts. On the [Apify pricing page](https://apify.com/tubetext/tiktok-shop-product-scraper/pricing#all-events), the Free plan shows $1.50 per 1,000 product cards, $4 per 1,000 products with details and $0.00005 per start. For 1,000 successful events and one start, that's $1.50005 for card-only or $4.00005 for detail-only before credits and tax. These are hypothetical usage amounts, not measured bills.

See TikTok Shop's [Seller Center order reporting](https://seller-us.tiktok.com/university/essay?knowledge_id=7067468817090317) and [affiliate commission status guidance](https://seller-us.tiktok.com/university/essay?knowledge_id=2467877215749930) for the separate commerce lane. This is a static example, not a live scrape, a paid run, or a report from a real seller.
