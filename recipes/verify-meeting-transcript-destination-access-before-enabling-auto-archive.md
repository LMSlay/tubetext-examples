# Verify meeting transcript destination access before enabling auto-archive

A successful upload tells you that a writer could put something somewhere. It does not tell you that the right people can read the intended object, or that others cannot. Test those separately before connecting a real meeting archive.

1. **Record the intended destination.** Identify the organization and the exact approved drive or bucket and folder/prefix. Check the effective owner and inherited access. Define who may write, who should read, and which representative audience must not have access. Use an approved test destination with fictional meeting text and non-sensitive names; do not grant access to anyone just to run the check.
2. **Identify the expected object.** In your test record, distinguish meeting identity, transcript revision, and artifact type. A corrected transcript is a new revision, not a retry. If the workflow includes recordings, test that setting separately. A transcript-only workflow should not archive a recording.
3. **Check receipt and access.** Match the resulting object and its contents to the intended test artifact, under the correct owner. Using already authorized test identities in that test environment, confirm the intended reader can open it and an approved representative of the excluded audience cannot. If you cannot run a permission check, record it as unverified rather than interpreting a hidden listing as proof.
4. **Check a simulated retry.** After an invented timeout, check whether the same meeting, artifact type and revision already landed before starting a new write. Verify the retry produces one intended result rather than overwriting a newer revision or leaving duplicate objects. Keep your local original according to the approved retention policy until the destination and recovery behavior are verified.

| Observation | Decision |
| --- | --- |
| Upload acknowledged, object not found or wrong | Do not count it as archived. |
| Object exists under a personal account or wrong destination | Do not enable automatic archiving. |
| Intended reader cannot open it, or excluded test reader can | Stop; route to the organization’s access owner. Do not widen access to get a pass. |
| Access check skipped or inconclusive | Record as unverified, not private. |
| Same revision creates two objects after retry | Review retry behavior before rollout. |
| Transcript-only run also saves a recording | Stop and verify what the export settings include. |

**Example:** Fictional meeting M-104 revision 1 produces an upload receipt, but the intended reader cannot open the archived item. Mark the test as not ready even if the uploader can read it. Run the approved checks again after the access owner resolves the discrepancy. If revision 2 already exists, a retry for revision 1 must not overwrite it.

[Yogurt issue #375](https://github.com/FrigadeHQ/yogurt/issues/375) describes an existing external archive workflow and a request for native organization-controlled storage. It does not confirm an implemented integration. [Cloud Storage’s uniform bucket-level access documentation](https://docs.cloud.google.com/storage/docs/uniform-bucket-level-access) explains one access model; it is not proof that a particular object or workspace is private. This checklist was checked with 12 synthetic decisions. No permissions were changed, no cloud upload was performed, and no actual meetings were used.
