# Separate the room a guest booked from the room they stayed in

A hotel review can praise an upgraded suite while still displaying a label for a standard room. If you are comparing how guests experience room categories, do not assign the suite's balcony praise to every booking with the standard-room label.

[Agoda's room-mapping instructions](https://partnerhub.agoda.com/how-do-i-map-my-propertys-rooms-on-ycs/) describe matching room inventory between the property and Agoda. [Agoda's room setup](https://partnerhub.agoda.com/how-do-i-set-up-manage-my-rooms/) includes a separate room-view setting. A hotel may also keep different booked, assigned or charged room categories when it upgrades a guest, as in [Oracle OPERA's reservation instructions](https://docs.oracle.com/en/industries/hospitality/opera-cloud/26.3/ocsuh/t_managing_reservation_daily_details.htm).

| Keep separate | Evidence |
| --- | --- |
| Displayed room type | The label on the review, unchanged. Do not presume it is the booking or the assignment. |
| Booked category | Only what the review explicitly says the guest booked, or a verified booking record you are authorized to use. |
| Stayed category | Only what the guest explicitly says they received, or a verified assignment. |
| View, bed or other attribute | Record what the review describes separately from how a room is marketed. Do not merge “Sea View” and “Partial Sea View” solely because their names are similar. |

### Three fictional review rows

- **“Booked a one-bedroom Sea View; they gave us a two-bedroom penthouse. Excellent terrace.”** Credit the reported terrace experience to the received suite, not the room booked. Keep it out of the baseline comparison if that comparison covers unchanged assignments.
- **Displayed as “Sea View”; the guest says only “the window faced a wall.”** Preserve the display label and the complaint. Mark both booked and occupied categories unknown. A manager may check room assignment against the channel listing, but the review alone does not tell which step went wrong.
- **“The sea was visible from one corner of the balcony.”** Keep the observation as reported; do not normalize the guest into “Partial Sea View” without corroboration. If crossing platforms, confirm the room mapping before merging categories.

[TubeText's Agoda review export](https://apify.com/tubetext/agoda-reviews-scraper/output-schema) lists a nullable `roomType` alongside review and source fields. It does not document a guaranteed booking-to-assignment mapping. Retain unknown or conflicting labels as their own group rather than forcing them into a room category. This is a static example, not an Actor run or an estimate of upgrade frequency.
