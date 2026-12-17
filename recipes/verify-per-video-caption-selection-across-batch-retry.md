# Verify each video's subtitle choice survives a batch retry

When a batch handles more than one video, results, retry state and subtitle choices should follow the video they belong to. A refresh or a failed row should not silently swap captions between videos or repeat work that already succeeded.

## Prepare three synthetic jobs

| Video identity | Input and first outcome | Intended subtitle choice |
| --- | --- | --- |
| A | Add the same stable source ID twice, using a clean link and that link with a tracking parameter. Inspection succeeds. | English track with the cue `A-EN`; optionally also offer Spanish as a distractor. |
| B | One link. Inspection succeeds. | Spanish track with `B-ES`; optionally also offer English as a distractor. |
| C | One link. Simulate a transient inspection failure, then a successful reattempt. | Choose the French track with `C-FR` after retry. |

These letters and cues are fictional. Use source-specific canonical IDs or source-plus-ID keys in real work; do not merge records by title or blindly strip parameters that may change the resource.

## Run, refresh and retry

1. Add A and B, then add the second URL form for A. With identical inspection options, verify only one job for A and one for B exist. Confirm each can have its own track choice.
2. Add C and make only C fail. Record each stable job ID, status, selected track ID and inspection attempt count before refreshing. Refresh or reopen where the workflow promises persistence; compare state by ID, not the screen row number.
3. Retry only C. Confirm C's attempt count increases and A/B do not rerun or lose the selected tracks. Then choose C's verified French track.
4. Inspect the actual subtitle output for each successful job: A contains `A-EN`, B contains `B-ES`, and C contains `C-FR`. A matching menu label is not enough. If a refreshed source no longer offers a selected track, surface that as unresolved rather than silently picking a replacement.

A [public batch inspection request](https://github.com/JayYa/BiReel/issues/343) motivates these cases. This is a synthetic acceptance checklist, not a run of that app. TubeText exports can supply caption inputs for supported sources; queue persistence, source inspection retries and selected-track storage depend on the workflow using them.
