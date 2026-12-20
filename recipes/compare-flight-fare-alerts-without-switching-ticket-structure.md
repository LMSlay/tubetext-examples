# Compare fare alerts without switching ticket structure

The same flights can appear under more than one ticket arrangement. A cheaper offer with the same flight numbers is not necessarily a price drop on the offer you were watching.

### Keep the flight match separate from the offer match

- **Flight match:** Compare the ordered flight numbers, airports and dates, including the local date at each connection. Record the observation time so a stale quote isn't mistaken for a comparable offer.
- **Offer match:** Compare the seller, cabin and fare conditions, currency, and which segments are issued together. If tickets are separate, record exactly where they split: **between outbound and return**, **between connecting flights within one direction**, or **unknown**. A whole-trip total, a single checkout or the same carrier doesn't answer that question.
- **Connection handling:** If a seller offers a missed-connection product, read what it covers for the offer you saw and how the seller helps. A credit or seller-managed rebooking is a separate product, not evidence that the carrier issued one through ticket. Leave unknown terms unknown.

### What to report

| Synthetic earlier → later result | Alert output |
| --- | --- |
| $410 → $360, identical flights, confirmed same ticket structure, seller and fare terms | Comparable displayed offer is $50 lower at the recorded checks |
| $410 → $360, identical flights, but the cheaper result splits the outbound connection | Alternative split-ticket offer appeared; don't report a $50 price drop on the original |
| Round trip shows “separate tickets”; outbound alone has no warning | Split scope unconfirmed; check the issuer's segment grouping instead of assuming intra-direction self-transfer |
| Seller shows connection credit only on the later quote | Terms differ; list the alternative separately before comparing prices |

[Google Flights help](https://support.google.com/travel/answer/11583641?hl=en-ws) illustrates a virtual-interline offer that can buy separate tickets together. [easyJet Flight Connections](https://flightconnections.easyjet.com/en/support/connect-sure) and [Kiwi Connection Protection](https://www.kiwi.com/en/help/kiwi-com-guarantee-260/article/what-s-connection-protection-558/) illustrate seller-specific coverage; verify the actual terms rather than extrapolating from the examples.

[TubeText Google Flights](https://apify.com/tubetext/google-flights-scraper/output-schema) describes flight segments, prices and some booking options. Those can help locate quotes; they do not establish ticket grouping, check-through, a carrier's missed-connection obligation, or live availability. This is a static comparison example, not a live price or booking check.
