# Separate app review observations from the support backlog

An app review that describes a serious bug is valuable product evidence. It is not automatically a customer support case awaiting a conversation.

Apple's [App Store Connect review-response guidance](https://developer.apple.com/help/app-store-connect/monitor-ratings-and-reviews/respond-to-reviews) describes one developer response per review, with publication sometimes taking up to 24 hours. A public response is different from an assigned support ticket with a status and case history.

## Read reviews first, then join only verified cases

[TubeText App Reviews API](https://apify.com/tubetext/google-play-reviews-ai) documents public Apple App Store and Google Play review export: rating, text, date, app version, votes, and Google Play developer reply, plus optional AI insights. It is not an authenticated customer-support ticket system. Its published field list does not establish a support-case ID, assignee, case state, or a complete Apple developer-response feed.

1. Export a defined app, storefront/language, and date or version cohort. Keep review observations with the source and observation time.
2. Count low-rating observations and recurring issue themes separately. Treat a visible developer reply as a response observation, not a solved case. Treat missing response data as unknown unless the source independently confirms there is no reply.
3. Read the actual support queue from an authorized support system, with its own distinct ticket IDs and statuses. For a queue awaiting your response, define the eligible states (for example, new and open) before counting.
4. Use only verified links between review observations and tickets or bug reports. A matching complaint or shared wording alone does not establish that the same person opened a ticket. Do not join on a reviewer name or create support tickets automatically from public reviews.
5. Report review count, issue themes, ticket backlog, and unmapped observations separately. An unavailable support export means the backlog is unknown, not zero.

## Illustrative fixture (fictional, not a live Actor or support-system run)

| Row | Record class | Rating | Public response observation | Support status / verified link |
|---|---|---:|---|---|
| R1 | Review | 1 | Unknown | No verified link |
| R2 | Review | 2 | Visible | Verified link T1 |
| R3 | Review | 5 | Unknown | No verified link |
| R4 | Review | 4 | Unknown | No verified link |
| T1 | Support ticket | — | — | Open |
| T2 | Support ticket | — | — | New |
| T3 | Support ticket | — | — | Pending |
| X1 | Unclassified import | — | — | Open (source unverified) |

- Review observations: 4. Low-rating observations (1–2 stars): 2.
- One visible public response; the other three observations have unknown response data.
- Awaiting-team-response backlog under the example's status definition: 2 distinct verified tickets (T1 and T2). T3 is pending, X1 remains unclassified and R2 does not create a second T1.
- A public response on R2 does not establish that T1 is resolved. The two low reviews remain useful bug-discovery observations even if one is linked to a case.

The fixture checks the separation of the two worklists; it does not demonstrate live data availability, response publication, real ticket resolution, or actual Actor performance.

## Why it matters in practice

The [Session Foundation's published Zendesk digest documentation](https://github.com/session-foundation/session-shared-scripts/blob/main/docs/jobs/zendesk-digest.md#app-store-reviews-are-not-triaged) describes keeping imported app-store reviews out of its awaiting-response queue while retaining review counts. This is an example of an existing team's source-aware triage design, not evidence of a TubeText integration or customer outcome.

The [Ascelerate v0.35.0 release notes](https://github.com/keremerkan/ascelerate/releases/tag/v0.35.0) also illustrate the distinction between replacing a public developer response and successfully publishing the replacement. Do not infer a case transition solely from visible reply text.

For product analysis, use the reviews export to identify repeated pain points and choose which verified issue clusters deserve investigation. For customer-service response metrics, use the authorized system of record.
