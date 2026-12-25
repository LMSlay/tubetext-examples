# Taobao/Tmall textile shortlist: fiber claims are not durability evidence

A listing can have a high seller score and many favorable reviews but still leave the selected variant's material, wear resistance, or final price unresolved. If the objective is an 80% or higher wool sweater, a useful shortlist distinguishes each evidence level instead of just sorting by ratings or price.

## Separate five evidence levels

1. **Listing claim:** preserve the Chinese title, available translation, item ID, shop ID, source and observation time. A keyword such as 羊毛 (wool) is a candidate signal, not a measured percentage.
2. **Selected variant:** obtain the exact color/size/material option and its fiber-content declaration from authorized seller or buyer records. Keep those records linked to the specific variant, not the whole listing. If the title says 100% and the particular label says 80%, retain both statements; do not resolve the discrepancy automatically.
3. **Review scope:** read the available review sample, including variant text and date when available. Count only observations you can attribute to the target variant; missing variant information remains unknown.
4. **Independent evidence:** if needed, check a legitimate lab report for the specific item or batch. A label, shop name, and reviewer statement do not constitute a laboratory result. Even confirmed fiber composition alone cannot establish how long a garment will last.
5. **Purchase conditions:** confirm current checkout price, shipping, returns and the chosen option separately. A listing's displayed price is not a verified variant quote.

## Fictional example

| Field | Candidate A | Candidate B |
|---|---|---|
| Title claims wool | 100% | 80% |
| Selected variant label (separate buyer record) | 80% wool | missing |
| Item-level favorable review figure | 98% | 99% |
| Review sample | 4, of which 2 match chosen option | unavailable |
| Matching reviews mention pilling | 1 of 2 | unknown |
| Independent fiber test | unknown | unknown |
| Wear-life test | unknown | unknown |
| Checkout price | unverified | unverified |

A is a candidate at the declared 80% threshold, pending label discrepancy clarification and any required verification. B needs selected-variant evidence first. Do not calculate a 50% product failure rate from one mention in two sampled reviews; neither the sample design nor users' complete experience is known. The 98% and 99% listing-level figures do not establish the selected variants' durability. Do not fill unknown test results with zero or declare either candidate safe or authentic.

## How TubeText can organize authorized records

The [Taobao/Tmall output schema](https://apify.com/tubetext/taobao-tmall-scraper/output-schema) documents item/shop identity, title and optional translated title, seller scores, and item-level review summaries. Optional public review samples can contain text, rating, date and SKU wording, with `reviewsComplete` false; these are not exhaustive review histories. The described variant data is unverified and `priceVerified` does not establish checkout price. The output does not certify composition, safety, authenticity, or lifespan. Join only separately authorized product-label/inspection records that match the item and variant; preserve missing values. Use permitted sources and your own authorized data, respecting platform terms and access restrictions.

For pricing, consult the [current pricing page](https://apify.com/tubetext/taobao-tmall-scraper/pricing) before any run. This is a static example, not an executed Actor result or a recommendation of any shop or item.

## Standards reference (checked 25 December 2026)

China's official standards catalog marks [GB/T 29862-2013](https://std.samr.gov.cn/gb/search/gbDetailedCNF?id=71F772D7F4A4D3A7E05397BE0A0AB82A) as the current recommended textile fiber-content identification standard. Its [2026 replacement](https://std.samr.gov.cn/gb/search/gbDetailedCNF?id=55B3892F9677336AE06397BE0A0A4BF9) was published on 2 July 2026 and is scheduled to take effect on 1 August 2027. A catalog reference to a standard is not evidence that an individual garment was tested or meets it.
