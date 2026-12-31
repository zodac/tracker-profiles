# Web UI

Part of [CLAUDE.md](./CLAUDE.md), which says when to read it.

Lives in `net.zodac.tracker.web`. Uses the JDK `com.sun.net.httpserver.HttpServer` (module `jdk.httpserver`, included in the `jlink` list in
`docker/Dockerfile`) with virtual threads, Gson for JSON, and no web framework.

- **`WebServer`** — opens the database, removes saved settings for options that no longer exist or are `Scope.STARTUP`, and registers the
  handlers. `stop()` (also run by a shutdown hook) closes the database.
- **`web.http`** — one handler per context: `RunApiHandler` (`/api/run`), `BrowserApiHandler` (`/api/browser`, see
  [Live Browser View](#live-browser-view)), `LogApiHandler` (`/api/logs?tracker={name}&after={id}`),
  `TrackerApiHandler` (`/api/trackers`, including `POST /api/trackers/import` for CSV content read by `TrackerCsvReader`,
  `GET /api/trackers/export` for a CSV file written by `TrackerCsvWriter` (every supported tracker with a username and password, or only the header
  row if none, so it doubles as a sample file), and `POST /api/trackers/bulk` to enable, disable or remove the selected trackers in one
  transaction, and `POST /api/trackers/failed-only` to enable every tracker whose saved result failed and disable every one whose result
  succeeded, in one transaction (`ApplicationDatabase.changeEnabled`), for the **Enable failed only** button of the Trackers tab, which, unlike
  Failures only, works after a restart), `SettingsApiHandler` (`/api/settings`),
  `ScreenshotApiHandler` (`/api/screenshots`, see [Screenshots](#screenshots)), `BackupApiHandler` (`/api/backup`, see
  [Backup and Restore](#backup-and-restore)), `StaticResourceHandler` (`/`, keeping each file in memory with an `ETag`). API handlers
  extend `ApiHandler`, which requires `Content-Type: application/json` (or another type of `acceptsContentType` that needs a CORS preflight) on
  `POST`/`PUT` (CSRF protection) and maps `HttpRequestException` to error responses.
- **`web.storage.ApplicationDatabase`** — SQLite (`sqlite-jdbc`), holding tracker credentials, settings overrides, the result of each tracker's
  most recent execution and the profile screenshots of its latest success (both shown on the Trackers tab), and the durations of its latest
  successful executions (see [Estimated Durations](#estimated-durations)), through one repository each: `credentials()`
  (`TrackerCredentialRepository`), `settings()` (`SettingRepository`), `results()` (`TrackerResultRepository`), `screenshots()`
  (`TrackerScreenshotRepository`, file paths only) and `durations()` (`TrackerDurationRepository`). The repositories run their SQL through
  `DatabaseConnection`, the single connection (WAL journal, `synchronous=NORMAL`), which holds a lock for each statement or transaction
  (`query`, `exists`, `update`, `batch`,
  `inTransaction`): SQLite allows one writer, so a connection pool would not help. Keep all SQL in the repositories, as constants using numbered
  parameters (`?1`), and wrap any multi-statement change in `inTransaction`. Lists for the web UI use `credentials().findAllStatuses()`, which never
  decrypts a password; only an execution and the CSV export decrypt them (`credentials().findAll()`). Apart from the CSV export (a file download, so
  that it can be imported again) and a backup that includes them, passwords are never returned by the API; a `null` password on save
  keeps the stored one, and an empty password removes it (the UI shows a saved password as a placeholder value, `SAVED_PASSWORD_VALUE` in
  `js/constants.mjs`). Passwords are encrypted by `PasswordCipher` (AES-256-GCM, tracker name as associated data) with a key derived (PBKDF2) from the
  required `SECRET_KEY` env var and a salt stored in the `metadata` table. `ApplicationDatabase.open` encrypts any plain-text passwords, and fails if
  a stored password cannot be decrypted (the secret changed). `SECRET_KEY` is `ConfigurationOption.sensitive()`: never returned by the API (left
  out of `SettingsService.listSettings`, so not shown on the Settings tab) or logged.
- **Schema migrations** — the schema is versioned by Flyway (`flyway-core`, which includes SQLite support): `ApplicationDatabase.open` applies the
  migrations in `src/main/resources/db/migration` before opening its connection. To change the schema, add the next `V<n>__<description>.sql` (never
  edit a released migration, as Flyway validates their checksums), and update `LATEST_SCHEMA_VERSION` in `ApplicationDatabaseTest`. A database created
  before versioning is baselined at version 0, so `V1` (which uses `IF NOT EXISTS`) and every later migration run on it. Tables are `STRICT, WITHOUT
  ROWID` with a `TEXT` primary key (`COLLATE NOCASE` for tracker and setting names), so lookups and ordered scans by name need no other index; SQLite
  cannot alter a table in place, so a change to a column is a copy into a new table (see `V2`). Add an index only for a query that filters or sorts by
  a column other than the primary key (check it with `EXPLAIN QUERY PLAN`). Flyway's own logging is limited to `WARN` in `log4j2.xml`.
- **`RunManager`** — runs one execution at a time on a background thread. Before each run it calls `Configuration.reload(...)` with the
  overrides saved in the database, so settings take effect without a restart. Implements `ExecutionListener` to track the progress of every tracker
  (`TrackerState`: waiting, running, succeeded, failed or cancelled, with its attempt and completed `TrackerStep`s), which `RunStatus` returns to the
  UI along with any pending user inputs.
- **Failures only** — `POST /api/run/failed` calls `RunManager.startFailedTrackers(BrowserResolution)`, which executes only the trackers that
  are `FAILED` in the current (or most recent) execution (`RunStatus.failedTrackers`, empty while one is in progress) and are still enabled. The UI
  shows the button next to Start only when that list is not empty. The trackers that succeeded are kept in the status (with their screenshots and
  logs, `WebLogAppender.clear(keptTrackers)`), and the failed ones are reset to waiting in place, so the Main tab lists every success since the last
  full execution (in memory, until a restart); a full execution clears them all.
- **Cancelling one tracker** — `POST /api/run/cancel/{tracker}` calls `RunManager.cancelTracker`, only for a `RUNNING` tracker:
  `ExecutionCancellation.requestTrackerCancellation` stops its retries (`ProfileScreenshotExecutor`) and its wait for an input, and
  `DriverPool.terminate` kills its browser processes (found by the `--user-data-dir` of the driver the tracker was `assign`ed), so its current
  Selenium call fails. Failures of a cancelled tracker are logged at `DEBUG` (`ExecutionCancellation.isCancelled(trackerName)`), and it fails
  ("Cancelled by the user"), so Failures only executes it again.
- **No setting changes during an execution** — `SettingsService` rejects every save or reset with `IllegalStateException` (HTTP 409) while
  `RunManager.isExecutionInProgress()`, and the web UI locks every setting, so an execution always uses the configuration loaded when it started.
  After a save, `SettingsService` notifies its `SavedSettingsListener` (`RunManager.applySavedSettings`), which reloads the configuration.
- **`SettingsService`** — resolves each setting as saved value → environment variable → default, and validates all values together by calling
  `ApplicationConfiguration.load(overrides)` before saving. A saved value is kept (across restarts) even if it equals the environment variable or
  default (the API can reset it, but the web UI has no reset). A `Scope.STARTUP` option is never saved (`SettingsService` rejects it, and
  `WebServer` removes any saved value on startup), so `RunManager.reloadConfiguration` applies every saved value as it is.
- **User input** — manual trackers call `awaitUserInput(elementToHighlight, instruction)` (in `AbstractTrackerHandler`), which highlights the element
  and calls `DisplayUtils.confirm(trackerName, instruction)`, which waits in `framework.input.UserInputRequests` until the user responds in the web UI
  (`POST /api/run/input/{id}/continue|skip`) or the page in the browser changes; it never times out (only a cancellation ends it otherwise). The
  prompt in the web UI shows the tracker's browser, in which the user provides the input (see
  [Live Browser View](#live-browser-view)). There is no dialog on the display: the virtual display is never seen by the user. **Reload page**
  (`POST /api/run/input/{id}/reload`, `RunManager.reloadInputPage`) reloads the tracker's page with DevTools (`BrowserView.reload`), such as for a
  captcha that has expired, and keeps waiting: `UserInputRequests.reloading` stops checking the page for a change for 5s, so the reload is not
  taken as one.
- **`web.log.WebLogAppender`** — a Log4j2 appender installed programmatically, keeping the log messages of the current execution separately for
  each tracker (from the `tracker` key of the `ThreadContext`, since trackers run in parallel; messages not logged by a tracker are only written to
  the console), and each tracker's latest `INFO`+ message for `RunStatus` (cleared by `RunManager` when a step completes or an attempt starts). Each
  `LogEntry` also carries the attempt, `TrackerStep` and section it was logged in (see [Logging](./CONFIGURATION.md#logging)). It is cleared when an
  execution starts (except the trackers kept by Failures only).
  The UI fetches a tracker's logs only while it is expanded, polling with the ID of the last message it has, and groups them by step (a phase),
  with a divider per attempt once a tracker is retried and a heading per section. `RunStatus` gives each completed step's time for the phase
  durations.

## Backup and Restore

`web.backup.BackupService` creates and restores a backup: a zip (`BackupArchive`) with `backup.json` first (`BackupManifest`: format version, what
is included, and the `storage.DatabaseBackup` of `ApplicationDatabase.backup()`, every table except the credentials, read in one transaction), then
`trackers.csv` if the credentials are included (written by `TrackerCsvWriter` for `StoredTrackerCredential.isExported`, as the CSV export, with
each tracker's enabled state in the manifest), then the screenshot files under `screenshots/` if included (`RunManager.latestScreenshots(ALL)`, as
the Download menu's All, named by their path relative to the screenshot folder, the parent of `outputDirectory()`). `GET
/api/backup?credentials=true&screenshots=true` (`BackupApiHandler`) streams it. `POST /api/backup` takes the zip as the body (`Content-Type:
application/zip`, accepted by `BackupApiHandler.acceptsContentType`) and reads it as it is uploaded: the manifest (validated) and the CSV come first,
so the screenshot files listed in the manifest are only then extracted into the current screenshot folder (never outside it). The database is then
restored by `RunManager.restoreBackup`, which rejects it (`409`) during an execution, keeps only the settings of options that can be saved in the web
UI, and holds its lock while `ApplicationDatabase.restore` **merges** the backup in one transaction (settings, credentials, results, and the
screenshots and durations of each tracker in the backup replace those stored for the same setting or tracker; everything else is kept, so a legacy
tracker is never removed) and its in-memory state and the configuration are reloaded. A backup is a file kept by the user, so a change to what it
holds must increase `BackupManifest.FORMAT_VERSION` and keep restoring backups of every earlier version (a newer version is rejected). On the
Settings tab, the **Backup** card has only two buttons on one line, with no description: a Download backup menu (`<details>`, with a switch each
for the credentials and screenshots) and a Restore button (two-step `confirmThenRun`, then a file input), disabled during an execution.

## Screenshots

`ProfileScreenshotExecutor` reports each saved screenshot to the `ExecutionListener` (`trackerScreenshotSaved` and
`trackerFailureScreenshotSaved`). `RunManager` keeps the latest one per `RedactionType` (a retry replaces it) and the latest failure
screenshot (dropped when the tracker succeeds, as the file is deleted), and lists them in each `RunStatus.TrackerProgress`: a succeeded tracker
shows its profile screenshots, a failed or cancelled one only its failure screenshot, and a running one both. Only the current (or most recent)
execution is kept, in memory, except that `RunManager` keeps each tracker's latest screenshots across all executions: the profile screenshots of
its latest success (replaced when it succeeds again, kept when it fails) and the failure screenshot of its latest execution if it failed (replaced
when it fails again, dropped when it succeeds). `executionScreenshots()` (the profile screenshots of the trackers that
succeeded in the current execution only, never an earlier one or one before a restart) is used for the "Download all" button of the Main tab,
`latestScreenshots(ScreenshotDownload)` (every tracker's latest screenshots across executions, filtered by `web.screenshot.ScreenshotDownload`:
all, successful, one redaction type, or errors, counted in `RunStatus.downloads`) for the Download menu of the Trackers tab, and
`latestScreenshots(tracker)` (the latest execution only: profile screenshots if it succeeded, the failure screenshot if it failed, never both,
using the saved results) for the screenshots button of each row on the Trackers tab (`TrackerView.screenshots`), which expands the row with the
same thumbnails as the Main tab (`updateTrackerScreenshots`). They are saved in the database (`tracker_screenshots`, by
`ScreenshotFile.id`, in the order shown) when a tracker completes and loaded by `RunManager.create`, so they are kept across restarts. Only
screenshots whose files still exist are listed (and counted in `RunStatus`), so the button is hidden when there is nothing to send.

`ScreenshotApiHandler` only serves files listed by `RunManager` (by tracker name and screenshot ID, never a path from the request):
`?tracker=X&id=Y` is a single PNG (`&download=true` as an attachment), and `&latest=true` (Trackers tab) reads the screenshots of the tracker's
latest execution instead of the current execution. `&thumbnail=true` is a JPEG thumbnail of the top of the page, and
`&preview=true` (used by the gallery) the whole page scaled to 1920 wide (at most 10800 tall), or the PNG itself if it is not wider. Both come
from `web.screenshot.ScreenshotPreviews`, which never decodes a whole screenshot (an 8K full-page PNG needs over 600MB, more than the default
512MB heap): it decodes every `n`th pixel (keeping twice the target width, then scaling smoothly) in strips of at most 64MB, one image at a time,
and caches up to 64MB of images by path, last-modified time and kind. `?tracker=X` downloads all of a
tracker's screenshots, `?execution=true` downloads `executionScreenshots()`, and `?type=<download>` (required otherwise) downloads
`latestScreenshots(ScreenshotDownload)`. A download of one screenshot is the PNG
itself, and several are a zip (`ScreenshotArchive`, failure screenshots under `errors/`) named `tracker-profiles_v<version>_<yyyy-MM-dd_HH:mm:ss>`
from the execution start in `TIMEZONE`. The version is the `Implementation-Version` of the JAR manifest (set by the shade plugin), read by
`ApplicationVersion`, and `unknown` outside the JAR. The UI adds each screenshot's `savedAt` to its image URLs, so images can be cached by the
browser and a replaced screenshot is fetched again.

In the UI, the screenshots are shown in each expanded tracker above its logs (re-rendered only when they change), and open in a `<dialog>` gallery.

## Estimated Durations

When a tracker succeeds, `RunManager.trackerCompleted` saves its duration (`finishedAt - startedAt`, minus the time it spent waiting for user
inputs) with `durations().add`, which keeps only the latest `TrackerDurationRepository.KEPT_DURATIONS` (5) of each tracker. A tracker with at least
`MINIMUM_DURATIONS` (3) has an estimate, their average (`findEstimates`), kept in memory by `RunManager` (`estimatedDurations()`, loaded by
`RunManager.create` and reloaded after each save) and returned as `estimatedDuration` in `RunStatus.TrackerProgress` and `TrackerView`. Failed
and cancelled executions are never counted. `UserInputRequests` adds up the time each tracker spends waiting for inputs (`waitedMillis`, reset
by `RunManager.trackerStarted` with `resetWaited`), which `TrackerProgress.inputWait` returns, and each `PendingUserInput` has its `requestedAt`.

In the UI, `activeDuration` (`js/run.mjs`) is a tracker's running time without its input wait (so it stops while an input is pending), shown
against its estimate on its row, and `estimateRemaining` simulates the running and waiting trackers in execution order on
`NUMBER_OF_PARALLEL_THREADS` threads for the time left in the run card (or the whole execution before the first one, from the waiting trackers
built from the Trackers tab list). A tracker without an estimate is left out of it.

## Live Browser View

`framework.view.BrowserViews` holds a `BrowserView` for each tracker whose browser is open, by tracker name (case-insensitive):
`AbstractTrackerHandler.configure` registers it once the driver is acquired, `close()` unregisters it before releasing the driver, and
`RunManager.finish` closes any left. A `BrowserView` connects to the tracker's tab with the Chrome DevTools Protocol, through its own WebSocket
(`java.net.http`) to the browser's DevTools address (`BrowserDevTools.debuggerAddress`, also used by `CloudflareSolver`) and the tab's target ID
(the window handle), not through `chromedriver`, so it works while the tracker runs a WebDriver command. It is connected, and `Page.startScreencast`
started, only when a frame is first requested; frames are acknowledged after 100ms (limiting the frame rate), and the screencast stops once no frame
has been requested for 5s. Frame IDs increase across every view, so a new browser (on a retry) always has newer frames.

`BrowserApiHandler` serves `GET /api/browser?tracker=X&after=N`: the latest JPEG frame (its ID in `X-Frame-Id`) once one is newer than `N`, or `204`
after 1s, so the UI requests the next frame as soon as it has drawn the previous one. `POST /api/browser/input?tracker=X` (`{events: [...]}`) sends
the user's input, and is rejected (`409`) unless the tracker is waiting for a user input (`RunManager.isWaitingForInput`). Each
`BrowserInputEvent` (mouse, wheel, key or pasted text, with positions relative to the frame from `0` to `1`) is validated and clamped, then converted
to an `Input.*` DevTools command, so the page receives it as a real input.

In the UI (`js/browser-view.mjs`), frames are drawn on a `<canvas>` (the CSP does not allow `blob:` images), and streaming stops while the page is
hidden or the view is not in the page. The input prompt shows an interactive view (pointer events with pointer capture, keys while it is focused
except the paste shortcut, whose text is sent with `Input.insertText`), sending queued events in order, one request at a time. The wheel scrolls the
browser only while an interactive view is focused (a window listener, at the pointer if it is over the view, otherwise the middle of the page), and
the page otherwise (even over the view); only a focused (clicked into) interactive view has a ring in the `--selected` colour. The prompts
are in one collapsible `#pending-inputs` card below the run card (open by default, and again once none are pending), and their views stream
only while it is open. Every view has a toolbar to zoom the frame (`Fit`, which scales it down to the page, or a fixed level from
`BROWSER_VIEW_ZOOM_LEVELS`, scrolling the view; also Ctrl+scroll, and Ctrl+`=`/`-`/`0` while an interactive view is focused) or show it in full
screen. Zooming only changes how the frame is drawn, never the page in the browser (which would change its screenshots), and the zoom chosen for a
view-only view is kept in `localStorage` (an interactive view always starts at `Fit`). A running tracker's row on the Main tab has a closed **Live
browser** panel, which shows a view-only stream while it (and the row) is open.

## Cancelling an Execution

`POST /api/run/cancel` calls `RunManager.cancel()`, which stops the execution without stopping the application:

1. `ExecutionCancellation.requestCancellation()` sets a global flag. It is checked at checkpoints so no new work starts: before each tracker
   type (`ScreenshotOrchestrator`), each tracker, each retry attempt (`ProfileScreenshotExecutor`), while waiting for a user input
   (`UserInputRequests`), and whenever a driver is acquired or created (`DriverPool` — including no replacement for a dead pooled driver).
   Checkpoints throw `ExecutionCancelledException`.
2. `DriverPool.terminateAll()` kills every browser process descended from the JVM (`chromedriver`, Chrome, `selenium-manager`), including
   browsers still starting up, so in-flight Selenium calls fail immediately. It then runs `shutdown()` for bookkeeping.
3. The execution thread is interrupted, which cancels the worker tasks (unblocking any waiting on a pooled driver).

While cancelled, failures are expected and logged at `DEBUG` (not `WARN`), and trackers that fail or never start are not recorded as results.
The state is `CANCELLING` until the execution thread ends, then `CANCELLED`; a new execution cannot start until then, and
`ExecutionCancellation.reset()` is called when it does. When adding new long-running work or browser creation, add a checkpoint, and never
create a driver without registering it in `DriverPool` (or checking `ExecutionCancellation` after creating it).

The frontend is plain HTML/CSS/JS in `src/main/resources/web/` (served with `Content-Security-Policy: default-src 'self'`, so no inline scripts or
styles and no CDNs). `app.mjs` is the entry ES module (`<script type="module">`), wiring the event listeners at start up, and imports the modules
in `web/js/`: `constants`, `util` (DOM helpers, `request`, toasts), `run` (execution status and user inputs), `execution-trackers` (the trackers of
an execution and their logs), `browser-view` (live view of a tracker's browser), `screenshots`, `trackers` (Trackers tab and selection), `settings`,
`tabs` and `theme-toggle`. Modules only assign their own variables (imports are read-only), and import each other freely, since nothing runs before
`DOMContentLoaded`. ES modules must use the `.mjs` extension: the shared ESLint config (`code-quality-config/javascript/eslint.config.cjs`, which
lints all JavaScript) parses `.mjs` files as modules and `.js` files as classic scripts (`theme.js` and the redaction scripts).

The status is polled every 2s during an execution (1s while an input is pending) and every 10s while idle. While the page is hidden nothing is
polled, except the status every 10s during an execution (no logs), so the page title still shows when an input is needed.

- The Main tab lists the trackers of the execution grouped by state (rows are kept between status updates and moved between groups, so an expanded
  tracker stays expanded). It has no options. Before the first execution (`IDLE`), the enabled trackers are listed as waiting, as they would be
  once it starts, and Start is disabled while none are (`renderRunSummary`, also called by `renderTrackers`). Rows are also kept when an execution
  starts (a row whose tracker is waiting again is collapsed and its logs reset), and kept while the execution prepares its trackers, so nothing is
  re-rendered. A running tracker's row has a Cancel button (both Cancel buttons use the two-step `confirmThenRun` of `util.mjs`, not
  `window.confirm`: the first click arms the button by its `data-confirm-key`, a click elsewhere or Escape disarms it), each group has
  previous/next buttons (`scrollToGroup`), the run card is pinned under the header (`position: sticky`, except on small screens) and condensed
  (one line, smaller buttons) once pinned, when `#run-card-sentinel` above it scrolls under the header (`setUpRunCardCondensing`, an
  `IntersectionObserver`), with a bottom margin keeping the room of the full card so the page below never moves, and the header
  status has a tooltip with the count of each state. Every tab is 90% of the window wide (at least 1320px), for the browsers of the inputs. The
  Settings tab shows every option under its `ConfigurationOption.Group`, in the order of the constants (`SettingsService.listSettings` sorts by
  group), so the run options come first, with `Scope.STARTUP` options read-only. A group whose options are all `Scope.STARTUP` (such as System)
  is listed after the Backup card instead, collapsed by default and without descriptions (`#settings-read-only-groups`). A value saved in the UI
  that differs from its environment variable (or default, if not set) is marked with a bar (`SettingView.changedInWebUi`; a saved value has no
  badge). While an execution is running, every option is locked. `MULTI_SELECT` options are a list dragged into order (or moved with the arrow
  keys on the handle), each with a switch to include it. An `INTEGER` option with at most `NUMBER_LINE_MAXIMUM_VALUES` (32) valid values is a
  number line (a slider with a tick for each value, saved when released), any other a text field.
- The Trackers tab has a **Download** menu (`#download-menu`, a `<details>` closed by a click outside it or Escape), listing
  `RunStatus.downloads` with their counts (`updateTrackerDownloads`, re-rendered only when they change), an option with none disabled.
- The Trackers tab groups trackers as enabled, disabled, and unset (no username or password, with the last run, enable and
  remove columns hidden). Rows are kept between renders and only moved rows change place, and when a tracker moves the page is scrolled to keep the
  rows around it still (the page never follows the moved row). A click selects a tracker (Ctrl/Cmd+click adds or removes one, Shift+click
  selects a range from the last tracker clicked without Shift, Ctrl/Cmd+Shift+click adds it), and Alt+click is left to the browser to select text
  (the rows' text is not otherwise selectable). Only enabled and disabled trackers can be selected (`isSelectable`, by displayed group), never
  unset or legacy ones (a tracker that becomes unset is deselected). Ctrl/Cmd+A (`selectAllTrackers`, outside text fields and dialogs) selects
  the rest of a group when all the selected trackers are in it, otherwise every tracker in the open enabled and disabled groups. The selection
  bar enables, disables or removes the selected trackers together. A tracker whose credentials change its group while it is being edited is
  pinned in its group until the user clicks outside its row, or makes no change for 10s.
- A legacy tracker (anything stored in the database for a name with no handler, such as a removed tracker) is listed by `TrackerApiHandler`
  (`TrackerView.legacy`) in a Legacy group on the Trackers tab, with its last run and screenshots, so they can still be retrieved if the tracker
  goes down. It is never executed (`RunManager` skips it) and **never removed automatically**: only the user's remove (`DELETE`, or the bulk
  `remove`) clears its credentials, result and screenshots (`ApplicationDatabase.removeTrackers`, `RunManager.forgetTrackers`), keeping the files.
  Trackers are identified only by name (case-insensitive, `TrackerHandlerFactory.findMatchingHandler`), with no aliases, so renaming a
  `@TrackerHandler` is the same as removing it and adding a new tracker: the old name becomes legacy, and nothing is carried over to the new name.
- There are no save buttons: every change is saved automatically and confirmed with a toast. Text inputs save after a 1s pause in typing (or
  on blur/Enter), switches and selects save immediately. Saves are queued so they reach the server in order, and rows are updated in place
  (not re-rendered) so the focused input is never replaced.
- The theme is light/dark, following the OS until the user picks one with the header toggle. The choice is stored in `localStorage`, and
  `theme.js` (a blocking script in `<head>`) applies it before the first paint. `theme.js` always sets `data-theme` (the saved choice, otherwise
  the OS preference, following OS changes), so `style.css` defines the dark colours once, for `[data-theme="dark"]`, with no media query.
