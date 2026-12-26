# Compare hotel gross rates with posted card and property credits

A hotel rate and a traveler-specific credit are different records. A $500 public quote is not a $200 public quote simply because an eligible traveler may receive a $300 card statement credit. Comparing two hotels or sellers requires matching the stay and keeping each benefit separate.

## Build the comparison in four layers

1. **Gross booking quote:** exact property, room, dates, guests, currency, observation time, rate restrictions, tax treatment, cancellation deadline, and the amount actually due at checkout.
2. **Card statement credit:** eligible card/account, booking channel and program, remaining benefit balance, charge processing date, posted credit and possible reversal. Unknown eligibility or unposted credit is not an actual deduction.
3. **Property benefits:** breakfast, applicable on-property credit, late checkout or upgrade. Distinguish availability, restrictions and the amount actually applied on the hotel folio.
4. **Loyalty benefits:** qualifying stay, credited points and nights, program identity and status benefits. Record points separately; don't value an unconfirmed upgrade as cash.

For example, the [American Express U.S. lodging credit terms](https://www.americanexpress.com/en-us/travel/benefits/lodging-credit/) describe qualifying prepaid hotel bookings and a semiannual allowance. They provide a separate processing deadline and allow up to 90 days for credit posting. The terms also specify a new two-night minimum for Fine Hotels + Resorts bookings to qualify for the lodging credit starting January 1, 2027. That condition is about the credit, not a universal ban on one-night hotel reservations. Check the terms applicable to the actual card and reservation date.

The [hotel-program benefits page](https://www.americanexpress.com/en-us/travel/platinum-card-hotel-programs/) describes eligible property benefits and possible hotel loyalty earnings for participating program bookings. Confirm the applicable hotel and rate, actual membership details, and completed stay. A seller logo, a prior stay at another hotel, or a public listing is not proof of entitlement.

## Fictional worked example

Assume matched two-night quotes, including the same taxes, for the same room and cancellation conditions: direct $490 and qualifying prepaid portal $500. The table shows net room-payment cash flows **only after the relevant card credit has actually posted**.

| Posted card credit | Portal net room payment | Difference from $490 direct quote |
| ---: | ---: | ---: |
| $0 | $500 | $10 more |
| $80 | $420 | $70 less |
| $300 | $200 | $290 less |

Before the credit posts, record $500 paid and the potential credit separately. If there is no evidence of the remaining card allowance, the expected adjustment is unknown, not automatically $300.

Now assume the portal booking also includes an on-property credit up to $100. The guest incurs $40 of eligible restaurant charges, and the folio shows a $40 adjustment. Net additional restaurant payment is $0. The unused $60 has not become a cash refund, and the hotel room price is not reduced by another $100. If the guest instead buys $130 of eligible extras and $100 is applied, the extras cost $30. Record the property credit once, against the charges it actually offsets. If a card credit is later reversed, update the actual net payment instead of retaining the earlier savings.

This example excludes any credit card annual fee, other charges and opportunity costs; it isn't a complete valuation of the card or a recommendation to subscribe. Do not book or spend merely to use an allowance.

## Where to use TubeText

The [TubeText Google Hotels API](https://apify.com/tubetext/google-hotels-scraper/output-schema) documents dated public price observations, nightly and total rates, currency, displayed tax labels and optional booking site offers. It can provide comparison inputs, subject to the source's permitted access. It does not query private card statements, confirm all program offers, track an individual's unused allowances, validate loyalty eligibility or determine the amount ultimately paid at a hotel. Obtain those records from the actual traveler or authorized account systems.

Use the [documented pricing](https://apify.com/tubetext/google-hotels-scraper/pricing) when planning a data collection budget. This is a static synthetic comparison; no hotel search, booking, private account lookup, or paid Actor run was performed for the example.
