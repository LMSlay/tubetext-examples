# Verify transcript availability separately from cache revalidation

An episode's transcript can open from a local cache while the app checks for a newer copy. A bodyless HTTP 304 means the conditional request found no change; it is not a second empty transcript or an HTTP failure.

1. Use a synthetic episode and a known transcript revision. Cache the approved text with its resource identity and validator. Record whether the reader can open the expected text independently of whether the background request succeeded.
2. Revalidate with the validator from the same resource. If the response is 304 and the matching valid copy remains available, keep the transcript bytes and mark the refresh unchanged. A 304 must not replace the existing content with an empty body.
3. Test a missing cache, a mismatched episode, and a changed revision. A 304 without valid matching content cannot supply the transcript; request a full copy through the authorized flow. For a 200, verify the current episode and expected format and inspect the content before replacing a usable copy. An empty response is not proof of an approved empty transcript.
4. Test genuine authorization and server errors separately. Log the actual HTTP status and a safe resource identifier; never expose signed URLs, query values or credentials. Follow the applicable access and retention rules before continuing to display any cached copy after revalidation fails.

| Response | Matching usable copy or payload | Report |
| --- | --- | --- |
| 304 | Valid local copy | Unchanged; viewer availability verified separately. |
| 304 | Missing or wrong local copy | Unresolved; fetch an authorized full copy. |
| 200 | Current, validated transcript | Updated. |
| 200 | Empty or wrong artifact | Update not verified. |
| 403 or 5xx | Any | Revalidation failed with that status; report viewer availability separately. |

[Pocket Casts iOS #5940](https://github.com/Automattic/pocket-casts-ios/issues/5940) reports a cached transcript that was readable even though revalidation was logged as a failure. These are static checks, not a live request or a test of the app.
