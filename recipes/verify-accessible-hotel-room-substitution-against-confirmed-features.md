# Verify a substituted hotel room against confirmed accessibility features

A room change after a reservation can invalidate a feature that was explicitly confirmed. A better view, larger room or higher price does not establish that the replacement has the same bathroom, access route or space for transfers. For booking-support and hotel-operations teams, the important record is the confirmed requirement and the evidence for the **actual room offered**, not a generic accessibility label.

## Why track the room change?

In a [2024 Maryland settlement announcement](https://www.justice.gov/usao-md/pr/united-states-attorneys-office-district-maryland-secures-agreement-hotel-owner-white), the U.S. Department of Justice described a complaint about a reserved room with a roll-in shower being replaced by a room without that feature. The hotel owner agreed to remediation, without admitting an ADA violation. The payment amount was not disclosed in that announcement.

A [December 2026 traveler discussion](https://www.reddit.com/r/wheelchairs/comments/1yacqgz/youd_be_surprised_how_many_wheelchair_users_dont/) describes a hotel reservation that appeared accessible in the traveler's confirmation but was not recorded as such at the property. The traveler reported being moved to another room. The quoted difference from a mock booking was not the actual final charge. This is a first-person report; the cause, property records and compensation were not independently verified.

The U.S. [Title III reservation regulation, 28 CFR § 36.302(e)](https://www.ada.gov/law-and-regs/regulations/title-iii-regulations/) addresses description, reservation and holding of specified accessible rooms at covered establishments. The rule has scope and exceptions; requirements differ by jurisdiction. Check applicable terms and rules rather than using a public listing to decide legal compliance or a specific refund claim.

## Keep three kinds of evidence separate

**Public discovery.** The [TubeText Google Hotels Actor](https://apify.com/tubetext/google-hotels-scraper/output-schema) retrieves hotel pricing and provider offers. The [TubeText Agoda Reviews Actor](https://apify.com/tubetext/agoda-reviews-scraper/output-schema) exposes review text, liked/disliked information, dates, room description and hotel response where present. A review can be useful as a warning about a historic room change, but is not today's inventory, reservation confirmation, physical measurement or assigned-room proof.

**Room-level feature description.** The [Booking.com partner facility list](https://developers.booking.com/connectivity/docs/content-api-modules/facilities-api/property-room-facilities-list) identifies roll-in shower (149), walk-in shower (150), adapted bath (148) and toilet grab rails (147) as distinct room attributes. Retain those distinctions. A property or room-level facility marker does not establish the shower's opening width, clear floor space, seat position or bed height. Even a room description for an authorized inventory record is not a check-in record.

**Scoped reservation and delivery evidence.** With appropriate authorization, preserve the specific requested feature, booked/confirmed room type and stay dates; record whether the property acknowledged it as a request or actually confirmed the room/feature. If a replacement is offered, verify the new room and required features independently with the property and, where possible, current measurements or photos of that particular room. Do not carry the original room's measurements over to a different room.

## A replacement-room exception log

For each changed room, record only necessary details:

- internal reservation reference, property, booked stay dates, original confirmed room and facility description;
- the traveler-stated requirements, not assumptions from the type of disability;
- replacement room reference, effective date/time, actual feature measurements and source of each;
- feature state: meets stated requirement, does not meet stated requirement, or not yet verified;
- original confirmation retained, replacement accepted/declined/pending, associated cost difference only if actually quoted or billed, and resolution status.

When reporting publicly, remove personal reservation and room identifiers as well as private traveler details. A hotel response to a review is not independent proof of a correction.

## Six invented replacement cases

These examples use fictional measurements solely to illustrate evidence matching, not minimum accessibility standards or personal advice. For the fixture the traveler specifically asks for a roll-in shower, 85 cm clear doorway, and a bed no higher than 60 cm. Requirements must be adapted to the actual traveler's situation and verified with the property.

| ID | Confirmation and actual offer | Evidence | Result |
|---|---|---|---|
| H1 | Original confirmed roll-in; replacement marked hearing-accessible | No verified bathing features on replacement | Pending, not equivalent |
| H2 | Original confirmed roll-in; replacement has walk-in shower with threshold | Property confirms threshold and no roll-in feature | Does not meet the recorded shower requirement |
| H3 | Different room, same documented roll-in; doorway measured 88 cm, bed 57 cm | All three attributed to that replacement room and current date | Meets the three fixture requirements on the available evidence |
| H4 | Replacement advertises a roll-in shower and accessible entrance | Width and bed height unknown | Pending despite the label |
| H5 | Replacement has roll-in shower, 82 cm doorway, bed 56 cm | Current measurements apply to replacement | Does not meet fixture doorway requirement |
| H6 | A previous guest reported the original room had a low bed; no current evidence for replacement | Historic review only | Pending; neither confirmation nor physical delivery established |

For H3, 88 ≥ 85 and 57 ≤ 60; for H5, 82 < 85. The decision checks only the listed requirements; it does not certify the room, prove safe personal use, or establish any other facility. When a required feature is unverified, preserve the exception and work with the property on a suitable alternative rather than treating an upgrade label as acceptance.

## What this helps support

A public review sample can flag recurring descriptions of mismatched bathing features or room substitutions for investigation. Actual reservation fulfilment and remediation still require the hotel's or traveler's authorized records. Do not estimate the proportion of all bookings affected from reviews alone or treat an offered refund as money received.

This is a static evidence-reconciliation recipe. No hotel was booked or contacted, no Actor was executed, and no room was inspected. It is not an accessibility audit, medical advice, booking guarantee or legal conclusion.
