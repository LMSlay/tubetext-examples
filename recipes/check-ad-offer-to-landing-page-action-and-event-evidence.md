# Check an ad's offer, landing-page action, and event measurement separately

If people reach a landing page but a rarely recorded button click suggests little interest, there are several different possible explanations. The offer and next step may be mismatched, the button may be broken, the measurement may be incomplete, or users may simply decide against the action. A [public SaaS advertising discussion](https://www.reddit.com/r/AskMarketing/comments/1ytogmy/whats_wrong_with_my_campaign/) describes a discount promotion coupled with a demo-booking action and a low reported landing-page click rate. No confirmed fix or attributable improvement was reported.

## 1. Capture the promise and the action, not just matching words

For each authorized creative, store an ad or creative identifier, market/language, version and observation time. Keep these layers separate:

| Evidence layer | What to record |
|---|---|
| Creative evidence | On-screen or spoken offer, product, conditions and requested next step; timestamp/source |
| Ad configuration/source metadata | Actual configured button text and destination when known; retain source and observed date |
| Landing-page evidence | Final observed URL after authorized navigation, offer terms, visible button, resulting action, market/device and observation time |
| Event evidence | Whether the intended action was actually observed, whether the corresponding event was collected, whether the confirmed business outcome occurred |

For ad A promising “Get 20% off,” a page repeating that promise but offering only “Book a consultation” should be marked **action friction to investigate**, not automatically a false claim or a failed campaign. It may be deliberate if the offer requires a consultation. Verify the disclosed eligibility and how a user can obtain it. An identical button label does not prove the button works.

Distinguish changes in URL from changes in destination content. For example, a tracking parameter alone does not establish different product content; a redirect to a different product or an unavailable offer warrants review. Do not declare a platform policy violation from creative text alone. [Google's destination mismatch policy](https://support.google.com/adspolicy/answer/16428020) specifically addresses displayed/final domains, redirects (with some permitted exceptions) and tracking URLs; it is not a universal rule for semantic CTA alignment across every platform.

## 2. Check measurement before interpreting the rate

Fictional observations, not a campaign diagnosis:

| Observation | Result |
|---|---|
| 100 eligible measured sessions; 0 observed default outbound click events; button opens a same-page dialog, but no dedicated button event verified | Actual button-click numerator unknown, not a proved 0% button response |
| 100 eligible measured sessions; 8 distinct sessions have the validated dedicated button-click event; 10 total event occurrences | Session click rate 8%, not 10% |
| 3 distinct sessions complete a confirmed form in the same 100-session cohort | Completion rate 3%; 8 clicked does not mean 8 leads |
| Same mock action visibly opens dialog but analytics event absent under consent-denied state | Measurement unavailable for that test; not proof of a broken button |
| Page opens, but approved demo action does not proceed in an authorized functional test | Functional failure to investigate, independent of whether a click event fires |

[GA4 enhanced measurement](https://support.google.com/analytics/answer/9216061) documents its automatic outbound event (and exceptions for cross-domain settings). A button that remains on the page requires appropriate separate measurement, as described in the [outbound-click tutorial and linked internal-button guidance](https://support.google.com/analytics/answer/13566436). Use the site's authorized measurement tools to confirm what is recorded, e.g. [DebugView](https://support.google.com/analytics/answer/7201382) with applicable consent and debug settings. Do not bypass privacy controls or treat testing events as user conversions. An event that works today does not recover missing historical clicks.

Use the same cohort, traffic channel, page version, reporting window and denominator for comparisons. If a numerator is an event count rather than unique eligible sessions, label it accordingly. A verified current click signal does not prove form completion or revenue. [Reddit's advertising guidance](https://www.business.reddit.com/learning-hub/articles/small-business-digital-advertising-guide-smb) treats landing-page changes as hypotheses to test with performance data.

## 3. Where TubeText fits

The [TubeText Video Ad Analyzer output schema](https://apify.com/tubetext/video-ad-analyzer/output-schema) documents creative ID/source where available, ad copy, hook, offer, CTA, transcript and shots. Its [input schema](https://apify.com/tubetext/video-ad-analyzer/input-schema) describes metadata extraction from a customer-authorized ad-library dataset, including available CTA and landing-page information. The public output schema does not promise independently resolved landing-page behavior or a separate verified final destination field; preserve the upstream metadata separately and mark absent fields unknown.

Use that analysis to build an evidence card for the video and its promise. The campaign owner must supply or independently verify the actual configured destination, landing-page content/actions and consent-respecting event evidence. The Actor does not establish Reddit ad retrieval, tracking correctness, the actual rendered ad placement, campaign performance, or causation. This checklist performs no live advertising, site testing, or Actor run.

*TubeText Labs · Fictional educational example, not a promise of conversion uplift. Product usage may incur charges.*
