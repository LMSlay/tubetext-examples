# Verify an Agoda review reply after submission

A blank reply in a public review export does **not** mean the hotel missed the review. Agoda's [Partner Hub](https://partnerhub.agoda.com/how-to-best-respond-to-guest-reviews/) says a submitted reply remains pending until reviewed, a process that can take up to 48 hours.

| What the hotel can verify | What the report should say |
| --- | --- |
| Partner Portal shows **Pending approval**; the public export is blank. | Submitted, not yet verified public. Don't open a duplicate reply task. |
| Partner Portal reports rejection. | Needs revision; don't count it as a published reply. |
| A later public check shows the reply on the matching property and review. | Public reply observed at the check time. That time is not necessarily the publication time. |
| Only the export is available and the reply is blank. | Not observed in this snapshot; submission status is unknown. |

For a weekly service report, count **submitted by the deadline** from the hotel's own records and **observed publicly** from matched snapshots. Keep the denominators separate and record the captured property, platform source, and time. Example: if operations submitted a reply at 3 p.m. and a 4 p.m. export shows nothing, put it in the submitted queue, not the missed or public queue. Do not add private guest details to the report.

The [TubeText Agoda review export](https://apify.com/tubetext/agoda-reviews-scraper/output-schema) can show a public management reply where present; it does not read the private Partner Portal queue or publish responses. Its Booking.com subset is limited to reviews shown on Agoda; do not assume Agoda's response process governs those rows. This is a static example, not a live portal or Actor test.
