# Why a filtered Apify export changes after upgrading the JavaScript client

When you iterate `dataset.listItems({ limit, ... })` with `for await`, the JavaScript client handles pagination. [Apify's v3 migration guide](https://docs.apify.com/api/client/js/docs/upgrading/upgrading-to-v3) says v3 advances and reduces the remaining limit by the **source rows scanned**. v2 used the number of returned items instead. An upgrade can remove repeated exported rows or return fewer visible rows, even if the stored dataset and query haven't changed.

## Test the iterator with a deliberately short page

Take a completed dataset with five source rows. A and C have a transcript field. B and D don't. E has a transcript but lies outside the first four source rows. Use separate field projection and `skipEmpty` to keep only visible transcript data in this fixture. With page size 2 and scan limit 4, the expected v3 behavior is:

| Offset | Source rows scanned | Visible output |
| ---: | --- | --- |
| 0 | A, B | A |
| 2 | C, D | C |

The export yields two rows, A and C. It must not fetch E just to pad the output to four. If a page has zero visible items but scanned two source rows, it is not the end of the source. If the request uses `unwind`, one source row can instead yield multiple items. Don't use emitted rows to calculate a manual source offset; follow the [pagination instructions](https://docs.apify.com/api/client/js/docs/upgrading/upgrading-to-v3) for the client version and request, including the page limit when unwinding.

## Migrate a workflow that wants exactly four transcripts

Define whether “four” means source rows visited or usable transcripts collected. If it means usable transcripts, first read the already completed run's dataset in source order with a bounded scan budget, then count distinct usable source IDs in your own workflow. Report any shortfall explicitly. Do not start a new Actor merely because the export returned fewer rows. Reconcile raw IDs and item statuses before changing an automation that charges for work. For a dataset still being appended to, don't assume the first page's total is a v3 snapshot boundary; the migration guide notes that the iterator can include newly added rows.

This is a synthetic readback example from a TubeText-maintained guide. No live dataset, Actor, or client upgrade was used. See [the raw item versus subtitle row example](apify-transcript-dataset-pagination-vs-export-rows.md) for the separate CSV export case.
