# Verify profile listing coverage before accepting a Reels transcript batch

A batch can deliver useful transcripts for several accounts even when another account's listing did not finish. Don't count successfully written rows as proof that every requested profile was fully searched.

## Inspect three separate totals

1. Requested scope: each profile, collection limit, date window, pinned-post rule, and previous-results skip policy.
2. Discovery: how many eligible Reel references were actually observed and why the listing stopped. A user-specified limit is different from reaching the end of the accessible profile.
3. Delivery: usable transcript results versus other statuses for those references. Keep billing events separate from the count of files or dataset rows.

The public [TubeText Instagram Reels Transcript documentation](https://apify.com/tubetext/instagram-reels-transcript) describes its `listing_partial` diagnostic, `listingComplete`, `hasMore` and `stopReason`. It also describes the run's `LISTING_STATUS` and `STOP_MANIFEST`. A successfully completed requested limit may still have additional listings. Incomplete enumeration or anonymous unavailability is not evidence of zero new material or an account deletion. The Actor cannot access follower-only content.

## Fictional acceptance sheet

The following manually prepared rows illustrate the checks, not an exact Actor response. No Actor was run. All examples use a 20-Reel cap, no date filter and no earlier-seen skip; assume the eligible references in A–C were distinct and each had one terminal delivery result.

| Profile | Eligible references found | Listing outcome | More indicated? | Usable transcripts | Other terminal outcomes |
| --- | ---: | --- | --- | ---: | ---: |
| A | 20 | Requested cap reached | Yes | 17 | 3 |
| B | 12 | Partial listing | Yes | 10 | 2 |
| C | 7 | Accessible listing exhausted | No | 6 | 1 |
| D | Unknown | Discovery incomplete | Unknown | 0 observed | 0 observed |

- A completed its requested search cap, not necessarily its full public archive.
- B's results are useful; the missing part of its inventory is unknown. Do not assume it has exactly eight more eligible Reels.
- C's seven references are the returned scope, not a promise that the account has only seven Reels anywhere.
- D has no delivered transcripts in this sample; the number of eligible references is unresolved, not zero.
- A–C have 39 observed distinct references with 33 usable transcripts and six other terminal outcomes. The 33/39 ratio is conditional on discovered references, not coverage of all four profiles' historical content. Do not count diagnostic rows as transcripts.

## Reconcile before deciding whether to retry

Read the current run's saved scope/status and receipts before asking for new processing. Separate listing limits, upstream access problems, duration or budget limits, and delivery uncertainty. `STOP_MANIFEST` may identify incomplete profiles or known references not started. If saved delivery has an uncertain submission outcome, consult the documented same-run recovery and reconcile the stored receipt rather than blindly appending or starting a new run. A storage outage can prevent diagnostic records from being saved.

If the requested scope was met, use the existing exports. If the scope remains incomplete, retain the delivered rows and plan only permitted unresolved work. Recheck the Actor's [current pricing](https://apify.com/tubetext/instagram-reels-transcript/pricing): transcript, extra-duration, optional on-screen-text and start/platform events can differ. A partial diagnostic row is not a billed transcript, but a zero-transcript batch is not necessarily zero-cost. Verify actual billed events instead of multiplying raw dataset row counts.

Published by TubeText. This is a static acceptance checklist, not a runtime test, pricing receipt, coverage guarantee or recommendation to bypass access restrictions.
