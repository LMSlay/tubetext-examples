# Check blank transcript segments before capping clip candidates

A clip planner can have a strict limit without letting empty transcript rows consume every candidate slot. Keep the input scan limit separate from the number of usable candidates you return.

[Spawn issue #2125](https://github.com/Spawn-Backrooms/spawn/issues/2125) reports a case where an initial run of blank segments hid later speech. Its [pinned legacy parser](https://github.com/Spawn-Backrooms/spawn/blob/db1fd398967e79faaf2071d54b480a6540b41ef3/services/clipper-modal/spawn_clipper/runner.py#L251-L277) sliced the raw input before checking text and intervals. A [separate normalizer](https://github.com/Spawn-Backrooms/spawn/blob/db1fd398967e79faaf2071d54b480a6540b41ef3/services/clipper-modal/spawn_clipper/transcript.py#L14-L48) uses an explicit oversized-input rejection. Check which contract your consumer uses.

1. Validate the transcript revision and time origin against the media. Keep a bounded input scan or reject oversized input explicitly.
2. Within the scanned rows, exclude blank text and invalid intervals before counting usable candidates. Check text as your destination will display it. Keep rejection and blank counts separate so an invalid timestamp is not reported as silence.
3. Order the validated rows using your documented rule, then apply the retained-candidate cap. Report the number of raw rows examined, valid rows found and candidates retained. If either limit excluded data, state which one and mark the output partial. A rejected input is not an empty success.
4. If nothing usable was found, report that fact within the examined range. Only a separate review of the relevant audio can confirm there was no speech.

For a fictional test, use 512 blank rows followed by a valid, timed phrase. A scan that covers all 513 rows should keep the phrase if the retained cap allows it. A scan that stops at 512 should return no candidates **and incomplete coverage**. Also test a dense transcript with more valid rows than you can retain; that should hit the output cap, not be misreported as an input scan failure. Keep transcript contents out of routine limit diagnostics.

These are review cases using synthetic rows, not a claim that a particular clipper or integration has been fixed.
