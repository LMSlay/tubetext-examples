# Compare click-to-message ads by qualified leads, not just conversations

A video ad that starts many chats may attract people who are not looking for the offered service. A second ad may start fewer chats but produce more qualified prospects. Neither the public creative nor a conversation count alone tells you which ad produces more profit.

This is a static example for a fictional business. No live ads, messages, customer records or advertising accounts were accessed or modified.

## Separate the creative from the observed funnel

Save the exact ad and creative version you are comparing. Use an authorized, aggregate report from your own business to connect the ad to its downstream outcome. Keep these layers apart:

| Layer | Evidence to retain |
| --- | --- |
| Creative | Version, hook, offer, call to action (CTA), eligibility stated on screen or in the script. |
| First message | The version of the actual welcome message or first question shown in the chat, separately from the video. |
| Conversation | The platform-reported conversation-start count, its metric definition, destination and attribution window. |
| Qualified lead | A consistently applied, business-defined eligibility rule and the count that meets it. |
| Purchase | Confirmed paid orders/customers deduplicated under the same business rule and cohort. |
| Economics | Advertising spend, received revenue, refunds, service/product cost, payment and fulfillment fees, and other allocated costs. |

[Meta's Instagram Direct lesson](https://business-auth.facebook.com/business/learn/lessons/instagram-dm-ads) defines attributed conversation starts using an inactivity rule (at least seven days). It is not a unique-customer count. Its [lead optimization lesson](https://business-auth.facebook.com/business/learn/lessons/optimize-leads) distinguishes conversation metrics from lead outcomes and recommends comparing lead costs under the same scope. Your actual qualification criterion and collected payments need their own evidence. Do not relabel every chat as a lead.

## Synthetic comparison

Assume the same currency, closed acquisition period, sufficiently mature follow-up window and comparable attribution rules. Each fictional chat is matched to at most one lead, and each paid customer is matched within that same chat cohort. Counts are complete in this example.

| Metric | Creative A | Creative B |
| --- | ---: | ---: |
| Spend | $100 | $100 |
| Started conversations | 20 | 10 |
| Qualified leads | 4 | 6 |
| Paid customers | 1 | 3 |
| Cost per conversation | $5.00 | $10.00 |
| Qualified / started | 20% | 60% |
| Cost per qualified lead | $25.00 | $16.67 |
| Cost per paid customer | $100.00 | $33.33 |

A is cheaper per conversation. B is cheaper per qualified lead and paid customer in this fixture. That does **not** establish statistical significance, attributed incremental sales, or the profit of either creative. Revenue, refunds and all relevant costs were not provided.

If an ad dashboard reports views, do not call those unique people reached unless its metric says so. If qualification is unreported, cost per lead is unknown. If a complete cohort has zero qualified leads despite nonzero spend, the result is undefined, not $0. If a follow-up window is still open, mark the outcomes provisional rather than counting pending prospects as failures.

## Use the creative analysis to design a controlled comparison

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer/output-schema) documents AI fields for the hook, angle, offer, script, CTA and shot list for authorized ad material. Use them as hypotheses for creative review, not as proof of what was delivered or how a buyer reacted.

For example, a fictional local repair company can compare:

- A: generic message CTA; an independently documented welcome message asks what the viewer wants.
- B: ad explains the supported service and region; its opening message asks one concrete question about the type of repair.

If both creative and welcome message changed, their effects are confounded. For a later authorized comparison, hold the welcome message constant while testing the ad, or hold the ad constant while testing the opening prompt. Record destination, targeting/placement scope, offer, currency and response-time policy. Match the actual version and event definitions before comparing; a public competitor's CTA does not reveal its private chat flow, sales, audience or spend.

Use aggregate, permissioned metrics; do not upload customer messages, contact information or payment records to a public recipe or infer an individual's intent from their chat. This guide neither configures conversion tracking nor runs a campaign. If the data do not support a result, leave it unknown.
