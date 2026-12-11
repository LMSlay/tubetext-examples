# Tines: check that every Apify transcript dataset page arrived

If a Tines Story emitted an event, it may still have missed the end of the dataset. Check the raw page offsets before reporting success or passing subtitle rows downstream.

Start with an **existing, completed run** and its exact dataset. Do not start another transcription job to recover missing pages. In the [Apify dataset items request](https://docs.apify.com/api/v2/dataset-items-get), use JSON, ascending order, and explicit `offset` and `limit`. For the completeness check, do not enable response transformations or filters that can skip, split, or reorder records. Keep the dataset reference and credentials private.

[Tines pagination](https://www.tines.com/stories/docs/actions/types/http-request/#pagination) always sends the first request. The default formula makes ten requests, and the service caps one pagination run at 100. A combined event may include successful pages followed by an error response. Its existence is not a completion signal.

## Check the raw response first

- Check HTTP status and that the response body is a JSON array. Read the `X-Apify-Pagination-Offset`, `X-Apify-Pagination-Count` and `X-Apify-Pagination-Total` headers. Match header names case-insensitively. If your action does not preserve the headers, do not declare the dataset complete from that event.
- Starting at offset zero, require each returned offset to equal the next expected offset, each count to match the number of raw records returned, and the total to stay fixed. Advance by the raw count, not the number of usable transcripts. An empty page before the total, a repeated offset, or a changing total means the run is incomplete or needs a fresh check.
- Mark complete only when the contiguous raw count equals the reported total. Only then label the overall delivery complete; filtering out failed or empty transcripts is a separate step.
- If a request fails or the request ceiling is reached, retain the first unverified offset and the exact dataset reference. Resume **reading the same dataset** from that offset, reconciling the saved prefix and total. Deduplicate any already delivered records by this dataset and raw position, rather than by transcript text. A changed dataset needs a new review.

| Offline fixture | Raw coverage | Expected result |
|---|---:|---|
| 10,001 rows, 100 per request, 100 successful requests | 10,000 | Incomplete; next offset 10,000 |
| 10,000 rows, same settings | 10,000 | Complete |
| 1,001 rows, default ten requests at 100 each | 1,000 | Incomplete; next offset 1,000 |
| 19 successful 100-row requests, then HTTP 429 | 1,900 | Incomplete; next offset 1,900 |
| First page repeated instead of requesting offset 100 | 100 | Incomplete; next offset 100 |
| Empty dataset, HTTP 200, with total and count both zero | 0 | Complete; nothing to deliver |

For large transcripts, Tines documents a 10 MB limit per page and a 100 MB limit for the combined event. Smaller pages or separately processed page events avoid depending on one large event, but still need the same coverage check. These are fictional response fixtures, not a tested Tines Story or a paid Actor run.
