# Verify a title-scoped subtitle opt-out

A title intentionally excluded from automatic subtitle work is not an unserved request. Keep its existing subtitle assets and show its exclusion separately from missing captions. Excluding one show should not change work for another show or the whole library.

[Metadatarr issue #195](https://github.com/metadatarr/metadatarr/issues/195) describes a title-level opt-out: some titles don't need automated subtitles, but a broad skip would hide work on other titles. The proposal includes inheritance for new episodes and suppressing new search or AI jobs without deleting assets or stopping already-running work. The closed issue does not establish how any particular release behaves.

## Scope and verify the decision

1. Record the library, stable movie or show identifier, target languages, and the operator's intended scope. Friendly names can collide across libraries or editions. Do not infer an opt-out just because the audio language matches the library default; someone may still need captions.
2. Check at least one sibling title, an already-captioned episode, a missing episode, and an episode added after the decision. Compare the stats, work queue, and stored assets before and after changing the rule in a fixture. A new episode inherits only the rule for its intended parent.
3. Check the dispatch gate as well as the visible list. A title hidden in the interface may still be queued by a scanner or retry. An excluded title should start no new automatic jobs in scope. Distinguish waiting work from already-running work; don't quietly abort an active job or assume costs disappear.
4. Keep approved assets, manual use, and access permissions separate from the automation rule. Never delete captions as a side effect of an opt-out. If an operator wants a new manual caption job for an excluded title, make that intent and any cost explicit.
5. Undo the opt-out in the fixture. Re-evaluate existing tracks first, restore genuinely missing items to review, and don't start a paid job just because the flag changed. Repeated scans should produce the same scoped decision unless inputs or rules changed.

## Synthetic acceptance cases

These checks model a policy; no real library or translation provider was used.

| Fixture | Expected decision |
| --- | --- |
| Excluded movie has an approved subtitle track | Keep the track and suppress new automated work |
| Excluded show has a missing episode | List it as excluded, not as new automatic work |
| New episode arrives under the same excluded show | Apply the scoped inherited decision |
| Different show has the same display name | Keep its own decision |
| Excluded movie's language differs from another title in the same library | Leave the other title's policy unchanged |
| Existing job is already running when the operator opts out | Apply the exclusion to new starts; do not silently abort it |
| Job was queued but hasn't started | Recheck the rule before dispatch |
| Operator undoes exclusion and an approved track exists | Re-evaluate and reuse the track |
| Operator undoes exclusion and a track is still missing | Restore to review; no automatic paid run in this fixture |
| Opt-out is not set and native audio matches the preferred language | Keep ordinary caption policy |
| An excluded title is scanned again without any state change | No new automatic job |
| Operator requests an explicit manual job for that title | Confirm scope and cost independently of automation |

Preserve the title ID, reason, existing asset IDs, and before/after queue counts. Only compare costs when there are actual usage records; fewer items in a work list isn't proof of savings.
