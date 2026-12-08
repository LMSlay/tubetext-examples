# Match App Store Connect replies to the review they answer

An App Store Connect review list can include both responses and storefront resources in the same `included` array. If you zip that array to the reviews by row number, a reply can end up under the wrong review. Apple's [review list endpoint](https://developer.apple.com/documentation/appstoreconnectapi/get-v1-apps-_id_-customerreviews) supports `include=response,reviewTerritory`. For each review, look at `relationships.response.data` and match the [response's type and ID](https://developer.apple.com/documentation/appstoreconnectapi/customerreview/relationships-data.dictionary/response-data.dictionary/data-data.dictionary) to the related object. [JSON:API](https://jsonapi.org/format/#document-compound-documents) specifies the compound document model.

Keep three cases separate: an explicit `null` response link, metadata that doesn't show the linkage, and a link whose object isn't in the received payload. Only a resolved response object with Apple's `PUBLISHED` state counts as published in this owner-side check. A pending object or unknown state doesn't count.

### Local example with fictional IDs

```python
def reply_states(doc):
    included = {(r["type"], r["id"]): r for r in doc.get("included", [])}
    result = {}
    for review in doc["data"]:
        rel = review.get("relationships", {}).get("response", {})
        if "data" not in rel:
            state = "unknown_linkage"
        elif rel["data"] is None:
            state = "no_linked_response"
        else:
            ref = rel["data"]
            reply = included.get((ref["type"], ref["id"]))
            state = reply.get("attributes", {}).get("state", "unknown_state") if reply else "linked_not_included"
        result[review["id"]] = state
    return result

def ref(i):
    return {"type": "customerReviewResponses", "id": i}

def review(i, linkage):
    return {"type": "customerReviews", "id": i, "relationships": {"response": linkage}}

sample = {
    "data": [
        review("review-a", {"data": ref("r1")}),
        review("review-b", {"data": ref("r2")}),
        review("review-c", {"data": None}),
        review("review-d", {"data": ref("r3")}),
        review("review-e", {}),
    ],
    "included": [
        {"type": "territories", "id": "r1", "attributes": {"currency": "USD"}},
        {**ref("r2"), "attributes": {"state": "PENDING_PUBLISH"}},
        {**ref("r1"), "attributes": {"state": "PUBLISHED"}},
    ],
}

expected = {
    "review-a": "PUBLISHED", "review-b": "PENDING_PUBLISH",
    "review-c": "no_linked_response", "review-d": "linked_not_included",
    "review-e": "unknown_linkage",
}
assert reply_states(sample) == expected
assert reply_states({**sample, "included": list(reversed(sample["included"]))}) == expected
print("PASS: published, pending, explicitly unlinked, unresolved, unknown")
```

The same five results survive reversing the array. The territory row intentionally reuses a fake ID to show why matching on the ID alone is unsafe. For a real audit use only authorized App Store Connect data, preserve the review IDs and filters, and follow pagination. Do not turn missing state into a zero or use the edit timestamp as the public publish time.

For comparison with public competitor feedback, the [TubeText App Reviews API](https://apify.com/tubetext/google-play-reviews-ai) documents public review text and developer replies for Google Play, not this private Apple relationship. Track reply coverage separately for each source that exposes it. TubeText Labs maintains the Actor; no account, live API or Actor was used here.
