# Check a public Substack fold before calling an export incomplete

A Substack email can show a button where the public web article has several paragraphs. That alone does not mean the text is paywalled or missing. [Substack documents](https://support.substack.com/hc/en-us/articles/55270576526484-How-do-I-add-a-collapsible-content-block-to-a-post-on-Substack) that readers can expand a block on the web or in the app; the email button opens the web article with the block expanded.

## Use the public web article as the control

1. Open the exact permalink as a public reader. Expand the block and note a heading and a short, distinctive marker from its body. If you hit a subscriber gate, stop rather than assuming more public text is available.
2. Match the same source URL in your export. In a consolidated article record, a ZIP's `articles.json`, or a Markdown pack, check that the heading and body marker survive together in the expected section. Record which output you checked.
3. Do not count the toggle caption or a repeated heading elsewhere in the article as a pass. If only one format loses the body text, report that format instead of assuming that the post was never fetched.

For a synthetic example, the public article mentions **Field notes** in its opening. Its expandable Field notes section contains a paragraph about a **rain gauge reset code**. An archive with the introductory mention and the button label but no reset-code paragraph fails the body check, even if the post itself was found. This differs from [checking whether a delivered email predates a web edit](substack-email-vs-edited-web-version.md): no edit or account access is needed to explain the presentation difference.

The [TubeText Substack Research Archive](https://apify.com/tubetext/substack-research-archive) is for public research sources. Its `complete=true` describes traversal, not preservation of every nested block. This is an acceptance check, not a claim that the current Actor drops or retains folds. No Actor was run and no subscriber copy was used.
