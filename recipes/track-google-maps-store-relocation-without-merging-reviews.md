# Track a relocated storefront without mixing its review history

The old Google Maps listing can say “permanently closed” even though the business moved. Before you report a closure or a drop in reviews, check what happened to the *listing* and what happened to the *business* separately.

| Fictional observation | Record it as | Don't infer |
| --- | --- | --- |
| Old place A is permanently closed and points to place B in Google's moved-place fields. | A has a verified next listing, B. | The business stopped trading, or all reviews moved. |
| Place B points to place C. | A → B → C is the observed chain. | B is the current storefront. Check C separately. |
| A generic export shows “closed” but does not expose the moved-place fields. | Old listing closed; successor unknown in this source. | No move occurred. |
| Two same-brand listings have different addresses and no verified link. | Two unresolved records. | They are duplicates or their reviews may be added. |

If you manage the locations, retain your own store key, map it to the public place ID at each observed address, and record the source and time of each link. A Business Profile `storeCode` is account-scoped. If the same business moved, Google's owner guidance says to update the existing profile rather than create a new one solely for the move. Check the review count and rating shown on each exact listing separately. A transfer can take time or be subject to exceptions; a reviewed duplicate merge is a different process and replies may be lost.

If you work from a hotel-rate export such as [TubeText Google Hotels](https://apify.com/tubetext/google-hotels-scraper/output-schema), treat ratings and counts as observations attached to the returned hotel. The published schema does not establish a Maps successor chain. Don't identify a relocation from hotel name, location or a count difference alone, and don't add the old and new review totals.

Sources: [Google Place Details](https://developers.google.com/maps/documentation/places/web-service/place-details) · [Google Business Profile review transfers](https://support.google.com/business/answer/3098204) · [Duplicate profiles](https://support.google.com/business/answer/12756178) · [Business Profile store codes](https://developers.google.com/my-business/content/locations-setup). This is an illustrative workflow; no listing was edited and no service was run.
