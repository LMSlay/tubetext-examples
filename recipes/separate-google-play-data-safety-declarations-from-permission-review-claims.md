# Separate Google Play Data safety declarations from permission complaints in reviews

A one-star review saying an app requested location access is useful feedback. It does not by itself demonstrate that location left the device, that a declaration is inaccurate, or that a policy was violated. Keep three different kinds of evidence separate when analyzing rival apps or triaging your own release.

## Three evidence columns

| Evidence | What it tells you | What it cannot prove alone |
|---|---|---|
| Public Data safety section | Developer's declared practices for the listed app | What happened during a specific user's session |
| Permissions list and permission prompt | Capability or request for a device permission | Actual collection, onward sharing or retention |
| Written review | A reported symptom, perception or allegation | Verified data transfer, consent status or policy violation |

Google's [consumer explanation](https://support.google.com/googleplay/answer/11416267) distinguishes permission capabilities from developer declarations. Its [developer guidance](https://support.google.com/googleplay/android-developer/answer/10787469) explains, among other scenarios, that purely local processing differs from collection off the device, and that declarations cover relevant distributed versions, including third-party SDK behavior. Some transient off-device processing must be included in the developer's form but may not appear in the public section. Don't interpret the absence of a public row as proof that no processing took place.

## Synthetic review triage

The following eight unique fictional rows are from one imagined app. `prompt`, `denial`, and `transfer_claim` are independently assigned tags; none is an audit finding. Version values are review metadata, not necessarily the currently installed build.

| Review | Review version | Reported symptom | Tags |
|---|---|---|---|
| R1 | 3.2 | Location request during onboarding | prompt |
| R2 | 3.2 | Feature fails after declining camera access | denial |
| R3 | 3.2 | Asked for location and removed app after declining | prompt, denial |
| R4 | 3.1 | Thinks the app sends location to a server | transfer_claim |
| R5 | 3.2 | Reports unexpected microphone prompt | prompt |
| R6 | unknown | Believes contacts were uploaded | transfer_claim |
| R7 | 3.1 | Can no longer sign in | other |
| R8 | unknown | Privacy concern with no specific symptom | other |

Of these 8 unique reviews, 3 mention prompts (37.5%), 2 describe denial-related symptoms (25%), and 2 allege off-device transfer (25%). Six reviews carry at least one of the three primary tags (75%): R1, R2, R3, R4, R5 and R6. The sum of tag occurrences is 7, not 7 distinct affected users or 7 confirmed incidents. For version 3.2, there are 4 rows; 3 mention prompts (75% within that sample, not 75% of installs). Two rows have unknown version and remain unknown.

Correctly report **six of eight reviewed rows** with at least one primary tag and **zero confirmed transfer incidents established by this evidence**. Zero confirmed is different from a claim that no transfer occurred.

## Practical verification for your own app

Use a test account and authorized test environment for your own app. Review the app's current public Data safety description, its actual version-specific settings and permissions documentation, and the consent explanations. Track where the user encounters a prompt, whether the relevant feature works when permission is refused, and which app version/form factor is involved. Route alleged off-device transfer to the app owner's privacy/engineering review of its documented data practices and applicable SDKs. The screenshots, review timestamps, and the corresponding authorized internal evidence must refer to the same behavior. Don't ask reviewers to send private screenshots or personal data in public.

For a competitor, restrict analysis to public sources: compare the declared fields and anonymized review themes without treating them as verified misconduct, collecting user information, or attempting to inspect private app systems.

## Where TubeText fits

[TubeText Google Play Reviews Scraper + AI Insights](https://apify.com/tubetext/google-play-reviews-ai) can provide public review text, dates, star scores, version where available, and developer responses, with a country/language filter and optional thematic report. Use the original review rows (deduplicated by stable review identifier where available) to tag observations. Revisit the underlying rows before treating an AI-generated theme as a count. The product's review output is not a permissions manifest, a device audit, a consent record or a verified data-flow report.

Keep app ID, request country/language, collection date, review version, redacted symptom, tags and source review count. Save separately the date and scope of the official declaration, and an internal evidence state (unknown, pending authorized review, or verified in a specified test). Never copy a reviewer handle or other unnecessary personal data to a public report.

This is a static synthetic example, not an Actor execution, real app assessment or legal finding. Use only authorized data and follow the applicable platform rules.
