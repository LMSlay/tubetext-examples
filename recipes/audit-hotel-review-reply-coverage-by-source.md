# Audit hotel review reply coverage before calculating response rates

A hotel manager may want to know which guest reviews still need an answer. A missing reply in an exported review is not necessarily an unanswered review.

## Check the source first

[Agoda's Partner Hub](https://partnerhub.agoda.com/everything-you-need-to-know-about-guest-reviews/) explains that properties can respond to reviews in their partner dashboard and that public responses are moderated.

[TubeText's Agoda and Booking.com reviews Actor](https://apify.com/tubetext/agoda-reviews-scraper) collects public rows via Agoda, with the originating review source. Its documented Agoda example includes a nullable `hotelResponse`; the example of a Booking.com review displayed on Agoda does not include that field. Neither example establishes complete reply coverage. An independent [Agoda reviews scraper](https://apify.com/automation_craft/agoda-reviews-scraper) reports observing property responses on Agoda's own reviews, but not in its Booking.com and Priceline sample; those are the supplier's measurements, not guaranteed coverage or an independent TubeText test.

## Use three states

For a fixed hotel, review window and observation time, retain the source and review ID (where supplied), then distinguish:

- **Reply observed:** actual response material is visible in the source.
- **No reply confirmed as of the observation:** a source whose semantics and coverage have been verified explicitly confirms no reply. For owned properties, check the authorized partner dashboard/export where appropriate.
- **Unknown:** response field absent, null with undocumented semantics, unsupported on that source, incomplete retrieval, or public moderation/visibility uncertain.

A response pending moderation can be tracked separately if the owner's authorized data supplies that evidence. Do not infer it from a null field.

### Example (invented counts, not a live run)

Suppose a manager evaluates ten review rows and independently establishes the states below.

| Origin | Reply observed | No reply confirmed | Unknown | Total |
|---|---:|---:|---:|---:|
| Agoda | 3 | 2 | 0 | 5 |
| Booking.com via Agoda | 0 | 0 | 5 | 5 |
| Total | 3 | 2 | 5 | 10 |

- State coverage: 5/10 = 50%.
- Reply share in state-known rows: 3/5 = 60%.
- Across these ten rows, the possible reply share under the unknown classifications is 30–80%; the exact share is unknown.

The public sample is not an all-review denominator. Do not label the 60% as the property's overall response rate. A source that only exposes selected written reviews may omit additional reviews.

## Weekly workflow

Keep source-level denominators, configured date filters, retrieval completion, observation time and reply state. Keep return visits to existing review IDs separate from new review collection; `onlyNew` is documented to skip previously delivered IDs, so it is not a method to verify whether old reviews subsequently received replies. Check uncertain or stale cases through a source authorized for the property. Avoid including guest identifiers, room details or stay dates in a public reply, as Agoda's guidance explains.

This is an illustrative reporting method, not a live Actor run, proof of partner-dashboard access, or a promise of reply-state completeness. Check current [event pricing](https://apify.com/tubetext/agoda-reviews-scraper/pricing) before scheduling collection.
