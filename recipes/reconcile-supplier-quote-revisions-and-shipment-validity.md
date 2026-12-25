# Reconcile supplier quote revisions and freight validity before accepting a change

**Static worksheet for authorized procurement records, not a live quotation or legal determination.** A marketplace listing, an open supplier quote, an accepted order, and a carrier quote can all have different prices and time limits. Do not let a newly displayed price overwrite the agreed purchase record.

## Why a versioned worksheet helps

A [buyer discussion](https://www.reddit.com/r/Alibaba/comments/1yat22a/a_large_supplier_is_trying_to_adjust_pricing/) describes a packaging fee paid twice and an additional ink charge requested after design approval. The account is self-reported; the eventual settlement and contractual rights are not established.

[Alibaba's December 17, 2026 seller guidance](https://seller.alibaba.com/us/blogs/expired-wholesale-quote-requote-us-sellers) distinguishes an unaccepted expired offer from an already agreed order and recommends a numbered revision for changed terms. It is explanatory guidance, not a universal contract rule. The [US International Trade Administration pro forma invoice guide](https://www.trade.gov/pro-forma-invoice) identifies quantity, extended price, delivery point, payment, shipping date and validity among the relevant fields. [Freightos's published operating procedure](https://www.freightos.com/standard-operating-procedure/) distinguishes departure-specific dynamic rates and dated static rates; it specifies conditions about loading or gate-in and adjustments to booked freight, with lane-specific and other exceptions. These rules are specific to the relevant quote/provider.

Freight procurement is a real commercial market: Freightos's [Q3 2026 report](https://www.sec.gov/Archives/edgar/data/1927719/000110465926130865/tm2630298d1_ex99-1.htm) reports $7.8m revenue and an IFRS loss of about $2.3m. Freight transaction value is not the provider's revenue or the amount saved by buyers.

## Preserve independent records

Use buyer-owned RFQs, supplier quotes, messages and freight records shared with permission. If you already have a permitted supplier-discovery export, preserve the source and capture time as a separate candidate row. The existing [TubeText Alibaba & Yiwu image finder schema](https://apify.com/tubetext/alibaba-yiwu-image-search/output-schema) describes a lowest listed price, range, currency, MOQ and supplier fields, along with estimated delivery and search timestamp. It does not document an accepted quote revision, contract validity, Incoterm, or binding freight cost. Source terms and relevant permissions govern any collection; use licensed sources or authorized exports, not systematic collection without required permission.

Build a separate record for each received quote:

- Supplier or freight provider, quote ID, revision, issued time, expiration and its timezone, and validity event (acceptance, named departure, cargo receipt, gate-in, or other exact condition).
- Specification revision, quantities and units, packaging, currency, unit price and extensions, named Incoterm and edition, origin/destination, included/excluded freight and insurance.
- Buyer acceptance event and version, seller acknowledgement/performance if relevant, linked order, deposit/actual debits, and separate production readiness and shipment events.

ICC [Incoterms guidance](https://academy.iccwbo.org/incoterms/article/incoterms-2020-exw-or-ddp/) distinguishes EXW and DDP responsibilities; compare the actual delivery point and agreed edition, not just an acronym. Incoterms do not establish title transfer, payment status or all the legal terms. Do not substitute a false destination to change fees.

## Synthetic review sheet

All prices and deadlines below are fictional USD quotes. For examples Q1–Q4, the offer is for 500 units at $4.00, or $2,000, with a $200 packaging setup. Its cutoff is explicitly December 12 at 17:00 UTC, inclusive.

| Case | Evidence received | Worksheet state |
|---|---|---|
| Q1 | No acceptance, buyer returns Dec 13; new offer $4.20/unit | Requote; $100 goods-price difference, not an incurred charge |
| Q2 | Both parties documented the original $2,200 package on Dec 11; Dec 13 seller proposes $150 added setup | Proposed amendment; original accepted version preserved; actual debit not shown |
| Q3 | Buyer approved a different packaging artwork than supplier's referenced version | Scope mismatch; reconcile version before comparing prices |
| Q4 | Supplier proposes EXW at a different location rather than quoted DDP | Delivery obligation mismatch; no like-for-like saving calculation |
| F1 | Freight $600 booked Dec 10; quote requires named origin gate-in by Dec 20; cargo admitted Dec 19 | Meets stated gate-in condition; check the other contract terms |
| F2 | Same $600 but actual gate-in Dec 21, additional $80 requested; responsibility/approval unknown | Validate exception, readiness, responsibility and applicable rules; $80 requested, not paid |

Q2 agreed amount remains $2,200 in the worksheet until a valid amendment is documented; the requested $2,350 amount is not an actual payment. For F1/F2, don't use the booking date as the gate-in date. A departure-based quote needs its own event check. Unknown event or timezone means unknown validity, not automatic expiry. Provider rules can protect some shipments received sufficiently early or delayed by the provider; a late event alone does not prove an additional charge is justified.

## Check before changing a purchasing decision

Compare only identical scope and units; retain every old version and record which one was accepted. Separate quotation expiry from contract formation, payment, production and logistics milestones. Present requested, agreed, invoiced, paid and separately disputed amounts as different states. Escalate uncertain formation or disagreement to the appropriate procurement/contract team; this worksheet does not adjudicate a dispute or promise a refund.

This is a static example. No supplier was contacted, order accepted, quote retrieved, shipment booked, or Actor executed.
