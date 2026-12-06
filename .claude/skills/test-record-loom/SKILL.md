---
name: test-record-loom
description: Test an implemented feature in a running app, record a video of the verified interaction, and upload it to Loom when requested. Use for feature walkthroughs, recorded QA, or Loom demos after coding; not for ordinary tests without a recording request.
---

# Test, record, and upload to Loom

Produce a real feature test, a watchable recording, and (when requested) a verified Loom link. Keep test evidence even if recording or upload fails.

## Establish the target

Infer the feature, repository, app URL, acceptance criteria, and intended audience from the current task and implementation. Read applicable project instructions and existing tests. Ask only for information that cannot be inferred and blocks useful work.

An explicit request to test, record, and upload authorizes those actions; do not ask for upload confirmation again. A request to record alone does not authorize upload. Creating this skill does not authorize a recording or upload now. Do not send the resulting link to other people or post it on a PR unless requested.

Use the user's established workspace and visibility. If no sharing preference exists, upload with the narrowest supported access and report it; do not silently make a client demo public. Ask if the destination is genuinely ambiguous.

## Connection requirements

Use Atlassian MCP v2 as the default Loom connection. An alternative upload connection can satisfy the same requirement; multiple connections are not required.

| Connection | Required? | Purpose | Endpoint |
| --- | --- | --- | --- |
| Loom via Atlassian MCP v2 | Yes | Authenticate to the linked Loom workspace, upload the recorded video, and obtain its share URL | https://mcp.atlassian.com/v2/mcp |
| Aside browser CLI | When available | Use the user’s existing browser session for app checks and the recorded walkthrough | `$ aside guide` |

## Tools and environment

- Find the project's existing test runner and recording tools. Prefer an existing setup over installing another browser stack.
- Check whether the user has Aside available before choosing a browser or opening a recording context. When available, read the `aside-browser` skill, run `aside guide`, and use Aside for app exploration, browser checks, the walkthrough, and Loom upload/playback pages. Reuse the user’s existing signed-in profile and app tab where possible. Honor explicit user browser choices and higher-priority runtime restrictions.
- Aside is optional: if it is absent or cannot perform the required operation, explain the limitation and use an allowed alternative. Do not require installation just to complete this workflow.
- Read [recording.md](references/recording.md) before selecting a recorder. Check actual recording/export support for the selected browser. A separate test runner may provide assertions, but do not move the walkthrough into a fresh browser context merely because it has a convenient recorder.
- Use a local or staging app with disposable test data where possible. Authenticate before recording. Keep tokens, storage state, and personal data outside both the skill folder and deliverable artifacts.

Default to a short silent screen recording. Add narration only when requested or established by the task, using an available TTS tool and narration grounded in observed behavior. Do not promise voice generation when no such tool is available.

## Test the feature

Use Aside when available and browser exploration is needed to understand the real flow and inspect UI/UX: discoverability, labels, loading/empty/error states, and visible feedback relevant to the feature. Record concrete usability issues separately from functional test failures. Existing automated tests can still use the project's test runner; Aside exploration does not replace assertions.

Write down a small set of observable acceptance criteria before running the flow: the main success outcome and relevant failure/validation or persistence behavior. Match coverage to the change; do not claim a broad regression pass from a happy-path clip.

Reuse suitable tests, or write a focused browser test with assertions on user-visible results. A click completing, HTTP 200, or attractive screenshot alone does not prove success. For saved state, verify it after reload or through an appropriate existing test. For validation, verify the rejected input and recovery to a valid result.

Capture expected and actual outcomes, commands, failures, and relevant console/network errors. Distinguish unrelated background noise from errors caused by the feature. Record the tested commit and whether the working tree contains uncommitted changes when available.

If a test fails, preserve its evidence. Fix within the authorized coding scope and rerun the affected checks, or report the failure. Never weaken assertions or mock the feature solely to obtain a passing demo. If mocks are necessary for the project, label their scope. A later successful run does not erase an intermittent failure.

## Record and inspect

Record the actual test interaction when the tool supports it. Otherwise perform a separate demonstration of the same verified behavior and label it as a demo, keeping the test results separately. Use an isolated output directory for each run to avoid confusing stale and current videos.

Frame the relevant app area, use readable text, and allow brief pauses at important results. Keep the clip approximately 30–120 seconds when the flow permits. Do not record credentials, terminals containing secrets, notifications, or unrelated customer data. Prefer capture of the app viewport to full-desktop capture.

Stop and finalize the recording, then verify that the file exists, has nonzero duration, and shows the feature. Inspect the beginning, key action, and final result using video playback or extracted frames. Frame inspection verifies only sampled moments; report that limitation if full playback is unavailable. Check audio as well when narration was requested.

Keep raw evidence. Trimming dead time or converting formats is fine; do not remove failures to represent a failing test as passing. Do not upload a failed acceptance run as a successful feature demo. Upload failure evidence only when requested or when the task explicitly calls for a bug reproduction.

## Upload and hand back

Follow [loom-upload.md](references/loom-upload.md) after local verification. If upload fails, preserve the local recording, report the exact blocker, and mark the Loom workflow incomplete; do not manufacture a Loom link or substitute another host without authorization.

Return a concise result containing:

- Loom link and access setting, or local video path and upload blocker.
- What passed, failed, or remained untested, including whether the clip is the test run or a separate demo.
- Paths to the test report and raw evidence when useful.

Save a brief report beside the video with the target URL/environment (without secret query parameters), tested revision/dirty state, acceptance checks and results, artifact paths, and upload status/video ID if created. Keep artifacts in the task's output location, not in this reusable skill. Stop only app processes and browser contexts created for this run; preserve the user's existing sessions.
