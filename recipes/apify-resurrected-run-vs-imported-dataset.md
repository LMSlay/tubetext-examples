# Why a resurrected Apify run didn't appear as a new transcript import

Apify's [run lifecycle documentation](https://docs.apify.com/platform/actors/running/runs-and-builds) describes resurrection as restarting a finished run with its existing storage. It is not a new completed run or an instruction to replace the previous export. [Dataset storage](https://docs.apify.com/api/v2/storage-datasets) is append-only. If the resumed Actor writes another row for the same input, the old row still exists.

## Reconcile the storage before choosing what to import

In this invented case the run and default dataset IDs stay the same. Before restart, the importer sees:

- Row 0: video A, usable transcript.
- Row 1: video B, failed.

After the run finishes again, the same dataset now also contains row 2, a usable transcript for B, and row 3, a repeat of the original A result. Those writes are an example, not a claim that an Actor will repeat rows when it restarts.

A checkpoint keyed only by run ID can skip B forever. Re-importing all four rows without checking input identity can add A twice. For an importer following one dataset in ascending source order, keep the last processed **raw** source position as well as the dataset ID. Read the two new rows, promote B to usable after validation and leave identical A unchanged. Save the raw history separately if you need to explain the change.

## Accept a newer result only when it is actually the same task

Key the destination by the exact source video and the requested output variant, such as language or a transcript-mode choice used by your workflow. If a later result for A has a different language, it isn't an automatic replacement. If it is the same output but materially different, retain versions or require a review instead of overwriting a curated transcript. When the dataset ID changes, reconcile independently; a saved offset from one dataset means nothing in another.

Check the actual current run state before importing, and save import progress only after the destination accepts it. Do not resurrect or rerun merely to repeat an import; processing may cost money. This TubeText-maintained example was checked with invented rows and public Apify documentation, without any live run, charge, storage change or product migration. For transformed exports, see [why CSV cue rows aren't source offsets](apify-transcript-dataset-pagination-vs-export-rows.md).
