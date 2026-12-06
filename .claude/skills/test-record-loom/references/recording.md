# Recording a feature test

## Choose the browser and capture method

Check whether Aside is available before starting a recording browser. When the user has Aside, use its existing signed-in session for the walkthrough, subject to explicit browser choices and runtime restrictions. Read the `aside-browser` skill and run `aside guide`; inspect current documentation for recording/export support rather than assuming it exists.

Keep browser control and video capture separate when necessary: if Aside cannot export video directly, use an available, permitted tab/window capture tool to record the same Aside interaction. Confirm capture support before promising a recording. Do not open a fresh Playwright context solely to get video, export cookies to it, or ask the user to sign in there before checking the existing Aside session. Ask for sign-in only if the selected session actually needs it.

If Aside is absent or the required capture is unsupported, explain the specific limitation and use an allowed alternative with suitable authentication. If no permitted capture method is available, preserve test evidence and report the recording blocker.

The Playwright paths below apply to existing automated test evidence or an allowed alternative recording setup; they do not select the walkthrough browser. Use them only when the runtime permits Playwright.

## Existing Playwright Test projects

Use the project's installed version, fixtures, authentication setup, and test command. A temporary config can extend the existing config with recording enabled; do not overwrite shared configuration or add permanent dependencies just for a one-off video.

Relevant stable configuration:

```ts
use: {
  viewport: { width: 1280, height: 720 },
  video: { mode: 'on', size: { width: 1280, height: 720 } },
  trace: 'retain-on-failure',
}
```

Merge these options into existing `use` settings rather than replacing authentication/baseURL settings. Check per-project overrides too. `retain-on-failure` video mode deletes successful recordings, and `on-first-retry` does not record an ordinary pass: neither is suitable for the final successful clip.

Run only the selected feature tests with an isolated output directory. Preserve the process exit status even if output is piped to a log. Keep retries visible in the report. Inspect the installed runner's CLI help before adding flags, and select one browser/project for a concise demo unless broader coverage is requested.

Use assertions such as `expect(locator).toBeVisible()`, `toHaveText()`, or `toHaveURL()` tied to the actual acceptance criteria. Use roles/labels or the project's test IDs. Wait on observable state; fixed delays are for readability only, not synchronization.

## Library-based recorder

When there is no suitable test runner, an agent can write a task-local Playwright script using the installed library. The recording lifecycle is:

```js
const context = await browser.newContext({
  viewport: { width: 1280, height: 720 },
  recordVideo: { dir: outputDirectory, size: { width: 1280, height: 720 } },
  // Add pre-existing test authentication here, without exposing it in artifacts.
});
const page = await context.newPage();
const video = page.video();
try {
  // Perform the actual feature interaction and assert its outcomes.
  // Persist pass/fail results; propagate any failure to the process exit code.
} finally {
  await context.close(); // Required to finalize video, including on failure.
}
const videoPath = await video.path();
```

This is a lifecycle illustration, not a runnable feature test. Implement the real assertions and failure reporting for the task. If the interaction throws, use an outer catch/finally to report the saved video and close the browser before exiting nonzero. Each page has a separate recording; popups may need separate artifacts. Never assume `page.video()` covers another tab. Authentication should occur before the recorded context, using test storage state where supported.

## Format and inspection

Playwright usually produces WebM. Keep it as raw evidence and convert to MP4 if required by the upload route. With FFmpeg installed:

```sh
ffmpeg -n -i "$raw_video" -map 0:v:0 -map '0:a?' \
  -c:v libx264 -pix_fmt yuv420p -c:a aac \
  -movflags +faststart "$output_mp4"
ffprobe -v error -show_entries format=duration,size \
  -show_entries stream=codec_name,width,height -of json "$output_mp4"
```

Set the variables to actual task-local file paths and quote them. `-n` prevents overwriting a previous artifact. Do not speed up the evidence by default. No audio stream means the result is silent; Playwright screen video is not microphone narration.

Inspect frames around the beginning, key outcome, and end with the environment's image viewer if video playback is unavailable. Extract a frame with `ffmpeg -n -ss "$seconds" -i "$output_mp4" -frames:v 1 "$frame_png"`. Frame inspection does not establish that all intervening frames are safe or correct; use clean test data and review playback when available.

Sources checked 2026-11-24:
- https://playwright.dev/docs/videos
- https://playwright.dev/docs/api/class-video

Read current documentation for version-specific annotation or recording APIs rather than assuming newly documented options exist in the project's installed version.
