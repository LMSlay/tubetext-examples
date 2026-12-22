# Do not compare Alibaba and Yiwugo image-match scores as probabilities

An ecommerce analyst starts with an authorized product photo and needs a shortlist of wholesale listings. The visual-search output is a retrieval aid, not a verified list of identical products.

One small [1688 sourcing experiment published by a data-tool vendor](https://everyinfra.com/en/blog/claude-code-1688-sourcing-yandex-market-margin) reported that only two of its five first-ranked hits were visually identified as the same product. It was a different source and a small selected set, not a benchmark of Alibaba.com, Yiwugo or TubeText.

## Understand your score

In the [TubeText Alibaba & Yiwu Supplier Finder documentation](https://apify.com/tubetext/alibaba-yiwu-image-search), the Alibaba.com source score is derived from its best non-sponsored visual-similarity match. The Yiwugo score instead reflects how consistently the first eight results identify the product category.

The two measurements have different meanings, even if their numerical values are close. They summarize a search for an image; they do not assign the same probability of an exact SKU to every returned listing. The documented low-confidence threshold is different for each source, too. Do not average those scores or use the same threshold across them.

## Fictional contact-sheet review

Imagine a target photo of a water bottle with a screw cap and a 500 ml capacity:

| Candidate | Source result | Review outcome |
|---|---|---|
| Bottle A | Alibaba image search score 0.88 | Same-looking body, capacity unknown. Needs verification. |
| Bottle B | Yiwugo score about 0.88 (7/8 on category) | Bottle category agrees, but this listing is 750 ml. Similar, not the target SKU. |
| Cap C | Alibaba returned accessory | Accessory only; exclude from bottle price comparison. |
| Bottle D | Another listing from either source | Cap, material and capacity confirmed in listing; candidate for further supplier verification. |

The first two source scores cannot establish that A and B are equivalent. Even the last listing is not proof of identical manufacturing, trademark rights, quality, available stock or final price.

## Practical handoff

- Choose the intended object and variant before initiating image search. If a frame or gallery photo has multiple objects, prepare a clean permitted image of the target and note its provenance. The Actor documents direct image URLs and dataset inputs; it doesn't promise automated isolation of objects in an arbitrary video.
- Keep source, input image, candidate URL, candidate rank, native score and documented match status. A score is not a human-assigned equivalence label.
- Add your own validation status: specification consistent, similar but different, accessory, or unknown. Preserve reasons rather than selecting the first returned listing blindly.
- Compare price and MOQ only after matching the relevant unit, specifications, currency, and quantity tier. A visual candidate with unclear specifications should not enter a calculated margin as identical stock.

Check [current fee rules](https://apify.com/tubetext/alibaba-yiwu-image-search/pricing) before deciding how many images and sources to search. A high-rank listing isn't a guarantee of usable results, and the source-level quality gate isn't proof of exact product identity.

The table is illustrative and contains invented products, scores and review outcomes, not a live Actor run or measured match rate. It is intended for manual shortlist review, not supplier certification or procurement authorization.
