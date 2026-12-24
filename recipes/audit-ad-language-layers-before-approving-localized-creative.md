# Audit the language layers of a localized video ad before approval

A localized ad may have translated primary copy, a separately translated headline, dubbed speech and captions that still belong to another language. These layers should be reviewed separately. A [November 2026 advertiser discussion](https://www.reddit.com/r/FacebookAds/comments/1xy1p5f/displaying_in_arabic/) reports unexpected Arabic copy and identifies an enabled text-translation enhancement; the operator did not confirm a subsequent fix. Another [September report](https://www.reddit.com/r/metaads/comments/1wh451u) describes dubbed speech paired with English subtitles despite the operator's reported settings. Neither report establishes how often this occurs or its effect on conversions.

[Meta's overview of Advantage+ creative](https://en-gb.facebook.com/business/ads/meta-advantage-plus/creative?locale=en_GB) describes separately supported audio and text enhancements and recommends reviewing previews. Its [FunPlus case study](https://business.facebook.com/business/success/2-funplus?locale=en_GB) describes a text-translation feature within Advantage+ creative, not translation of all video layers. A preview is not an exhaustive sample of every delivered combination.

## Make a language-layer ledger

For each owned or authorized creative revision, define the intended language of primary copy, headline, spoken voice, captions, on-screen product claim and call to action. Record any deliberately mixed-language elements and the human review requirements. Treat the final observed preview as a separate record with a revision, placement, language-selection context and time.

The following sample uses fictional ad variants; intended French is `fr` in all six. If a layer is not required for the specific creative, document that in the approved brief instead of filling a missing language with a guess.

| Variant | Copy | Headline | Voice | Captions | Assessment |
| --- | --- | --- | --- | --- | --- |
| A | fr | fr | fr | fr | language labels agree |
| B | fr | fr | fr | en | caption mismatch |
| C | fr | en | fr | fr | headline mismatch |
| D | fr | fr | en | fr | voice mismatch |
| E | fr | fr | unknown | fr | incomplete check |
| F | fr | fr | fr | fr | separate claim/meaning review still required |

A language detector or a translated transcript is not semantic approval. When price, discount conditions, measurements or product names appear, have an authorized reviewer compare the exact source meaning, spoken claim and displayed text. For example, two French captions may differ on whether an offer applies only to a subscription. Both have the right language; one may communicate the wrong offer.

[TubeText's Video Ad Analyzer input](https://apify.com/tubetext/video-ad-analyzer/input-schema) offers an output language and optional translation of spoken/on-screen text. Keep analysis-translation language distinct from observed asset language. [Its output schema](https://apify.com/tubetext/video-ad-analyzer/output-schema) includes hook, offer, claims, transcript and shot analysis; [Meta Ad Library export](https://apify.com/tubetext/meta-ad-library-videos/output-schema) records public media and copy when available. These can support review of an observed creative, not establish which personalized variant a viewer received or whether the ad owner approved it. Use your own authorized previews and actual evidence for approval; leave unobserved layers unknown.

This is a static QA example, not an ad launch, live Actor run, claim of platform failure rate, or conversion forecast.
