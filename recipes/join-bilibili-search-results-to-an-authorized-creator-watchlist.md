# Join Bilibili search observations to an authorized creator watchlist

A keyword search and a list of creators you have permission to monitor answer different questions. Search rank tells you what appeared in that observed result set; your watchlist tells you which known creators matter to your project.

A [Bilibili-Evolved feature request](https://github.com/the1812/Bilibili-Evolved/issues/5909) asked for followed creators to stand out in search results. Its [merged implementation](https://github.com/the1812/Bilibili-Evolved/pull/5916) waits for a complete follow list before marking results, and the [December 12 preview notes](https://github.com/the1812/Bilibili-Evolved/discussions/5977) list the feature. This is a resolved request for another project, not a missing feature necessarily required in another tool or evidence of a paid customer.

For research using data you have permission to process, the analogous workflow is an independently maintained, project-specific creator watchlist. This does not require obtaining any private follow graph.

## Keep the inputs separate

- **Watchlist:** use a lawful, authorized list of creator account IDs, labels, validity dates, source and the list's coverage status. Record whether it is complete for the defined project, partial, or unknown. It is not a list of whom someone follows on the platform.
- **Search observations:** retain query, sort option, observation time, result rank, video ID and observed uploader ID. Save the actual supplied source separately from your classification.
- **Creator-upload observations:** if available from an authorized source, retain the creator scope and date of retrieval. A listed upload and a keyword-search hit are separate discovery paths.

The existing [TubeText Bilibili output schema](https://apify.com/tubetext/bilibili-scraper/output-schema) describes video IDs (`bvid`), uploader IDs (`authorMid`), input, rank, publication time, retrieval time and an optional creator-upload collaboration flag. Creator rows use their own ID (`mid`); the following field is a count, not the identity of the accounts followed. Some fields may be absent. The documented [input options](https://apify.com/tubetext/bilibili-scraper/input-schema) bound result sets and distinguish keyword search and creator inputs. This isn't a promise of exhaustive coverage or account-relationship data.

## Match the ID, not the display name

Use ID equality in the same platform namespace, normalizing IDs to a consistent exact representation without rounding. If the source ID is missing, mark the relation unknown. A change in display name does not by itself change an account's identity, and two accounts with the same name need not be the same account.

For a partial watchlist, a known exact match may still be classified as listed; an unmatched row is unknown rather than definitely outside the intended list. With a complete project list, a non-match means only that the observed uploader is not on this list. It does not prove the viewer has not followed the creator or that the creator had no other involvement.

## Worked example (fictional)

The authorized project list contains C1 and C2. These IDs and videos are invented placeholders, not Bilibili records.

| Observation | Video | Uploader ID | Display name | Result |
|---|---|---|---|---|
| Search query 1 | V1 | C1 | Renamed channel | Listed uploader, despite name change |
| Search query 1 | V2 | C9 | Shared name | Not on complete list; unknown if list partial |
| Search query 2 | V3 | missing | Shared name | Unknown, no name-only match |
| Failed result | V4 | C1 | Any label | Unknown; not a valid video observation |
| Creator profile row | none | C2 | Channel B | Not a video observation |
| Creator upload | V5 | C9 | Other channel, collaboration indicated | Observed uploader not listed; collaborators not established |
| Creator upload | V1 | C1 | Renamed channel | Same video; preserve both observation sources |

There are four distinct valid observed videos here: V1, V2, V3, V5. V1 has two observation records; do not sum its engagement twice or assign its search rank to the creator-upload path. Retain incomplete or failed inputs separately. For a known creator with no search hits, report "no matching observations in this sample," not "no uploads."

## Data and rights boundary

Use only your own records, licensed datasets or source records you are otherwise authorized to process, consistent with [Bilibili's terms](https://www.bilibili.com/blackboard/era/termsofservice.html) and [developer service agreement](https://open.bilibili.com/agreement/developer-service) where applicable. Do not access private accounts, obtain another person's follow list, bypass access restrictions or infer personal relationships. The example demonstrates offline classification using synthetic rows; no Actor run, platform access, account connection, or data collection is performed. It cannot establish full-platform publication coverage or paid adoption.
