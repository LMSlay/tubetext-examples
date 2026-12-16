# Verify that a caption preset preserves unknown style fields

A preset can look right in the editor and still strip settings that a newer app needs. Before applying it to a batch, check what survives a save and reopen.

## Test one copy through each editing path

1. Keep the original project untouched. Make one copy for the UI if available, one for the CLI, and one for MCP. Use the same project version and preset in each path.
2. Include a track with a custom font, a short non-ASCII cue, and a style extension your current editor doesn't recognize. In a synthetic JSON fixture you might use a nested object containing zero, false, null and an ordered array. Keep actual extension keys at their original location in the project format.
3. Define the changes the preset is allowed to make before applying it. For example, if it only changes size from 42 to 48, the custom font, unknown fields, cue text and times, and unrelated tracks should stay the same. If the preset intentionally changes the font, write that into the expected differences instead.
4. Save, close and reopen the copy. Compare the saved style and cues to the original. Check nested values and their types, including the difference between a missing key and a null value. Compare parsed data for a semantic-preservation contract; require identical bytes for opaque data only when the format promises that.
5. If you can open the copy in a version that understands the extension, verify the feature there and compare the same rendered frames. A matching preview in an older version cannot tell you whether an unknown field survived.

Try applying the same preset twice. If the second pass introduces unrelated changes, or one path drops a key that another preserves, stop the batch and keep the original. Don't regenerate captions to repair a style-save problem.

## What this example verifies

A synthetic merge-and-reload check covered the intended size change, font, nested extensions, cue timing/text, unrelated audio, original preservation, repeat application, a deliberate dropped-field failure, and false/null handling. It did not exercise a real CLI, MCP server, editor, or renderer. [TandemCut issue #163](https://github.com/OnurrUgur/tandemcut/issues/163) is the reported behavior that prompted this checklist; the checklist is not a report that the issue was fixed.
