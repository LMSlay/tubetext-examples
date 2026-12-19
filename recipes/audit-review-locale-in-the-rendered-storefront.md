# Audit review language in a localized storefront

A translated product title doesn't establish that a review widget localized its labels or that the reviews themselves were written in the selected language. Record these checks separately.

| Synthetic observation | What to record |
| --- | --- |
| French storefront: product title and widget labels in French, body originally in Spanish | Labels match target; source Spanish; don't count the review as French |
| French storefront: product title translated but “Write a review” remains English | Product check passes; widget label mismatch |
| French view shows a verified French translation of the same Spanish review | Keep both as versions of one originating review |
| Widget hasn't loaded, or original text is unavailable | Not checked or source unknown; not zero reviews and not a translation pass |

Pin product/locale URL, storefront market, observation time and review ID when available. Compare the rendered page with the translation record for the product; record missing, stale and fallback separately. If the widget only shows translated text, do not reconstruct the original language from the storefront or the reviewer profile. Google Play's [reviewerLanguage field](https://developers.google.com/android-publisher/api-ref/rest/v3/reviews#UserComment), for example, can refer to device settings rather than the text.

For analytics, keep requested locale, rendered label language, source-text language and displayed-body language distinct. A review copied to a translated view is not new feedback. This is a read-only acceptance example: it does not change translations, locale settings, or retailer widgets.
