# Check exact-model search after an Amazon listing title change

A shorter title can make a model number less visible without removing it from search. Amazon's [Item name and Item highlights FAQ](https://sellercentral.amazon.com/seller-forums/discussions/t/302aaac6-6f2b-4d86-bcd2-36fe24f0e6cd) says both fields are search inputs and neither is prioritized over the other. That is not a guarantee for any query or rank.

## Compare one child ASIN on one marketplace

1. Save the exact child ASIN, its brand and model, and one important compatibility or size attribute. Keep the parent and sibling ASINs separate.
2. Compare Item name and Item highlights before and after the edit. Sellers can use their own Category Listings report to check submitted fields. Verify what the public product page displays separately; text can be clipped by screen size.
3. Run the same two queries before and after: the exact brand/model and the same broader category/compatibility phrase. Record marketplace, observation time and sampled pages. Mark exact child, sibling, other match and unresolved separately. Keep ads separate if the result identifies them; if not, don't call the set organic.
4. If an ASIN disappears in the sample, check the direct page for the exact child and repeat on a comparable surface. Report “not seen in the sampled results,” not “deindexed.” If the child does appear but compatibility differs, mark it not verified for that buyer need.

**Fictional example:** Model F17-B is moved from Item name into Item highlights. It still appears in the exact-model query, but the broad search surfaces sibling F17-A instead. Report the exact-model hit and the sibling substitution separately. Do not add them together as two matches or call the edit the cause of a ranking change.

For an optional public keyword snapshot, [TubeText's Amazon Product Search Actor](https://apify.com/tubetext/amazon-product-search-scraper/input-schema) documents keyword input. Use the snapshot to shortlist candidates; check the actual child page and seller records for attributes. This is a static checklist, not a live Actor test, a guarantee of exact-match search, or a claim to return a separate Item highlights field.
