# Verify summary language after switching models

A German transcript and a German interface do not prove the generated summary is German. Check the requested output language, template headings and generated prose independently. If the destination does not support an explicit language setting, record that limitation rather than assuming it follows the interface.

## Hold the input constant

Use a short synthetic German transcript with one decision, one action item and an English product name that should remain unchanged. Keep the input revision, summary template and explicitly requested output language fixed while changing the model or endpoint. Record the effective template version and language setting if the tool exposes them.

| Action | What to check |
| --- | --- |
| Generate with model A, German requested. | Headings such as `Beschlüsse` and `Nächste Schritte` are in German; the prose is German and still represents the same decision and action. |
| Switch to model B and generate again. | The requested language holds in both headings and prose. German prose under English template headings is a separate failure from English prose under German headings. |
| Regenerate on model B. | The language preference and chosen template survive regeneration; inspect the new output, not a cached result. |
| Change only the interface language. | If the output language is explicitly pinned and the destination promises to honor it independently, the selected language should not change. Verify any intentional product fallback separately. |

Use an independent check for a verbatim quote or product name; keeping a proper name unchanged is not a failure to localize. For intentionally mixed-language notes, write down the expected behavior before evaluating the result. Verify exported or shared output separately if it uses a different renderer.

A [public summary-language report](https://github.com/naxhq/NexQ/issues/306) motivates this synthetic checklist. It does not identify the cause or show a run of that application. TubeText can provide transcript input for supported sources; the downstream summary tool controls its output language and templates.
