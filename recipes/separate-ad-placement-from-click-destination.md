# Meta ad research: separate placement, CTA and click destination

A creative researcher comparing competitor ads needs to know what action each ad asks for. Seeing an Instagram placement or a missing website URL does not establish where an ad sends a person.

[Meta describes click-to-message ads](https://eventsmanager.facebook.com/business/ads/click-to-message-ads) that can open business conversations in Messenger, Instagram or WhatsApp. An advertiser can even configure multiple messaging destinations with routing that differs by user.

## Preserve public observations

The [TubeText Meta Ad Library Actor output schema](https://apify.com/tubetext/meta-ad-library-videos/output-schema) documents nullable `adArchiveId`, `platforms`, `ctaText`, and `landingPage`. Store these separately, plus the ad-library link, source market, observation time and creative ID. These are public observations, not authenticated campaign destination settings. The schema does not document a complete resolved destination-type field.

Use these review labels:

- **Website destination candidate:** a public external website link is supplied; validate that it is actually the destination before treating it as a live landing page.
- **Messaging intent observed:** the copy or button explicitly asks for a chat or message. If the exact messaging app is not given, keep it unknown.
- **Other or unresolved:** missing link, app/store/native form possibilities, generic CTA, or conflicting evidence. Do not invent a website or transfer the placement name into the destination column.

A label from the video itself is another observation; the platform CTA may disagree. [TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) supplies creative analysis, including hook, CTA, script and shot list. Retain the original ad metadata alongside the analysis rather than treating the spoken CTA as authoritative routing.

## Five fictional examples

| Placement | Button | Destination observation | Research decision |
|---|---|---|---|
| Facebook | Shop now | https://example.com/item | Website candidate |
| Instagram | Send message | Not provided | Messaging intent; app unknown |
| Facebook | Chat on WhatsApp | Not provided | Messaging intent; stated app WhatsApp, actual route unverified |
| Instagram and Messenger | Learn more | Not provided | Unresolved |
| Instagram | Learn more | https://example.org/offer | Website candidate |

These five rows illustrate a decision rule; they are not scraped ads. Only the two website candidates belong in a queue to check website availability or compare advertised offers. The two messaging-intent examples may need a different research question about the promise and conversation CTA. Do not start a chat, submit a lead form or trigger an ad test conversion during competitor research.

When evaluating **your own** ads, use authorized campaign configuration and first-party performance reports to verify destinations and outcome definitions. Landing-page visits, conversations, qualified leads and purchases are different events. A public creative's age or CTA is not evidence of any of these outcomes.

This guide uses documented public fields and a static example, not a live run or a promise that every destination is retrievable. Check the Actor's [current event pricing](https://apify.com/tubetext/meta-ad-library-videos/pricing) before collecting ads.
