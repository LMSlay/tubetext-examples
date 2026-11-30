# Choose a raw comments export or an audience report

A team tagging viewer questions needs the actual comments. A team deciding which themes to review may want the report first. Pick the output before setting the comment limit.

| Need | TubeText input | Check the result |
| --- | --- | --- |
| A sample of public comment text for your own tagging | `mode: "comments"` | Keep the source video and available counts. Do not infer full coverage. |
| Themes and sentiment for editorial triage | `mode: "analysis"` | Read the coverage note and inspect examples before reporting a theme. |
| The report and the rows it read | `mode: "analysis"`, `includeComments: true` | Keep those rows separate from the summary and moment rows. This is still analysis mode. |

The [input schema](https://apify.com/tubetext/youtube-tiktok-comments-api/input-schema) documents analysis as the default, with `includeComments` off. `maxComments` is a limit, not a promised count. The [Actor guide](https://apify.com/tubetext/youtube-tiktok-comments-api) describes TikTok's top-ranked sample and notes that replies are not sampled there. Neither a reply count nor a sentiment split is an export of the whole thread.

## Compare the billed work, not just the row count

At the [published Free-plan prices](https://apify.com/tubetext/youtube-tiktok-comments-api/pricing), 100 billed raw comments and one applicable start would cost **$0.08005** before credits. One billed analysis with up to 1,000 comments and one applicable start would cost **$0.30005** before credits in the base case. These examples are separate, not additive. The table also lists extra-comment events and a processing fee when AI runs but yields no usable result; don't assume that no report always means no charge.

For a one-video check, use a public source you are authorized to process. Note how the comments were selected, how many were read and whether replies were sampled. If the output is partial, label the finding as a sample rather than a conclusion about everyone who watched. These are illustrative list-rate scenarios; no live run or bill was checked.
