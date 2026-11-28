# Preserve the original text when translating Google Play reviews

If you need to quote a reviewer, keep the original text next to any translation. Don't put an AI summary in quotation marks or assume an English copy was written in English.

For an authorized owner of the app, [the Google Play Developer API translation option](https://developers.google.com/android-publisher/reply-to-reviews#translating_review_text) puts the translated copy in `userComment.text` and the source in `userComment.originalText` when a translation is returned. The [field reference](https://developers.google.com/android-publisher/api-ref/rest/v3/reviews#UserComment) says `originalText` is blank if the review was not translated. It also says `reviewerLanguage` comes from device settings and can differ from the language of the review.

**Example (fictional).** A reviewer with an English device writes “Se cierra al iniciar sesión.” Your English export displays “It closes when I sign in.” Save both under the same review ID; count one review, and label the English sentence as a translation. If an analysis says “Login crashes after the update,” don't quote it as the reviewer or add the update detail to the evidence.

For a public review export, keep its raw text, capture date and source settings. Only label the text as verified original if the source identifies it that way or you can check the original view. If you cannot, label it “as returned” and exclude it from any exact-original-quote claim. Track a review ID if supplied, or preserve a row pointer and snapshot for audit without assuming that pointer is a stable review ID.

[TubeText's review output schema](https://apify.com/tubetext/google-play-reviews-ai/output-schema) exposes review text and optional analysis fields. The optional English AI report is separate from the review text. Do not assume the public Actor exposes the developer API's original/translated pair. No Actor run or live review was used for this example.
