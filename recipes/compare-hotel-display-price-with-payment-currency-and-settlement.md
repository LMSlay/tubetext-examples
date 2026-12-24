# Compare a hotel display price with payment currency and settlement

A total displayed by a hotel comparison site and the amount collected by a card issuer are different observations. Even when a room quote includes mandatory taxes, a later payment may have an exchange-rate adjustment, a different charge currency, a different payment date, or a separate hotel collection.

## Capture three distinct values

1. **Displayed quote:** hotel and exact room/rate, dates, guest count, cancellation terms, membership eligibility, vendor, displayed currency, amount and observation time. Record the inclusion label for taxes and fees.
2. **Merchant's current checkout or confirmation:** exact charge currency, amount and due date for each payment; onsite mandatory collections; conditional costs; and whether any quoted adjustment is already included. Verify the same itinerary and rate terms. The merchant may collect only part of the total online.
3. **Settlement:** actual billed currency and amount for each completed transaction, based on the card statement or bank receipt. For future payments use explicitly assumed exchange rates, timestamps and issuer fees. A future conversion is an estimate, not a bank quote.

A November 27, 2026 [traveler discussion](https://www.reddit.com/r/FilipinoTravel/comments/1y6kdzo/help_ano_tong_agoda_fees/) illustrates the distinction: the traveler described a pay-later booking originally totaling JPY 112,515 and a confirmation quoting a JPY 118,141 equivalent that already contained a 5% adjustment. The second reservation lacked the same notice. The report does not verify the later card debit. Do not apply a universal 5% charge or assume both rooms had identical conditions; the quoted adjustment is specific to the evidence for that booking.

## Compare without double counting

The figures below are **invented**, not live rates or card terms. Suppose the merchant shows a JPY 105,000 stay total after a JPY 5,000 adjustment, and the payment schedule specifies JPY 90,000 online and JPY 15,000 at arrival, both included in that total.

| Offer | Native total | Included/extra reconciliation | Estimated PHP at hypothetical 0.42 PHP/JPY |
| --- | ---: | --- | ---: |
| A | JPY 105,000 | 90,000 online + 15,000 onsite; adjustment already included | 44,100 before issuer fees |
| B | JPY 97,000 | Verified 3,000 mandatory onsite is **excluded** | 42,000 before issuer fees |
| C | JPY 98,000 | Mandatory onsite amount or charge currency unverified | Unknown, do not definitively rank |

For A, adding the 15,000 again would produce an incorrect JPY 120,000. Adding the adjustment a second time is also incorrect. If the hypothetical card issuer charges 2% on the online payment only, and the onsite payment uses that same hypothetical exchange rate without a fee, the estimate is PHP 44,856 (37,800 online + 756 fee + 6,300 onsite). If both payments incur the same 2% fee, it would instead be PHP 44,982. The future exchange rates may differ by payment date. A refundable deposit is a distinct cash-flow item, and a conditional charge is not necessarily an unavoidable stay cost.

Compare matching guest/room/rate terms only, including any required membership fee or separate cancellation cost. Where charge currency, mandatory amounts or a needed conversion rate is unknown, leave the definitive ranking unresolved.

## What the sources actually provide

[Google Hotel Center's taxes and fees policy](https://support.google.com/hotelprices/answer/6064432?hl=en) requires partners to account for mandatory charges, including ones collected at the property. Its [price accuracy policy](https://support.google.com/hotelprices/answer/6064419?hl=en) expects the matching total on the linked booking page. These policies are requirements, not evidence that a particular historical displayed quote or future card settlement was accurate.

The authorized [Booking.com Demand API pricing guide](https://developers.booking.com/demand/docs/accommodations/prices-accommodations) separates pre-booking amounts, preview totals and online collection. Its [payment schedule documentation](https://developers.booking.com/demand/docs/payments/payments-schedules) distinguishes displayed amounts, actual scheduled charges and onsite expenses. A null field is not necessarily zero; conditional expenses may still apply. Read these docs as a data-model reference, not permission to access a provider's private API or create an order.

[TubeText Google Hotels Scraper](https://apify.com/tubetext/google-hotels-scraper) documents displayed nightly and stay prices, currency and a tax inclusion field; optional booking offers include vendor, nightly/stay amounts and room types. See the [output schema](https://apify.com/tubetext/google-hotels-scraper/output-schema). The documented output does not establish a merchant's final charge currency, future FX rate, issuer fee, individual membership entitlement, payment schedule or card settlement. Use such permitted snapshots for candidate comparison, then verify directly with an authorized merchant checkout or your own records. Do not substitute card estimates for bank statements or claim a completed booking.

This is a static checklist with fictional comparison calculations, not a live quote, hotel reservation, financial recommendation or Actor run.
