# Verify transcription cancellation before retrying

A cancel button can dismiss the screen before processing stops. Check the exact attempt's output and billing before starting another one.

[BopCut issue #1647](https://github.com/bohanyt/bopcut/issues/1647) describes a browser path whose [worker awaits inference before discarding a canceled result](https://github.com/bohanyt/bopcut/blob/bf9a357ee259c7d43084b2a826eae93f9ab3a81c/apps/web/src/services/transcription/worker.ts#L119-L174). A [separate Get Things Done fix](https://github.com/geovanneb/get-things-done/pull/539) binds a dismissal to its original request so it does not affect a newer attempt. These cases illustrate different problems; neither establishes what another service billed.

1. **Identify the attempt.** Record the original request or run ID and media revision. If another window shows a newer attempt, do not apply an old cancel action to it.
2. **Separate the states.** “Dismissed,” “stop requested,” “worker stopped” and “provider run ended” are different observations. For example, [Apify's Abort API](https://docs.apify.com/api/v2/actor-run-abort-post) supports a graceful path; verify the exact run's terminal state rather than assuming a request ended it. If status is unavailable, leave it unknown.
3. **Check outputs and charges independently.** The run may have finished just before cancellation. Inspect available artifacts against the intended media, then check recorded billable events for that attempt. Terminal status, a missing receipt or a partial file alone does not establish a zero charge.
4. **Retry only what is needed.** Preserve approved files. If the original output is usable, review it instead of buying another run. For an authorized retry, use only the missing work when the tool supports that scope, keeping the source and new attempt distinct.

For example, if fictional run A says “aborting” and run B just appeared elsewhere, check A rather than canceling B. If A already produced a complete transcript, inspect it before starting a new job. Keep private media and credentials out of troubleshooting notes.

This checklist uses fictional run IDs and does not establish a refund, provider stop guarantee or tested integration.
