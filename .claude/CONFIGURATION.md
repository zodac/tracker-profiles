# Configuration and logging

Part of [CLAUDE.md](./CLAUDE.md), which says when to read it.

## Configuration

All runtime configuration is loaded from environment variables in `ApplicationConfiguration`. `Configuration.init()` is called once at startup by
`ApplicationLauncher`; all subsequent callers use `Configuration.get()`. Any invalid value throws `IllegalArgumentException` at startup.

**No class may cache the configuration in a static field** (e.g. `private static final ApplicationConfiguration CONFIG = Configuration.get()`,
or a constant derived from it). The web UI calls `Configuration.reload(...)` before each execution, so a cached value would be stale. For handler
classes it is also a startup failure: `TrackerHandlerFactory` loads every handler class via reflection before `Configuration.init()` has been called,
so the static field would throw `IllegalStateException`. Call `Configuration.get()` inline at the point of use instead:

```java
// Correct — inline call inside the method body
@Override
protected By usernameFieldSelector() {
    if (Configuration.get().enableTranslationToEnglish()) {
        ...
    }
    return super.usernameFieldSelector();
}

// Wrong — static field triggers Configuration.get() at class-load time
private static final ApplicationConfiguration CONFIG = Configuration.get();
```

Every env var is defined once in the `ConfigurationOption` enum (web UI `Group`, label, default value, `OptionType`, allowed values,
description, and `Scope`: `STARTUP` (environment only) or `EXECUTION` (read when an execution starts)). This
drives both loading and the web UI. Values are resolved as: override (saved in the web
UI) → environment variable → `ConfigurationOption.defaultValue()`, via the private `Source` record in `ApplicationConfiguration`.

New env vars must be:

1. Added to `ConfigurationOption`, among the constants of its group, in the order shown on the Settings tab (most commonly changed first). Use
   `Group.RUN` for options likely to be changed for an execution, otherwise `Group.SYSTEM`. Use `Scope.STARTUP` if the value is only read at
   startup (a web UI change would have no effect), or is a deployment concern (such as a path that must be a mounted volume, as the screenshot
   folder), otherwise `Scope.EXECUTION`.
   An `OptionType.INTEGER` option is declared with its `Range.of(min, max)`, which validates it (`parseInteger`) and limits the web UI
   input (it is not added to the description, which is kept short, as the input shows the valid values); a `SELECT`/`MULTI_SELECT` option is validated
   against its allowed values (`parseAllowedValue`). A secret value must be marked in `ConfigurationOption.sensitive()`, and masked in
   `ApplicationConfiguration.printableValue()`
2. Added as a record component (alphabetical order among components); `print()` and `toString()` list every component automatically
3. Loaded in the `load()` constructor call with the `Source` parser for its type (`source.bool(...)`, `integer(...)`, `select(...)`,
   `multiSelect(...)`, or `get(...)` for a string), or a private static `getXxx(source)` method for anything else
4. Documented in the README `### Configuration Options` section, in the `Run Options` table for `Group.RUN`, otherwise the `Startup-Only Options`
   table (adding a table for any other editable option), in the `environment` of `docs/docker-compose.example.yml` (and the local,
   git-ignored `docker-compose.yml` if it exists), and in the README performance analysis block, in alphabetical order (except the run options
   in the `Run Options` table and the compose files, which are in the order of the Settings tab)

## Redaction

Redaction is opt-in per category, via sub-interfaces of `Redaction` in `net.zodac.tracker.handler.redaction`:

| Interface                     | Selector method (override)        | Category               |
|-------------------------------|-----------------------------------|------------------------|
| `RedactsEmail`                | `emailElements()`                 | Email addresses        |
| `RedactsIpAddress`            | `ipAddressElements()`             | IP addresses           |
| `RedactsTorrentPasskey`       | `torrentPasskeyElements()`        | Torrent passkey/RSS    |
| `RedactsIrcPasskey`           | `ircPasskeyElements()`            | IRC passkey            |
| `RedactsSensitiveInformation` | `sensitiveElements()` (Map)       | Anything else          |

A handler implements only the interfaces it needs (e.g. `implements Unit3dHandler, RedactsEmail, RedactsIpAddress`). Each interface
provides a default `redactXxxElements(driver, redactor)` method that consumes the handler's selectors and dispatches to the
`Redactor` — no logic in the handler beyond returning the selectors.

If `RedactionType` is not `NONE`, `AbstractTrackerHandler.redactElements()` delegates to `RedactionRegistry.redactAll(...)`
(`net.zodac.tracker.framework.redaction.RedactionRegistry`), which iterates every registered `Redaction` interface and invokes
the matching default method on the handler. The `RedactionType` selects the visual treatment — `BOX` overlay or Gaussian `BLUR`
(`NONE` skips the redaction phase). Redaction runs after profile page load and before the screenshot.

To add a new redaction category: create a new interface in `handler/redaction/` extending `Redaction`, then add a single
`RedactionEntry` to `RedactionRegistry.ENTRIES`. No changes required in `AbstractTrackerHandler`.

## Logging

### Log Levels

Log4j2 is used throughout. Apply levels as follows:

- **`ERROR`** — any error that ends execution entirely
- **`WARN`** — unexpected error that allows the next tracker to proceed
- **`INFO`** — user-facing status updates on overall execution progress
- **`DEBUG`** — detail on each discrete step (clicking buttons, filling fields, navigating pages)
- **`TRACE`** — fine-grained detail on waits, timeouts, and low-level state changes

### Exclusions

`logging.properties` is used to suppress irrelevant Selenium log entries.

### Progress

Progress is reported to the web UI through `ExecutionListener` (implemented by `RunManager`): `executionStarted`, `trackerStarted`,
`trackerStepCompleted` (once per `TrackerStep`, the first time it succeeds, even across retries) and `trackerCompleted`.

`TrackerLogContext` sets the Log4j `ThreadContext` of a tracker's thread: its name (key `tracker`, which the console pattern prints as a prefix), the
attempt, the `TrackerStep` in progress, and an optional section of the step (the redaction type while taking screenshots). `ProfileScreenshotExecutor`
calls `TrackerLogContext.startStep(...)` as each step begins; messages logged before the first step are part of `OPEN_TRACKER`. The web UI uses
these to filter and group the logs, so log messages must not:

- include the tracker name
- start with indentation, `-`, `>>>` or other list markers (the UI groups messages instead)
- only announce the step that is starting (such as "Opening tracker"), since the UI already shows it
- be blank lines used as separators

Never write directly to `System.out` or `System.err`; use the logger.
