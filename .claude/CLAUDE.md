# CLAUDE.md

@../ai-sandbox/rules/CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build, Test, and Lint Commands

Maven profiles are activated by passing a property flag, not `-P`:

```bash
# Build JAR only (no tests, no lints)
mvn clean install

# Run everything (tests + lints)
mvn clean install -Dall
```

To run a single test class:

```bash
mvn test -Dtests -pl tracker-profiles-screenshots -Dtest=TextSearcherTest
```

## Running the Application

The application is run with Docker Compose. `docs/docker-compose.example.yml` is the only run example referenced by the README (do not add
`docker run` or `docker build` commands to the documentation). Its image is pinned to the latest release, rewritten by `publish.yml` on each
release, and its environment variables are grouped as on the web UI (run options, output, system and container). For local
testing, `docker-compose.yml` in the repository root (git-ignored) builds `docker/Dockerfile` with the same hardening: `docker compose up --build`
(requires `TRACKER_PROFILES_SECRET_KEY`).

The compose files harden the container (follow the same standard in any new compose file): UID `1000`, `cap_drop: ALL`,
`no-new-privileges`, `read_only: true`, `/tmp` as a `noexec` tmpfs, `init: true`, memory and pids limits, log rotation, and the port bound to
`127.0.0.1`. The image declares the volumes `/app/data` (the database) and `/app/screenshots` (the screenshot folder, so a compose file need not
mount it), and the paths of both are `Scope.STARTUP` options, since they must match a volume. So the application must never write outside `/tmp`
and the volumes, nor load native code from `/tmp`: the SQLite native library is
extracted to `/app/native` when the image is built and loaded from there by `start.sh` (`org.sqlite.lib.path`). Chrome runs with `--no-sandbox`
and `--disable-dev-shm-usage`, so it needs no capabilities, and keeps its shared memory in `/tmp`.

