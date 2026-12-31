# Trackers

Part of [CLAUDE.md](./CLAUDE.md), which says when to read it.

## Retry and Screenshot Execution

`ProfileScreenshotExecutor` has three layers:

- **`takeScreenshot`** (package-private) — the entry point called by `ScreenshotOrchestrator`. Starts a `TrackerRun` (which sets the
  per-tracker logging context) and delegates to the retry loop.
- **`takeScreenshotWithAttempts`** (private) — the retry loop. Calls `screenshotTracker` up to `numberOfScreenshotAttempts` times
  and returns success only when every `TrackerStep` has been recorded.
- **`screenshotTracker`** (private) — a single attempt. Resolves the handler via `TrackerHandlerFactory`, delegates to
  `screenshotProfile`, and contains the full per-exception catch chain with tailored log messages. Caught failures fall through
  to a fresh retry; uncaught throws propagate out.

`TrackerRun` holds a tracker's progress across its attempts: `trackerRun.step(TrackerStep, action)` starts the step in the logging context, runs it,
and reports it to the `ExecutionListener` the first time it succeeds, and it reports saved screenshots. Pass the `TrackerRun` rather than the
tracker name, listener and completed steps separately.

A failure screenshot is always taken when an attempt fails, in `ScreenshotDirectories.errors()` (created with the output directory by
`ScreenshotDirectories.createAll()`). Screenshots are named after the tracker (and redaction type), so an existing screenshot from the same date is
always overwritten.

The configuration cannot change during an execution (settings are locked), so code reads each value when it needs it and never re-reads it to pick
up a change mid-execution.

## Tracker Handler Pattern

All tracker implementations live in `handler/` and extend `AbstractTrackerHandler`. The base class implements the full screenshot workflow as a
template method; subclasses override selectors and optional hooks.

Handlers are discovered at startup via reflection: `TrackerHandlerFactory` scans the `net.zodac.tracker.handler` package for classes annotated with
`@TrackerHandler`, then instantiates them on demand by name match.

To add a new tracker:

1. Determine whether the tracker needs **any** method overrides:
    - **No overrides needed** (pure platform default) → add a `@TrackerHandler(name = "...", url = "...")` annotation directly to
      the base handler class (`Unit3dHandler`, `GazelleHandler`, etc.) in alphabetical order. **Do not create a new class.**
    - **At least one override needed** → create a new class in `handler/` extending the appropriate base class, annotate it with
      `@TrackerHandler`, and override only the methods that differ.
2. Annotate with `@TrackerHandler(name = "...", type = TrackerType.HEADLESS, url = "https://...")` (omit `type` for HEADLESS)
3. Override the required selectors — at minimum: `usernameFieldSelector()`, `passwordFieldSelector()`,
   `logoutButtonSelector()`, `profileLinkSelector()`
4. Opt into redaction by **implementing the relevant `Redaction` sub-interfaces** from `net.zodac.tracker.handler.redaction`
   (`RedactsEmail`, `RedactsIpAddress`, `RedactsTorrentPasskey`, `RedactsIrcPasskey`, `RedactsSensitiveInformation`)
   — each declares one selector method (e.g. `emailElements()`). Also implement structural interfaces as needed
   (`HasFixedHeader`, `HasFixedSidebar`, `HasDismissibleElement`, etc.), and any manual-interaction hooks
   (`preLoginClickAction()`, `postLoginClickAction()`).
5. Add the tracker's credentials to `./trackers_example.csv` and details to `README.md`

Use `XpathBuilder` (with `HtmlElement` constants and `XpathAttributePredicate`) to construct selectors rather than raw XPath strings.

Overrides of `TrackerTimings` methods (e.g. `pageTransitionsDuration()`, `pageLoadDuration()`) must be placed at the **bottom** of the
implementation class, after all other `@Override` methods and private helpers.

## Tracker Types

Two types control how the browser is created and whether user interaction is needed:

