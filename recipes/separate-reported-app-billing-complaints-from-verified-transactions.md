# Separate app-review billing complaints from verified transactions

A review that says “too expensive” is feedback about price. A review that says “I was charged after canceling” is a report to investigate. Neither, by itself, is proof of a payment, refund, or wrongful charge.

## Keep the review and billing evidence separate

1. **Define the review sample.** Keep the app, store, locale, review dates, sort order, and collection cap with each export. Deduplicate review edits and exclude developer replies from the denominator. A sample of recent written reviews doesn't represent all buyers.
2. **Tag what the text actually says.** Distinguish a price or paywall objection, reported charge, trouble turning off renewal, refund request, and claimed refund. Keep more than one tag if supported. Use “unclear” when the wording doesn't tell you which happened. Check a sample of both flagged and unflagged reviews before trusting automated tags.
3. **Verify payments only with records you're authorized to see.** For your own app, check production payment records or a verified support case. Keep the aggregate separate from the review sample; don't match people using public display names or text. Exclude test records and duplicate events. Separate pending payments, completed charges, renewal turned off, refund requested, and refund completed. A charge record doesn't tell you whether the charge surprised the buyer.
4. **Use separate denominators.** Report “2 of 20 sampled reviews described a charge,” not “10% of customers were charged unexpectedly.” Compare confirmed payments and refunds only within consistently defined cohorts and periods. If you can't access verified payment records, say so.

## Example (fictional)

| Review | What the review establishes |
| --- | --- |
| “I hit a $20 paywall and closed the app.” | Price objection; no reported payment |
| “I got billed after I thought I'd canceled.” | Reported charge; billing and cancellation unverified |
| “I requested a refund yesterday.” | Reported request; refund completion unknown |

In a 20-review sample, a model might flag four reviews for surprise charges, but only two describe an actual charge. That's **two reported charges, zero verified from those reviews**. It doesn't mean zero real payments occurred.

For Google Play, use a [real-time notification](https://developer.android.com/google/play/billing/rtdn-reference) as a signal to retrieve the latest status, not as a standalone payment ledger. For Apple, [notification types](https://developer.apple.com/documentation/AppStoreServerNotifications/notificationType) distinguish renewal changes and refunds. Reconcile with your own authorized records before acting. The [TubeText review API](https://apify.com/tubetext/google-play-reviews-ai) is a source for review analysis, not transaction verification.

[AppSigma's published review study](https://appsigma.io/blog/app-store-reviews-data-study) describes finding price objections among model flags for surprise charges. That's a practical reason to inspect the language behind the label before reporting it.
