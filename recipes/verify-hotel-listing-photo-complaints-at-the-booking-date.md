# Investigate hotel photo-mismatch reviews at the booking date

A review published before an upcoming stay can describe a previous guest's experience. It does not prove the guest making a new reservation saw the review, had the same room, or was shown the same listing images. Keep a dated evidence trail before deciding whether a photo-mismatch report is relevant.

## Preserve three different times

- **Booking decision:** Save the exact property, seller, offered room, dates, listing photo set and description as observed at that time. Capture the displayed score and review selection separately, when you have permission to retain them.
- **Reported stay and review date:** Keep the guest's stated or displayed stay period and the review's publication date. These are not the same event, and a month does not establish an exact day.
- **First verified observation:** Record when the review and the relevant text were actually observed on the platform, plus the source and filtering choices. A review carrying an earlier date but first retrieved later does not establish what appeared in search or on the page at the booking time.

Booking.com's [guest review standards](https://www.booking.com/content-moderation-policy/guest-reviews-standards.en-us.html) explain who can review and that display order depends on factors beyond date. Reviews can change visibility. Avoid representing a current ranking or score as a historical screenshot.

## Six fictional reviews

Assume the reservation was made on November 10 at 12:00 UTC. This simplified example assumes published dates are interpreted in the same calendar timezone; where that isn't known, don't classify a same-day boundary.

| Evidence | Published date | First verified observation | Interpretation |
| --- | --- | --- | --- |
| A: relevant property, explicit listing-photo mismatch | Nov 8 | Nov 9 | Report documented before the decision |
| B: relevant property, explicit photo mismatch | Nov 8 | Nov 13 | Earlier date, historical visibility unknown |
| C: relevant property, explicit photo mismatch | Nov 12 | Nov 13 | Report dated after the decision |
| D: same chain but property not matched | Nov 8 | Nov 9 | Resolve property first |
| E: relevant property, poor rating but no mention of photos | Nov 7 | Nov 9 | No explicit photo-mismatch evidence |
| F: relevant property, explicit mismatch, no observation record | Nov 10 | Unknown | Same-day order and visibility unknown |

Only A is documented as available in the collected evidence by the decision time, not necessarily seen by the traveler or shown in their particular results. B and C can still inform a new booking or an investigation today, but they cannot be treated as evidence of what was displayed earlier. D may belong somewhere else. E must not be interpreted as either a photo complaint or proof of accurate photos.

Keep the reviewer's actual description separate from any inference about image editing or AI generation. An assertion that a picture was generated, an old room condition, and a discrepancy between an offered and received room are different claims. A complaint can prompt a request for current, room-specific confirmation; it cannot prove the image's origin or establish a refund entitlement. If a property replies, treat that as its statement rather than independent proof that the condition was corrected.

## Use the available data only for what it documents

The [TubeText Agoda reviews output schema](https://apify.com/tubetext/agoda-reviews-scraper/output-schema) lists optional hotel ID, review source, text, stay month, review date, room type and property reply. It includes reviews from other sources shown on Agoda, not a complete historical archive of Booking.com. Use a bounded sample you are permitted to collect, retain the retrieval timestamp separately, and leave unknown fields unknown. The product does not reconstruct historical listing images, validate AI provenance, access private booking records, or verify actual room conditions.

This is a static fictional evidence checklist, not an Actor run, a real property's evaluation, or a promise about booking outcomes.
