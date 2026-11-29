# Apify transcript exports: count dataset items before counting subtitle rows

An Apify dataset can store one item per video with a nested array of timed segments. If you export that array as CSV rows, the visible row count is not a cursor for the original dataset.

The [Get dataset items reference](https://docs.apify.com/api/v2/dataset-items-get) says pagination works on stored items even when `unwind` expands arrays. It also says `clean=true` skips hidden top-level fields and empty objects; it can return fewer rows than requested. It does not mean “successful transcripts only.”

## A three-item example

Assume the completed dataset contains a reviewable transcript for Video A with three segments, a Video B row marked error without segments, and a Video C transcript with two segments. Use a page size of two stored items.

- Raw page `offset=0&limit=2` reads A and B. Expanding A's three segments can yield three cue rows, and a missing segment field on B can preserve B's parent row. Neither three nor four is the next dataset offset.
- The next raw page is `offset=2&limit=2`, which reads C. If you advance by the number of expanded rows, you can skip C.
- If you export only a column that B lacks and suppress empty items, one visible result does not prove that the original dataset ended there.

## Keep a raw receipt and a separate export

1. Use the exact completed run's dataset ID. Read it in stable order without `clean`, a field projection or `unwind` for the reconciliation pass; check the API's pagination headers, not the length of a transformed CSV page.
2. Reconcile source IDs and per-item statuses against the submitted inputs, then expand just the usable segments into a second table with video ID and timestamps. Keep failed or missing inputs in the reconciliation, not in the subtitle count.
3. If an automation shows too few rows, read the original dataset before starting another Actor run. Keep diagnostic fields internal; don't include them in a public export.

This is a synthetic example. No dataset was read and no Actor was run.
