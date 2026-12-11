# Validate Celigo transcript mapping without starting a paid run

A successful sample mapping does not establish that an asynchronous transcript job actually ran or delivered a subtitle. Run three separate checks: local mapping, readback of a known result, and, only when authorized, a controlled live test.

## 1. Test mapping with a hand-entered fixture

[Celigo's mock data documentation](https://docs.celigo.com/hc/en-us/articles/11900462442267-Provide-mock-data-for-testing-flows) supports entering sample output manually. Use fictional IDs and text in an appropriate mock record for your Celigo configuration. **Preview** for [HTTP source exports](https://docs.celigo.com/hc/en-us/articles/360044407971-Export-data-from-an-HTTP-source-application) calls the connected API, and **Populate with Live Data** retrieves an actual response. Do not use either on an Actor-start request just to obtain a sample.

Check that accepted text, optional subtitles, empty output and errors take distinct paths. Mark this test as mapping-only. [Celigo's async helper](https://docs.celigo.com/hc/en-us/articles/360004872932-Use-an-async-helper-for-asynchronous-APIs) is not supported on lookups, and Test mode does not execute async exports. A green mapping test cannot validate the live async sequence.

## 2. Read an existing run

Use the exact run ID associated with the job (not the last run of the same Actor). Check [the run record](https://docs.apify.com/api/v2/actor-run-get) and then [that run's dataset](https://docs.apify.com/api/v2/actor-run-dataset-items-get) once its status is `SUCCEEDED`. A missing ID or an incomplete run is not a reason to start a new paid job. Validate the expected input reference, usable text and requested file format. Use authorized credentials and read only the data needed for the test.

## 3. Keep full flow execution separate

To test the whole async handoff later, use an explicitly authorized test workflow and a known test destination, with a small public test input and limits appropriate for your account. Reconcile the run and artifact before retrying a missing response. Report whether you observed the start, final status, expected contents and destination confirmation separately.

| Fictional case | Expected check |
|---|---|
| Hand-entered transcript maps correctly | Mapping passed, live delivery unverified |
| Preview or live population targets Actor start | Stop: would call the real endpoint |
| Test mode skips async export | Not a live async test |
| Lookup configured with async helper | Not supported |
| No exact run ID | Reconcile, don't query the latest run |
| Run is still executing | Wait |
| Run failed even though some rows exist | Report the failure |
| Expected run succeeded, requested SRT is empty | Subtitle not delivered |
| Exact successful run, expected usable artifact | Readback passed; verify destination separately |

The table was checked with fictional state transitions. No Celigo account, production job, or paid Actor was used.
