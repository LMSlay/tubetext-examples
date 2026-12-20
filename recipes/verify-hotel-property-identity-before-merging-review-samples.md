# Verify the hotel before merging review samples

Use this when a hotel name changes, several branches use nearly the same name, or Agoda displays reviews from more than one source. Verify the property first so a complaint about one building doesn't land in another hotel's report.

1. **Pin the requested location before reading reviews.** Use the precise Agoda property URL or Agoda hotel ID when known. Check the branch name and publicly listed hotel address against the operator's own property page. Name search is useful for discovery, not proof it picked the intended branch.
2. **Keep source and property identity separate.** An Agoda hotel ID identifies the listing on Agoda. A Booking.com review displayed there is a review source, not a Booking.com property ID. Don't equate numeric IDs across platforms or add the entire other platform's review count.
3. **Treat name changes as a timeline.** If the same verified platform ID has two display names, record both names and when you observed them. Reconfirm the location before combining observations. Keep stay periods before and after a rebrand separate if you're assessing the new operator; a stable listing does not prove stable management.
4. **Quarantine uncertain matches.** Same photos, street address, or chain name alone may be insufficient. A shared accommodation page can also cover more than one unit or listing. If you can't independently match the property and review scope, publish separate counts or mark the comparison unresolved.

| Synthetic observations | Handling |
| --- | --- |
| Two same-brand branches have different verified addresses and property IDs | Two properties; separate scores and summaries |
| One verified property ID has an old and a new display name | Record aliases; avoid attributing old stays to a new operator |
| Different IDs use the same building photo and address | Possible overlap; do not merge without reliable cross-reference |
| One Agoda page shows a review labeled Booking.com | Keep the displayed origin; do not treat it as a second independently collected review set |

Agoda documents [property IDs for channel managers](https://www.partnerhub.agoda.com/how-do-i-manage-my-channel-manager-connection/), [listing name changes](https://www.partnerhub.agoda.com/how-do-i-change-the-property-name/) and [residential grouping](https://www.partnerhub.agoda.com/introducing-residential-listings-on-agoda/). The [Booking.com review API](https://developers.booking.com/connectivity/docs/review-api) identifies properties in its own system. For a concrete same-brand distinction, Accor lists [Vanda](https://all.accor.com/hotel/B6J8/index.en.shtml) and [Dahlia](https://all.accor.com/hotel/B6H5/index.en.shtml) separately in Singapore.

[TubeText Agoda Reviews](https://apify.com/tubetext/agoda-reviews-scraper/input-schema) documents hotel URL, ID or name inputs. Its [output](https://apify.com/tubetext/agoda-reviews-scraper/output-schema) describes Agoda reviews and Booking.com reviews displayed on Agoda, not full independent Booking.com coverage or automatic branch reconciliation. These examples are static; no live run was used.
