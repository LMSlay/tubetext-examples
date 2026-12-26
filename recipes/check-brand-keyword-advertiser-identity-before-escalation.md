# Compare advertiser identity with brand-keyword ad results

A search for a brand's own advertisements is not the same as a search for all ads mentioning that brand. A trademark mention or unfamiliar advertiser is not, on its own, evidence of impersonation. Resellers, distributors and ordinary comparisons may also appear.

## Define the review scope

For a brand you own or are authorized to monitor, maintain an owner-confirmed inventory of official advertiser Page IDs and authorized partner Page IDs, including the approved destination domains, markets and validity dates. Keep the underlying permissions evidence private.

Use two distinct views of public ad data where access and use are permitted:

- First-party inventory: adverts associated with known advertiser Pages.
- Discovery: keyword matches across advertisers, with the country, ad format, observation time and active-only filter recorded.

Compare unique ad IDs, not row counts across repeated keyword searches. The discovery view is bounded by what the Ad Library makes available and what your search returns; zero matches does not establish absence of misuse. It also does not verify ownership or authorization.

## Fictional review sheet

These invented IDs and reserved example domains illustrate triage only. Assume the brand owner identifies page P1 with brand.example and authorized partner P2 with retailer.example, in the observed market.

| Observed ad | Page | Displayed landing domain | Review state |
| --- | --- | --- | --- |
| A1 | P1 | brand.example | Known page-domain pair |
| A2 | P2 | retailer.example | Known authorized pair |
| A3 | P3 | other.example | Unlisted pair; human review |
| A4 | P1 | new-destination.example | Known page, unfamiliar destination; human review |
| A5 | P4 | Missing | Insufficient destination evidence |
| A3 (additional keyword) | P3 | other.example | Same ad; do not count twice |

Five distinct ad IDs from six rows: two known pairs, two unlisted or changed pairs for review, and one missing destination. None is automatically confirmed as deceptive. A pair on an owner's list may still warrant review if an ad's copy or scope is inconsistent; the list is not a safety guarantee.

Record the public Ad Library URL, advertiser Page ID and display name, advertised destination if shown, market, dates, observation timestamp, relevant public ad context and current owner-confirmed authorization status. Keep authorized partner changes separately. Do not collect private messages, order confirmations or customer data for this public-discovery sheet. Do not open a suspicious destination to test checkout, enter credentials or contact its operator. A rights owner or qualified team can decide whether an observed candidate warrants action through the platform's appropriate official process.

## Separate change monitoring from initial discovery

A previously observed ID might have a changed destination or no longer appear in the current result set. Keep the observation date and scope on each record, and mark an absent result as not observed under those settings rather than deleted or removed. Compare updated snapshots separately from new-ID-only exports. Do not estimate lost sales or advertising return from matching text, a changed destination or overlapping dates; that requires a separate authorized performance analysis.

## Where TubeText fits

[TubeText Meta & Facebook Ad Library input](https://apify.com/tubetext/meta-ad-library-videos/input-schema) documents distinct `brands` (advertiser page) and `keywords` (matching ads across advertisers) filters; `adTypes=all` includes non-video formats. `onlyNew` skips previously delivered IDs for the same query and country. The [output schema](https://apify.com/tubetext/meta-ad-library-videos/output-schema) lists the Ad Library ID, page ID, copy, destination and date fields, some of which may be null. These public observations help triage; they do not determine trademark rights, completeness, advertiser authorization, actual redirects, or enforcement outcomes. Meta [describes its own impersonation and deceptive-link protections](https://about.fb.com/news/2026/03/meta-launches-new-anti-scam-tools-deploys-ai-technology-to-fight-scammers-and-protect-people/). Use the platform's official process under the rights owner's authority.

No actual ads, advertisers, unverified allegations, automatic reports or API runs are represented in this example.
