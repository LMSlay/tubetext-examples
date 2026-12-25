# Check hotel facility closure windows before booking

A hotel can list a pool, spa or restaurant while that particular facility is temporarily unavailable. The room may remain bookable. If a facility is part of the reason for choosing the property, compare its advertised schedule to the dates you actually plan to use it, not just to an amenity checkbox.

This is a static research checklist, not a real-time closure feed, booking service or determination of compensation rights.

## 1. Identify the exact facility and dates

- Capture the property identity, the specific facility name, address or location, guest eligibility (age, room package, membership), any booking requirement, and extra fees.
- Record check-in/check-out and intended facility-use dates/times in the property's local timezone. A checkout morning may be a planned facility-use day even though it is not another paid room night.
- Record the source URL, observation time, notice version, effective closure start and end, and whether the dates are confirmed or estimated. Preserve the original wording and uncertainty. If end-date inclusion or reopening time is unclear, ask the property rather than asserting that the facility is open at midnight.
- Keep booking-channel evidence separate from direct-hotel evidence. A notice observed today, even if its effective dates are earlier, does not establish what the buyer saw before booking.

For a real example, [Hilton's Splash Bay page](https://www.hilton.com/en/hotels/gmpikhi-inspire-entertainment-resort/things-to-do/splash-bay/) advertises an all-year water attraction and, as observed December 24, 2026, announces temporary closure March 2–24, 2027. It also specifies ticket and usage restrictions. A room offer and a general description alone do not establish that a water-park ticket can be used on those dates.

The [Hilton Anatole pool-complex page](https://www.hilton.com/en/hotels/dfwanhh-hilton-anatole/jadewaters/) distinguishes the seasonal main complex from other pools, including separate temporary closure and operating-hours information. A different pool is not necessarily a substitute for slides, a child-specific play area, accessibility, distance, or age eligibility. Date ranges are published plans, not a guarantee of reopening.

## 2. Separate existence from date-specific availability

Booking.com's authorized connectivity documentation has [facility instances](https://developers.booking.com/connectivity/docs/content-api-modules/facilities-api/manage-property-facilities) for multiple pools and restaurants, and [temporary-closure fields](https://developers.booking.com/connectivity/docs/content-api-modules/facilities-api/migrating-hdcn-facilities-api) alongside normal schedules and seasonality. A facility may be present in the property inventory but closed in a specific window. A property-level [renovation notice](https://developers.booking.com/connectivity/docs/fine-print) does not necessarily mean every facility is closed.

For a hotel with several pools, retain a separate record for each. Do not infer a global closure from one facility or automatically treat an alternative as equivalent. The supplier-side documentation does not prove what a particular retail booking page displayed or what a traveler received; nor does it authorize access to a hotel's private system.

## 3. Compare observations and planned use

### Synthetic example (not a real hotel)

Assume a family plans to arrive March 1 at 16:00 and depart March 4 at 11:00, local time. It wants the children's water park March 2 and a separate indoor pool on departure morning. In the fictional example, the hotel publishes a closure window explicitly inclusive of March 2 through March 24 (calendar dates).

| Observation | Date requested | Result |
|---|---|---|
| Children's water park closed March 2–24 | March 2 | Published closure overlaps |
| Same water park closure | March 24 | Published closure overlaps |
| Same notice, next date March 25 | March 25 | Outside published window; reopening unverified |
| Indoor pool offered as alternate; ages unknown | March 4 morning | Verify age/time access; not equivalent |
| Restaurant under unspecified renovation | March 3 dinner | Exact closure unknown |
| Guest review written March 25, stayed in March | March 2 | Historical clue; exact stay days unknown |

A booking filter based on “pool available” would miss the difference. For date-only schedules that explicitly include the final day, compare using local calendar dates. If the notice says the facility reopens on March 24 instead, the semantics change; preserve the source's stated rule. Do not assume a particular endpoint where wording is ambiguous.

## 4. Use reviews to raise questions, not to prove today's status

On a [Prague hotel review page](https://en.planetofhotels.com/czech-republic/prague/hilton-prague-hotel), a December 12, 2026 reviewer reported discovering pool renovation only at its entrance, while a December 15 reviewer reported access with an extra charge. The page still describes a pool. These are differing guest reports, not authenticated stay records, verified reopening, booking-time disclosures, or proof the closure caused price changes.

For another example, in [a UK Financial Ombudsman decision](https://www.financial-ombudsman.org.uk/decision/DRN-5106702.pdf), the holiday supplier had paid £273.28 (15% of the hotel component) after main and children's pool facilities were unavailable. An additional £455.47 was directed in that case; subsequent payment is not verified here. In [a different decision](https://www.financial-ombudsman.org.uk/decision/DRN-4796271.pdf), seasonal availability had been disclosed and that part of the complaint did not establish a breach. These examples do not create a standard percentage or guarantee of a remedy.

Retain any confirmation, disclosure or authorized message separately from the public review sample; distinguish a compensation offer, decision, and actual settlement.

## Where TubeText fits

The [Google Hotels product schema](https://apify.com/tubetext/google-hotels-scraper/output-schema) provides dated price and offer observations, hotel descriptions and website when returned. The [Agoda Reviews schema](https://apify.com/tubetext/agoda-reviews-scraper/output-schema) supports public review text, source, review date, stay month and hotel replies when available. A stay month is not an exact check-in date; neither schema establishes an authoritative facility-specific closure history, actual booking-time notification or current access.

Use saved public evidence first, check the property's current official advisory, and obtain dated confirmation through the relevant booking channel if the facility is essential. Optional new searches have their own prices and scope; no Actor, booking, private hotel system or paid service was used to produce this example.
