# Check what an OttoKit transcript workflow shares before sending it

A workflow that doesn't share its account connection can still share customer data. [OttoKit's URL-sharing guide](https://ottokit.com/docs/share-workflows-with-url/) says a shared copy can include trigger responses, step test results, mapped data, and values entered manually. Leaving its recipient restriction blank allows anyone with the link to access it. [Workflow export as CSV](https://ottokit.com/docs/export-import-workflows/) is different: OttoKit documents an export of selected apps and events without mapped data or account credentials. Here CSV means workflow configuration, not a transcript export.

| Fictional workflow content | Before sharing a link |
| --- | --- |
| Trigger sample has a real transcript, recording URL, or customer email | Use a clean example with entirely fictional samples. |
| Output from a previous test includes a signed file URL | Don't share that test result; check the copy rather than just the visible field mapping. |
| Request has a typed secret, or a URL pointing to an owner-funded endpoint | Do not include it. A value typed into a field is not equivalent to a protected account connection. |
| Recipient only needs the apps and events | Prefer the configuration CSV and explain that mappings and connections must be set up separately. |

1. Start from a clean example. Use obvious fictional IDs and text, and replace live addresses with placeholders. Check each step's response, test result, and manual field, including destinations. Restrict sharing to the intended audience when using a link.
2. Verify what a recipient would receive before sending it. If you can't verify the example has no private data, share a static diagram or field list instead. Don't assume editing one field removes a previously stored response.
3. Don't click [Test Action](https://ottokit.com/docs/using-api-app-in-suretriggers/) against a paid endpoint just to create an example; OttoKit's generic API app can send an actual request. If somebody connects an authorized [TubeText Actor](https://apify.com/tubetext/youtube-transcript-fast) later, its Apify charges are separate from the workflow platform.

This checklist uses no real customer data, secrets, runnable Applet, or production configuration. No account was connected and no paid request was sent.
