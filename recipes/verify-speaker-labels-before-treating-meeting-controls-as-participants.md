# Verify speaker labels before treating meeting controls as participants

A label on a meeting screen is not necessarily a speaker. It can belong to a button, a tooltip, or another control. Check who spoke before using those labels in a transcript, quotation, or list of action owners.

A [Yogurt user](https://github.com/FrigadeHQ/yogurt/issues/355) reported four utterances temporarily attributed to a phantom speaker labeled “Mute” in Google Meet. The exact source of that label wasn't confirmed. A [patch was proposed](https://github.com/FrigadeHQ/yogurt/pull/356); the report doesn't establish that the fix shipped or works for other meetings.

## Verify the person and the utterance separately

1. Use participant evidence for the **same meeting**, not a text label seen nearby. For example, an authorized [Google Meet transcript entry](https://developers.google.com/workspace/meet/api/reference/rest/v2/conferenceRecords.transcripts.entries) has a participant reference separate from the text and start/end times. That is stronger evidence than a screen label. It doesn't imply that every recorder has this reference.
2. Tie the evidence to the **same utterance** in the reviewed recording or transcript revision. Being in the roster at the time isn't enough: multiple people can speak, and similar names can refer to different participants. If sources disagree and you can't resolve it, mark the speaker unknown.
3. Keep the spoken words and timestamps when correcting an attribution. Don't remove the word “mute” from dialogue or remove a real participant because their display name matches a control label. Retain the source separately and verify before using the corrected label to assign work or publish a quote.

**Invented example:** A screen snapshot shows a Mute button while an utterance starts at 02:11. With no trusted link to a speaker, keep the words at 02:11 and label the speaker unknown. If a verified entry links that exact span to an actual participant named Mute, retain that identity. Don't substitute the nearest speaker or roll the four lines into someone else's quote.

Static TubeText example. No meeting, API, or transcript job was run, and no participant information was uploaded.
