# Distinguish album availability from track availability in a music catalog

For rights owners and catalog operators reviewing their own release information, one available album page does not prove that every recording in the release is currently playable in a particular territory.

This is a static, fictional catalog QA example. It is designed for a label's own authorized delivery records and observations, not to extract content from a music service or evade a restriction.

## What the reference means

Spotify's documented [Get Album response](https://developer.spotify.com/business/documentation/web-api/reference/get-an-album) describes album availability as a condition met when at least one track is available in the territory. The market list may be omitted if the request specifies a market. Track information is also paginated. Neither an album-level flag nor an incomplete page proves the status of every track.

The [Get Track reference](https://developer.spotify.com/business/documentation/web-api/reference/get-track) distinguishes actual track identifiers, territorial restrictions, subscription-type restrictions and explicit-content settings. It also documents relinking, in which the returned track may be different from the originally requested track. A different returned identifier is not proof of the same licensed recording; verify it against authorized catalog records.

## Fictional rights-owner reconciliation

Suppose a distributor's own manifest contains a five-track release. The following observations are invented for one territory, not retrieved data from Spotify. The album page is confirmed available, but the rights owner has checked only some track statuses.

| Manifest position | Recording reference | Observation | QA status |
|---|---|---|---|
| 1 | R1 | Requested recording confirmed available | Confirmed available |
| 2 | R2 | Distributor confirms territorial restriction | Confirmed unavailable in checked territory |
| 3 | R3 | Available under a different catalog ID, recording identity still unconfirmed | Needs identity verification |
| 4 | R4 | Subscription/settings restriction in checked context | Context-specific restriction, not a territory conclusion |
| 5 | R5 | Missing from the permitted delivery report | Unknown; not a takedown finding |

Do not mark the album as fully playable. The release page is available, R1 is confirmed, and R2 is unavailable in the scoped market. R3, R4 and R5 require different checks; do not collapse them into missing or assume they have no streams.

The label should compare its own authoritative release positions and recording IDs with the permitted source and record the territory, account context, date, completeness, and reason for any missing result. If an alternate recording is offered, check the label's own identity mapping. A missing row can be a reporting limitation rather than a removal. Respect all access restrictions.

The [Dec 8, 2026 developer update](https://developer.spotify.com/blog/2026-12-08-updates-to-spotify-for-developers) describes new access tiers and revised terms. A tier or public availability of metadata does not itself grant permission for commercial data collection, processing, cross-service mapping or redistribution. Review the applicable [developer policy](https://developer.spotify.com/policy) and contractual permissions before implementing any service interaction. Use only the rights owner's own or expressly licensed catalog data for the example.

No Spotify account, Actor, API, stream count or playback test was run. This example does not suggest downloading music, bypassing regional restrictions, calculating royalties, or treating music-service data as a reusable data feed.
