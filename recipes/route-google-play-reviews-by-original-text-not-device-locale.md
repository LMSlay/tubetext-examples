# Route Google Play reviews without guessing the user's language

Assign urgency and reply language separately. If a translated review looks like a payment failure, it can enter urgent triage even when the team doesn't yet know which language to reply in. Put only the reply draft on hold, not the incident.

[Google Play's review reference](https://developers.google.com/android-publisher/api-ref/rest/v3/reviews) describes `reviewerLanguage` as a device setting, not the language the user necessarily wrote. The [Reply to Reviews guide](https://developers.google.com/android-publisher/reply-to-reviews) explains that requesting a translation can put the translation in `text` and the source in `originalText`. Play Console also offers [Show original review](https://support.google.com/googleplay/android-developer/answer/138230).

| Synthetic case | Incident queue | Reply-language decision |
| --- | --- | --- |
| Device en-US, original “Me cobraron dos veces”, English display translation | Billing triage now; verify the report as usual | Spanish-capable reviewer, not an English or US queue inferred from the device |
| Display text suggests a failed payment; export contains no verified original | Billing triage now, with translated-only evidence noted | Hold the localized draft until someone checks the original |
| Original is “OK”, an emoji or mixed-language shorthand | Route based on the issue only if there's enough context | Mark language uncertain; don't guess from the locale |
| Source is clear but no teammate speaks that language | Keep the same incident owner | Have an authorized human choose a reply they can stand behind. [Google's Reviews guidance](https://google.play/business/reviews/) says developers can respond in their native language and users can read a translation. |

Store request country, device locale, known source language and display language separately. Don't infer a country, or create a second incident when another translation of the same review appears. If you have the authenticated app record and its review ID, leave one work item for that review and keep the translated text as context, not a second customer report.

[TubeText's App Reviews API input documentation](https://apify.com/tubetext/google-play-reviews-ai/input-schema) describes country and language inputs for collecting public reviews. Test what your actual export contains before applying any owner-API field names to it. The examples above are fictitious. This does not send replies, verify a real complaint or claim that the Actor exports both text variants.
