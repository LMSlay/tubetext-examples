# Check Steam discount wishlist notification eligibility before ranking review spikes

Two games show a similar discount badge, but they may not have triggered the same type of wishlist notification. If reviews rise after a promotion, investigate the feedback without assuming that every wishlister was contacted or that the promotion caused sales.

## Separate promotional eligibility, actual notification and downstream activity

[Steamworks wishlist guidance](https://partner.steamgames.com/doc/marketing/wishlist?l=english) lists three conditions for discount-triggered notifications: a reduction of at least 20%, inclusion of the cheapest game package, and a duration longer than eight hours. A discount purely on a premium package is insufficient. These are notification criteria, not a guarantee that a proposed discount is permitted; consult [Steam discounting rules](https://partner.steamgames.com/doc/marketing/discounts) for the separate scheduling and eligibility restrictions.

For email, Steam also describes a usual two-week cooldown for the same app ID across notification types, possible longer periods at busy times, verified addresses and recipient preferences. Delivery can be delayed. Release and demo-related notifications are distinct from price-promotion triggers. Do not infer who received an email from a public sale page.

## Static discount checklist

Assume the proposed campaigns are fictional and otherwise permitted for the respective games. Prices are illustrative; this checks the discount-trigger criteria only.

| Candidate | Cheapest package before → during | Premium package before → during | Duration | Discount-trigger criteria met? |
|---|---|---|---|---|
| A | $25 → $20 | $40 → $32 | 72 h | yes |
| B | $25 → $25 | $40 → $20 | 72 h | no; cheapest unchanged |
| C | $25 → $20.25 | $40 → $28 | 72 h | no; cheapest 19% off |
| D | $25 → $20 | $40 → $32 | 8 h | no; not longer than eight hours |
| E | $25 → $18 | $40 → $32 | 9 h | yes, subject to other rules |

A meets the boundary at exactly 20%; E at 28%. B's visible 50% premium-package discount is not sufficient. A and E may still send fewer emails than their wishlist stock because the trigger is not a recipient count.

## Compare the actual evidence

Suppose the studio's authorized records for A show 10,000 wishlist entries at the beginning of the sale, 6,000 email notifications sent during the promotion, and 900 visits attributed to email in the corresponding store traffic report. These are separate counts, not a verified person-level funnel. The raw visits-per-sent-email ratio is 15%; only call it a unique-recipient click rate if the report definitions verify that denominator and counting unit. The unsent 4,000 difference alone does not reveal why anyone was excluded, nor does it establish that 6,000 people opened or saw the message.

Separately, a fixed-scope public review sample for A contains 80 distinct reviews, 16 of which mention controller reconnect problems. That is a 20% observed review-theme share, not 16 notification-generated sales. A prior comparable review sample might contain 50 reviews and 10 such mentions (also 20%). The count rose while the share stayed flat. Review volume and notification exposure are not interchangeable.

Steam's wishlist help points authorized developers to the detailed wishlist breakdown for notification reporting and to the app traffic breakdown for visits. Use the financial report's actual definitions, relevant dates and purchase counts for conversion analysis. Record sale start/end, edition, assigned app ID, notification type, send period and report cutoff; avoid guessing missing fields. If a different promotion or update occurred in the same window, mark it as a competing explanation.

[TubeText Steam Reviews Scraper](https://apify.com/tubetext/steam-reviews-scraper/output-schema) documents public review content and metadata. It can support issue-theme review sampling by game and observation window; it does not read private wishlists, send logs, open rates, marketing attribution or developer revenue. Competitor notification/report data must remain unknown absent an authorized export or verified public statement.

This guide uses static examples only. No campaign, price change, notification, Actor run, private report access or sales forecast was performed.
