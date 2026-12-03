# A transcript can be indexed in Dify and still miss your question

An indexed file tells you that Dify processed the document. It does not tell you whether a natural-language question will retrieve the right passage. Test retrieval before treating a weak answer as a transcription failure.

## Three quick checks with fictional text

Suppose an authorized podcast transcript includes “Reject repeat webhook deliveries” at 08:20, and another episode discusses a different kind of retry.

1. **Check the indexed text.** Find the passage and its episode ID and time offset. If the words or time are missing before retrieval, fix the source export or its mapping first.
2. **Test the exact phrase and a paraphrase.** In Dify's Classic Knowledge Base, run a retrieval test for the exact phrase, then for “How do I avoid acting twice on the same webhook?” Inspect which passages come back. If only the exact phrase reaches the right passage, the issue may be retrieval rather than missing speech.
3. **Check the app separately.** If the right passage is retrieved in testing but the app cites the wrong episode, compare the app's knowledge selection, query and citation handling. Include a negative control: ask about something absent and check that the app doesn't use a loosely related passage as proof.

[Dify's documentation](https://docs.dify.ai/en/cloud/use-dify/knowledge/test-retrieval) says settings changed on the Retrieval Testing page are temporary and that Records can include both test and app requests. Don't treat a passing temporary setting as a deployed fix, or a test query as production adoption.

For authorized audio, [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) can supply source text. Keep timing information attached when preparing chunks; see [the Dify timestamp citation example](dify-open-cited-youtube-timestamp.md). This is a synthetic troubleshooting guide, not an installed Dify workflow, retrieval test, or Actor run.
