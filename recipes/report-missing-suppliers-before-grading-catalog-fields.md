# Report missing suppliers before grading catalog fields

If 6 of 46 suppliers produce rows and 98% of those rows contain a price, “98% complete” is misleading. It describes field fill for the returned sample, not supplier coverage.

## Build an input receipt before merging prices

Keep one receipt per requested supplier or shop, even when it produces no usable rows. Use a stable input key rather than a spreadsheet row number. Keep the request scope and observed source total separate; preserve the time and surface for any source total. Reconcile the actual result set to the input list before displaying percentages.

| Report line | Denominator | Example |
| --- | --- | --- |
| Inputs with usable rows | Requested suppliers | 6 of 46 |
| Returned catalog rows | Reported scope for that exact supplier, if known | 60 of 760, bounded sample |
| Rows with a usable price | Returned rows in the stated sample | 98 of 100 |
| Confirmed empty, failed, missing receipt | Requested suppliers, separately labeled | 1 empty; 4 failed; 35 unknown |

These figures are illustrative. Do not sum varying measures or treat a confirmed zero and a failed fetch as interchangeable.

[TubeText Taobao/Tmall Scraper](https://apify.com/tubetext/taobao-tmall-scraper#batch-sourcing-coverage-and-exports) documents bounded shop samples and a separate per-input `SUMMARY`. The [Apify synchronous dataset-items endpoint](https://docs.apify.com/api/v2/actor-run-sync-get-dataset-items-post) returns rows, not that separate receipt. If using a rows-only export, label coverage unknown rather than inheriting a summary from another run. After a transport timeout, look up the exact run if identifiable before starting another potentially billable run.

## Static acceptance checks

- A planned sample meets the requested count: mark request satisfied, not necessarily the full catalog.
- A missing receipt next to a nonempty dataset: field statistics allowed, catalog coverage unknown.
- A confirmed empty supplier: keep its receipt, don't mark it as failed or drop it from the denominator.
- Rows are reordered downstream: compare stable keys and counts; reorder is not proof of data loss.
- Last week has 46 verified suppliers and this week has 6: flag a coverage break; don't treat missing suppliers as catalog deletions.

These are synthetic QA cases, not real catalog counts or an Actor run. The [Synchro Diffusion case](https://www.akeneo.com/customer-story/synchro-diffusion/) illustrates why distributors separate collecting supplier data from enriching individual records.
