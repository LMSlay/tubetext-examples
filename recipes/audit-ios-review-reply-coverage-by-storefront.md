# Audit iOS review reply coverage by storefront

A dashboard that treats missing reply data as “Needs reply” can invent a backlog. In [one operator report](https://github.com/AsoBeast/asobeast/issues/1046), a portfolio dashboard showed 518 iOS items as needing a reply, although the operator found published responses in App Store Connect. The same report describes reviews missed because only one storefront was watched.

## Separate two checks

1. **Did we collect the intended storefronts?** Give each app an explicit list of monitored territories. Keep the requested territory and collection time with each export. If one territory fails or the export is capped, don't count that territory as empty. Start with two storefronts that matter to the business, such as US and TR, rather than assuming the app's primary storefront covers them all.
2. **Do we know the reply status?** Use [Apple's customer-reviews API](https://developer.apple.com/documentation/appstoreconnectapi/customer-reviews/) or App Store Connect with owner-authorized access. Apple documents filtering by territory and published-response status. Mark a record as confirmed replied or confirmed no published response only after a successful, current Apple-side check for that review. If it cannot be matched or was not checked, mark it unknown.
3. **Keep matching conservative.** Preserve the source ID, territory, app and timestamp. Use the Apple resource ID for authenticated lookups. Do not assume IDs from two sources are interchangeable; a coincident username or review title is not enough to match. If a public export is ambiguous, leave it unlinked.
4. **Make the denominator visible.** Show counts for confirmed replied, confirmed without a published response, and unknown. Report storefronts missing from the audit separately. A reply rate among verified reviews is not the reply rate for the whole portfolio.

| Synthetic case | Correct result |
| --- | --- |
| US collected; TR request failed | TR coverage unknown, not zero reviews |
| Public iOS row has no reply field | Unknown |
| Authorized Apple lookup confirms published reply | Replied |
| Authorized Apple response-status filter confirms absence for the exact ID | No published response |
| Two reviews share a title but the cross-source IDs cannot be aligned | Unknown |

[TubeText's app-review export](https://apify.com/tubetext/google-play-reviews-ai/output-schema) is a discovery input. Its documented developer reply output is for Google Play; do not treat it as the Apple reply ledger. This example is a static audit checklist. It neither sends a reply nor tests anyone's Apple account.
