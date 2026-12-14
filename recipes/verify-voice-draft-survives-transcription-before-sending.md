# Verify a voice draft survives transcription before sending

Stopping a recording, getting readable text, and sending a message are separate steps. A failed or surprisingly short transcript should not silently replace typed text or trigger a send.

1. **Check which draft and recording are paired.** Note the draft version and the intended recipient or conversation. Keep typed text intact until the combined draft is reviewed. If the app supports local recovery and the user has allowed it, keep the minimum recoverable audio for a short, defined period with a clear delete control. Do not store, upload, or share a recording merely to implement this check.
2. **Review the transcription result in context.** An empty result after audible speech is unresolved. A single word can be correct for a brief dictation; it is suspicious when a speaker recalls several minutes of substantive material. Duration or character count alone is not a verdict. Compare an authorized sample to the draft, leave uncertain text unresolved, and never substitute a partial typed message without the sender's approval.
3. **Require a separate send decision.** Present the exact intended draft and destination before sending, or direct the user to the application's existing review control. A successful transcription is not send acceptance. If delivery status is unclear, check the conversation or receipt before trying again. Keep the recovery draft until the confirmed send or a user decision to discard it, subject to the agreed expiry.
4. **Recover only what's missing.** If there was no send and the original audio was retained with permission, reuse it for the missing section. If audio recovery was disabled or the file no longer exists, say so, preserve the remaining typed text, and ask the sender to re-dictate only the missing portion if possible.

| Observation | Decision |
| --- | --- |
| Empty result despite expected speech | Hold the draft; do not send the typed portion by default |
| One word matches a deliberately short recording | Let the user review the complete draft |
| Send requested but receipt is missing | Verify disposition before retrying |
| Confirmed sent copy differs from intended draft | Preserve what was sent and review any correction separately |
| Audio was not retained with permission | Do not claim it can be recovered |

[OpenBot issue #31410](https://github.com/nightly-labs/openbot/issues/31410) describes a reporter's long-dictation loss and partial message. The [tagged voice store](https://github.com/nightly-labs/openbot/blob/v0.89.0/src/renderer/src/features/conversation/stores/voice-store.ts#L388-L518) rejects an empty transcription on the shown path; this report does not prove that empty results are sent. These checks are workflow QA, not a reproduction or an app guarantee.
