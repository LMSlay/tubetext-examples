# Check whether a Google Shopping page offset returned new results

The request log can show `start=10` even if the response contains the same products as `start=0`. Count newly observed identities before claiming a price export covered a second page.

[SerpApi's Google Shopping Light reference](https://serpapi.com/google-shopping-light-api) documents `start` as a result offset and shows pagination metadata in its example. In [its public issue #4755](https://github.com/serpapi/public-roadmap/issues/4755), the vendor reported an audit in which changing that parameter still returned the first results. Treat this as a documented failure mode, not a claim about every query, account or provider.

## Check one query before collecting more pages

1. Keep the destination, currency, search text, device, filters, sort, and result block the same. Record each requested offset, capture time, response status, and whether a continuation was actually present.
2. Compare distinct product IDs within the product-list block. Do not use result position, translated title, or price as the identifier. If you are comparing merchant offers rather than products, use an offer identity for the matching seller and variant when available; do not merge those two levels.
3. Record both overlap and new identities. A reordered copy of the first page added no coverage. Partial overlap with new identities added only those new rows; it does not prove an exhaustive crawl.
4. On a repeated result, stop the bounded pagination test and label coverage unverified beyond the sample. An absent continuation or empty result does not by itself prove there are no more sellers. If IDs are missing, keep that comparison unknown rather than claiming zero new products.

## Offline example

These are synthetic IDs within a single query and result block. Relative positions are deliberately ignored. Nothing calls an API.

```python
def compare(previous, current):
    if not current:
        return ("empty response", None)
    if any(not x for x in previous + current):
        return ("identity missing", None)
    new_ids = set(current) - set(previous)
    return ("has new IDs" if new_ids else "no new IDs", len(new_ids))

seen = ["a", "b", "c"]
assert compare(seen, ["c", "a", "b"]) == ("no new IDs", 0)
assert compare(seen, ["c", "d", "d"]) == ("has new IDs", 1)
assert compare(seen, ["c", None]) == ("identity missing", None)
assert compare(seen, []) == ("empty response", None)
```

Use the tested result depth alongside the price comparison, and keep the capture time and source link. A public observation is not a checkout quote. Also [check that the offer links to the selected variant](google-shopping-canonical-vs-variant-click-url.md) before comparing final prices.