Browsers with a UI (manual trackers) run on a virtual X11 display (Xvfb on `:99`) started by `start.sh`,
which sets `DISPLAY` itself (replacing any value set for the container), and are shown to the user in the web UI (see
[Live Browser View](./WEB_UI.md#live-browser-view)). The host never needs a display, so no compose file or document may ask for `DISPLAY` or a
`/tmp/.X11-unix` volume. Xvfb runs as UID `1000`, so it cannot create `/tmp/.X11-unix` and uses its abstract socket instead. There is no window
manager on the virtual display.

Manual trackers run in parallel with each other and with headless trackers, so their browsers share the virtual display. Selenium
commands and the user's input (DevTools `Input.*`) reach a tab whichever window has the focus, and every browser with a UI has focus emulation
enabled (`Emulation.setFocusEmulationEnabled`, in `JavaWebDriverFactory`), so each page behaves as if focused. Anything sent to the display
itself (`java.awt.Robot`, as in `BrowserInteractionHelper.translatePage`) must hold `DisplayFocus.lock()` and call `DisplayFocus.bringToFront`
first; creating a browser with a UI holds the same lock, as a new window takes the focus.

There is no resolution option (`BrowserResolution`): a headless browser is always 1920x1080, and a browser with a UI uses the screen resolution of
the web UI that started the execution (sent in the body of `POST /api/run` and `/api/run/failed`, set by `RunManager` with
`BrowserResolution.useForUiBrowsers`), clamped to 800x600–7680x4320, or 1920x1080 if not sent.

### Reviewing Web UI Changes

After any change to the web UI (anything in `src/main/resources/web/`, or a change to an API response it renders), run the `run-app` skill
before committing: it builds and starts the application and screenshots the affected tabs. Look at the screenshots, and send them to the user
with `SendUserFile` for review, with any option set to a non-default value through environment variables if the change depends on it.

### README Screenshots

The screenshots of the web UI in the README are WebP files attached to each GitHub release, never committed: the README links to
`https://github.com/zodac/tracker-profiles/releases/latest/download/web-ui-<tab>-<theme>.webp` (`#gh-light-mode-only`/`#gh-dark-mode-only`, as
markdownlint does not allow `<picture>`). `.github/scripts/generate_readme_screenshots.sh <image> <directory>` starts the released image, restores
the demo data of `python/readme_demo_backup.py` (made-up credentials, results and durations) with `POST /api/backup`, and screenshots the `main`,
`trackers` and `settings` tabs (by URL hash) in the light and dark themes with headless Chrome, converted with `cwebp`. `publish.yml` runs it after
pushing the image and attaches the files to the release. A failure never stops the release (`continue-on-error`), but fails the job once the
release is published, as the README images are then missing until the `README Screenshots` workflow (`readme_screenshots.yml`, run manually)
generates them again for that release. `python/readme_demo_backup.py` is not part of the Docker
image. Keep the file names (linked from the README), the tab hashes and the demo backup (a `BackupManifest`) in step with the web UI.

## Architecture Overview

### Execution Flow

The application is used only through its web UI (there is no CLI mode). Each execution is started from the browser, and for each enabled tracker:
opens a browser, logs in, navigates to the user profile page, redacts sensitive information, takes a full-page screenshot, and logs out.

Entry point: `ApplicationLauncher` (starts the web UI, see [Web UI](./WEB_UI.md#web-ui)) → `RunManager.start(BrowserResolution)` (loads the enabled
trackers from the database) → `TrackerRetriever.schedule` → `DisplayValidator` (AWT/display check) → `ScreenshotOrchestrator` →
`ProfileScreenshotExecutor` (per tracker) → `AbstractTrackerHandler` subclass.

With the system property `tracker-profiles.appcds-training=true`, `ApplicationLauncher` starts and immediately stops the web UI; this is only used by
`docker/Dockerfile` to generate the AppCDS archive.

### Read before you change it

These are parts of this document, kept apart so that not every session loads them. **Read the matching one before that kind of work**: each has rules
that the code alone doesn't show.

| Document                                 | Read it before you change                                                                             |
|------------------------------------------|-------------------------------------------------------------------------------------------------------|
| [`WEB_UI.md`](./WEB_UI.md)               | The web UI and its API, backups, screenshots, estimated durations, the live view, or cancelling a run |
| [`TRACKERS.md`](./TRACKERS.md)           | A tracker handler, how a tracker is retried or its type, or the Cloudflare verification               |
| [`CONFIGURATION.md`](./CONFIGURATION.md) | A configuration option, the redaction of screenshots, or anything that logs                           |

## Coding Standards

### String Formatting

Always use `"".formatted()` — never `String.format()`:

```java
// Correct
"Hello, %s!".formatted(name)

// Wrong
String.format("Hello, %s!", name)
```

For multi-line strings, use a text block with `.formatted()`. Do **not** use a text block for a single-line string —
SpotBugs flags the trailing `\n` as `VA_FORMAT_STRING_USES_NEWLINE` when `.formatted()` is used:

```java
// Multi-line — text block is correct
"""
<div class="%s">
  <span>%s</span>
</div>
""".formatted(cssClass, content)

// Single-line — plain string, not a text block
"<div class=\"%s\">%s</div>".formatted(cssClass, content)
```

### Instantiation: Private Constructor + Static Factory

Classes that are explicitly instantiated must use a **private constructor** and a **`static` factory method** instead of a public constructor. This
applies to all non-abstract, non-utility classes, unless a private constructor is impossible (e.g., the canonical constructor of a public `record`
cannot be private).

The private constructor must only assign fields — no validation, no logic. All input validation and exceptions belong in the static factory method.
Other static factories (e.g. `ofDefault()`) must call the validating factory, not the private constructor directly.

```java
// Correct
public final class TrackerCredential {

    private final String username;
    private final String password;

    private TrackerCredential(final String username, final String password) {
        this.username = username;  // assignments only
        this.password = password;
    }

    public static TrackerCredential of(final String username, final String password) {
        if (username.isBlank()) {
            throw new IllegalArgumentException("username must not be blank");
        }
        return new TrackerCredential(username, password);  // new only called here
    }

    public static TrackerCredential ofDefault() {
        return of("default", "");  // delegates to of(), not new TrackerCredential()
    }
}

// Wrong — public constructor, and validation in constructor
public final class TrackerCredential {
    public TrackerCredential(final String username, final String password) {
        if (username.isBlank()) { throw new IllegalArgumentException(...); }
        ...
    }
}
```

Name the factory method `of(...)` for value-type objects. Use a more descriptive verb (`create`, `from`, `forTracker`, etc.) when the method does
non-trivial work beyond field assignment.

### Linting

Shared linter configs come from the `code-quality-config` git submodule (run `git submodule update --init` after cloning), and are
wired into Maven by the `net.zodac:parent-pom` parent:

- `code-quality-config/java/` — Checkstyle, PMD, SpotBugs include/exclude filters, license header definition
- `code-quality-config/docker/.hadolint.yaml`
- `code-quality-config/javascript/eslint.config.cjs`
- `code-quality-config/markdown/.markdownlint.json`

Do not edit files inside the submodule. Project-specific overrides live in `code-quality-config-overrides/` (currently only
`checkstyle-suppression.xml`, layered on top of the shared suppressions).

Suppress only when genuinely necessary. The codebase has very few suppressions — keep it that way.

Markdown files follow `code-quality-config/markdown/.markdownlint.json`: body lines max 150 characters, heading lines max 120 characters, code
block lines max 200 characters (tables are exempt). Always run the IDE formatter (Ctrl+Shift+F) on any `.md` file after editing.

### Concurrency

Use `ReentrantLock` over `synchronized` blocks (PMD `AvoidSynchronizedStatement`):

```java
// Correct
private final Lock lock = new ReentrantLock();

lock.lock();
try {
    // critical section
} finally {
    lock.unlock();
}

// Wrong
synchronized (this) {
    // critical section
}
```
