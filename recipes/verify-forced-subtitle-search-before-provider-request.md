# Check whether a forced-subtitle search actually reached the provider

A forced-subtitle request can return nothing because the search never went out, because the provider returned no match, or because the results did not match the requested type. Those are different failures. A subtitle marked forced is typically intended for selected lines or signs; a full or SDH track is not an equivalent substitute.

## Compare one controlled pair

Use an authorized fixture and one media revision. Keep the provider, credentials, release, base language and client fixed. Try a normal subtitle search and a forced-only search. Record the requested language and type, whether each provider was attempted, the response status, the type of any returned candidate and the eventual playback result. Do not log credentials or share private media.

| Evidence | Decision |
| --- | --- |
| Provider skipped before dispatch | Check whether the provider and profile can express the requested language and forced type. Report “not searched,” not “provider has no subtitles.” |
| Request attempted but timed out or failed authentication | Treat the result as unknown; resolve the request failure before interpreting inventory. |
| Request succeeded with zero candidates | Report no result for this search, release and provider, not a claim about the entire catalog. |
| Candidate is full, SDH, or missing its type | Keep it distinct; do not promote or rename it as verified forced. |
| Forced candidate appears for another cut | Compare timing and release identity before selecting it. |
| Matching forced candidate plays | Spot-check affected scenes and verify the actual client playback mode separately. |

Use visible selection and rendered cues to check that the intended track is active. For playback performance, compare the same media revision on the same client and settings. A text subtitle does not guarantee direct play.

[Bazarr+ #1014](https://github.com/LavX/bazarr/issues/1014) reports regular German requests reaching a provider while German forced-only skipped providers before dispatch. The reporter's proposed cause is not established here. This TubeText checklist is static and uses synthetic decision cases; no provider or playback test ran and it does not claim TubeText supplies forced subtitles.
