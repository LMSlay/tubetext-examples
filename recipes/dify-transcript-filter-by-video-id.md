# Filter Dify transcript retrieval by the intended video ID

If two episodes discuss the same topic, a relevant passage can still come from the wrong video. When a user has selected a video, keep that selection separate from the words they ask about.

1. Keep the source video ID and URL with each transcript document when indexing material you have permission to process. If a document merges multiple videos, split it by source before relying on document-level filters. Treat an absent source ID as unknown.
2. If the ID is already known, pass it as a separate workflow input and set a manual equality condition on the source-ID metadata in the Knowledge Retrieval node. [Dify's retrieval documentation](https://github.com/langgenius/dify-docs/blob/main/en/cloud/use-dify/knowledge/integrate-knowledge-within-application.mdx#metadata-filtering) distinguishes manual filters from automatically selected filters. If your workflow selects multiple knowledge bases, check they share the field. Don't expect an ID written only in the prose question to enforce this constraint.
3. Before generating an answer, verify the returned document actually matches the selected ID. If no matching passage is available, report it. Don't silently fall back to another video. Cite the matched video and its own timestamps only after this check.

**Synthetic test:** Video A says a sale ends Friday and Video B says it ends Sunday. Both mention the same campaign. With Video A explicitly selected, a correct retrieval returns evidence from Video A or no eligible passage; Sunday from B is a failed source-boundary test, even if the wording is otherwise relevant.

[TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast) documents source and timed text for supported public videos. Preserve their association when importing. This is a static check for an existing workflow, not a Dify run, a deployed default, or permission to index private material. TubeText Labs maintains the Actor.
