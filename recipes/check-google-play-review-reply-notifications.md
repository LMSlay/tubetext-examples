# Will a second Google Play reply notify the reviewer?

Before reopening a support ticket after a patch, check **what changed since your last reply**. Editing your old reply and responding after the reviewer updates their review look similar in a ticket, but Google Play handles notifications differently.

| Confirmed in Play Console or the authorized API | What to log in the support ticket |
| --- | --- |
| There was no developer reply; you post the first one. | First reply. Google Play notifies the reviewer. |
| There is already a reply; the reviewer has not edited the review since it was posted. You edit the reply. | Reply correction only. Do not record a second notification. |
| The user edited their review after your reply; you then update your reply. | Follow-up after a review edit. Google Play notifies the reviewer again. |
| The public export cannot establish which event came last. | Notification eligibility unknown. Open the review in the owner console before deciding. |

**Fictional example:** A reviewer reports that an export stalls. Support replies Monday. On Wednesday engineering ships a fix. If the reviewer has not updated the review, adding the fix to Monday's reply corrects the public record but does not send a new notice. If the reviewer updates their review Thursday to say the export still stalls on version 3.2, a subsequent reply update qualifies for another notice. Notification does not prove it was received or read.

Use the [TubeText public review export](https://apify.com/tubetext/google-play-reviews-ai/output-schema) to find topics and existing public replies, not to infer private notification status or write replies. Keep a public snapshot as triage evidence; use the exact owner-side review to establish order. The [official reply API](https://developers.google.com/android-publisher/reply-to-reviews) requires authorization and covers written production feedback, not ratings without comments or testing feedback. Its list endpoint is a recent window, not a historical archive; see [Play Console Help](https://support.google.com/googleplay/android-developer/answer/138230) for owner-side retrieval. Reply with a specific next step rather than using repeated edits as a notification mechanism.

This is a static checklist. No review, Actor run, or notification was generated.