- **`HEADLESS`** — Runs Chrome without a UI. Default for most trackers.
- **`MANUAL`** — Runs Chrome with a UI; pauses execution via `awaitUserInput(selector, instruction)` for captcha or 2FA entry, which highlights
  the element and is answered by the user in the web UI, using the browser shown there (it logs the instruction, so the handler needs no log message
  of its own).
    - Override `preLoginClickAction()` or `postLoginClickAction()` in the handler.

Trackers of both types run together, up to `NUMBER_OF_PARALLEL_THREADS` at once, in the order of `TrackerRetriever.schedule`: by the
`EXECUTION_ORDER` option (`framework.ExecutionOrder`: alphabetical, the default, or headless or manual trackers first), then by name. The Main tab
lists waiting trackers in this order (`RunStatus.executionOrder` sorts the enabled trackers before the first execution). The type is only shown as a
tag (a "Manual input" badge) in the web UI, never as a separate group. `DriverPool` keeps idle browsers of each type, but never more than
`NUMBER_OF_PARALLEL_THREADS` open in total: a tracker reuses an idle browser of its type, otherwise one is started (closing an idle browser of
another type first if the pool is full), so no tracker waits for a browser.

## Cloudflare Verification

A handler whose login page has a Cloudflare verification check (a full-page challenge, or a Turnstile widget in the login form) implements
`HasCloudflareCheck`. The check is passed automatically by `CloudflareSolver` (`net.zodac.tracker.framework.cloudflare`) in both headless and UI
browsers, so a Cloudflare check alone is **not** a reason to make a tracker `MANUAL`.

`CloudflareSolver` does not implement the technique itself: it delegates to the [zendriver](https://github.com/cdpdriver/zendriver) Python library,
so changes to Cloudflare are handled by updating zendriver (`python/requirements.txt`, bumped by the monthly update), not by changing
this code. For each check it runs `python/cloudflare_check.py` (in the virtual environment `/app/python/venv`, built by the `python_builder` stage
of `docker/Dockerfile`) with the browser's DevTools address (`goog:chromeOptions.debuggerAddress`) and the tab's target ID (the window handle).
The script attaches zendriver to the existing browser, detects the challenge (`cf_is_interactive_challenge_present`), passes it (`verify_cf`), and
detaches **without** closing the browser (zendriver's own `stop()` and its exit hook send `Browser.close`, so the script unregisters the hook and
only closes its connections). It prints one JSON line (`NOT_PRESENT`, `PASSED`, `FAILED` or `ERROR`), and its stderr is logged at `DEBUG` in the
tracker's logging context. The script is a child process of the JVM, so `DriverPool.terminateAll()` kills it when an execution is cancelled.

The challenge must never be inspected with JavaScript executed in the page (`driver.executeScript`, or `findElement` on the challenge elements)
— Cloudflare detects this and fails the check. Headless browsers also need the `HeadlessChrome` marker removed from the user agent (done in
`JavaWebDriverFactory`), otherwise the check always fails. Stricter websites also reject the click unless the `cdc_` variables that
`chromedriver` injects into every page are removed. This is done by the `perl` step in `docker/Dockerfile`, which blanks that code in the
`chromedriver` binary (and fails the build if it cannot find it). Public Cloudflare demo pages pass without it, so always verify changes against
real tracker login pages.

`python/` is linted with ruff (`code-quality-config/python/ruff.toml`), by the `python` step of `lint_and_tests.sh` and the `lint` job of
`publish.yml`, which must pass before the Docker image is published. The root filesystem of the container is read-only, so the image precompiles
the bytecode and sets `PYTHONDONTWRITEBYTECODE=1`.

If the check cannot be passed automatically, a headless tracker throws `CloudflareVerificationException` (the attempt fails and may be retried),
while a UI browser falls back to asking the user (in the web UI, where the browser is shown), highlighting `cloudflareSelector()`.

## Counting Tracker Handlers

Run `grep -R --include='*.java' '^@TrackerHandler(' . | cut -d '"' -f2 | sort -u | wc -l`
