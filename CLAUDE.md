# CLAUDE.md — GFK dashboard

Orientation for working in this repo. Deep data-model notes live in **`ai.md`**; the plan in
**`roadmap.md`**; per-issue Hungarian notes in **`data/notes/Task-*.md`** (the owner edits these —
don't overwrite without an explicit request).

## What this is
A single-page HTML dashboard for analysing **FaceKom iOS identity-verification sessions** pulled from
Firebase Crashlytics. The goal: explain **why verification sessions abort/fail**, with a FaceKom
session id + timestamp the owner (no prod access) can hand to his boss to verify in production.

## Run / deploy
- **Local server:** `node server.js` → http://localhost:3737 (serves `data/dashboard.html` at `/`,
  static `data/`, plus `/api/save-note|discover|collect|save-investigations|save-reviewed`).
  `LOGS_DIR = data/logs`. If `:3737` is stuck: `lsof -ti tcp:3737 | xargs kill -9`.
  `collect-incremental.sh` starts it itself (`ensure_server`, inlined `gfkserver start` so it
  works from cron too) — after any collect the dashboard is browsable locally without asking.
- **Deploy:** push to `development` → **`.github/workflows/pages.yml`** builds a CURATED artifact
  (`index.html` + only the files the page fetches, and only for **active** versions ⇒ ~20 files /
  8 MB) and deploys it. Pages **Source must stay "GitHub Actions"** — the old "deploy from a
  branch" mode published all 6094 tracked files / 188 MB and blew the 10-minute deploy timeout.
  A local push hook sends a Telegram with the Pages link ~2 min later.
  New file the page needs at runtime ⇒ **add it to the workflow's copy list**, or it won't be live.
- **Pages deploy gotchas** (all three cost us an afternoon on 2026-08-06):
  - Concurrency groups are per-REPOSITORY. GitHub's built-in `pages-build-deployment` owns the
    group literally named `pages`, so ours must not be called that (it's `pages-dashboard`) —
    otherwise the two flows queue behind and cancel each other, and the build shows up as
    "cancelled after 15m" having never actually run.
  - Both flows run as long as Source is "deploy from a branch"; switching Source to GitHub
    Actions is what retires the legacy one.
  - **No "Run workflow" button**: `workflow_dispatch` is only offered for workflow files that
    exist on the DEFAULT branch (`main`), and ours lives on `development`. Trigger a deploy with
    a push, or with "Re-run all jobs" on an existing run.
- **`cp index.html data/dashboard.html` before every `index.html` commit, and commit BOTH files** —
  the server/Pages serve `data/dashboard.html`, so an un-synced edit won't show up.
- **Collect data:** the normal path is the wrapper — `./collect-incremental.sh [1d|3d|7d|90d]`
  (default `1d`): discovery at 90d per active version, then collect within the window, then
  `build-data.js` + commit + push, self-reporting to Telegram. A full run of both active versions
  takes ~3 minutes.
  - **One pass, all versions (default since 2026-11-26, `COLLECT_ALL=1`, api mode):** a single
    `npm run collect` with NO version filter — issue list (non-fatal + fatal, `FaceKom` search)
    straight from the API, no UI discovery; each event is routed to `events_<displayVersion>.csv`,
    `issues_<v>.csv` is REWRITTEN per version afterwards (one extra API call per version, same
    browser: events/users per issue since the epoch, one row per issue name), and an unseen
    app version is appended to `version_releases.csv` **INACTIVE (active=0)** — G switches it on by hand; its events are still stored. Never re-enable an off version yourself. (3.10.0: switched on by G on 2026-12-07 — prod release started that day, phased rollout over 1 week ⇒ full availability ~2026-12-14; early 3.10.0 numbers come from a small user slice.) ~20 s for a quiet day vs ~30 min
    for the old per-version × per-issue walk (one browser launch per issue). `COLLECT_ALL=0` brings
    the old walk back. A hit on the 1000-key cap prints `[GFK:CAP1000]` → Telegram alert.
  - **`COLLECT_MODE` (default `api`)** — `api` calls the console's OWN JSON API
    (`crashlytics-pa.clients6.google.com`): `metrics:listFirebaseTopOpenIssues` → issue id,
    `issues/<id>/metrics:listSessionEventIds` → every `{sessionId,eventId}`,
    `processedevents/<sessionId>_<eventId>` → the full event *including all breadcrumbs*. One GET per
    event instead of four tab clicks and a download, and **we** pass `interval:{startTime,endTime}`.
    That last part is the point: driving the UI, `time=3d` got resolved by the console to a range
    **ending ~1.5 days ago** (the issue list and the event list computed intervals a full day apart),
    so short windows silently missed the newest events. Auth is the console's own time-bound
    SAPISIDHASH header — captured from one real request, then the calls are issued from INSIDE the
    page (`page.evaluate` + `fetch`); from Node the same call returns 401. On 401 it re-captures once.
    `COLLECT_MODE=scrape` restores the old UI walk — the endpoints are internal and undocumented,
    so keep the fallback working.
  - **Crashes (fatal):** discovery only sees FaceKom-titled NON-fatals, so in api mode the wrapper
    adds one pseudo-issue `crashes (all)` per version → `COLLECT_CRASHES=1` lists the open crash
    issues matching the same `FaceKom` search (`eventType: FATAL`; FaceKom crashes only — G's call;
    the API search also hits the `[FaceKomSDK]` frame module) into the same
    `events_<v>.csv`, `crash_kind=CRASH`, issue title in `nserror_domain`. Not in `issues_<v>.csv`.
    Stack trace + fatal message go into the log file's `crash` block; **`build-data.js` assembles
    `data/crashes.json`** (all active versions) → the dashboard's **Crashes** section. Hand-edited
    `title` / `diagnosis` per issue_id survive rebuilds (fallback: the pre-3.9.0 archive's file).
  - Single issue, by hand:
    `HEADLESS=true ISSUE_VERSIONS="3.8.2 (2823)" ISSUES_CSV=./data/issues_3.8.2.csv EVENTS_CSV=./data/events_3.8.2.csv npm run discover`
    then `npm run collect` (add `ISSUE_TYPES_LIST="<issue name>"` to limit it).

## Verify UI changes (do this before committing)
Headless Playwright against the running server, capturing page errors:
```
NODE_PATH=/Users/lizik.gabor/DEV/GFK/node_modules node <script>.js   # page.goto :3737, page.on('pageerror', …)
```
Wait for `#reportTable table.report-table` (or the gantt) to render before asserting. Data loads
async and top-level `let` vars (e.g. `events`) are NOT on `window` — wait on the DOM, not `window.events`.

## Architecture
Everything user-facing is **`index.html`** (~3000 lines: CSS + markup + one big script). `server.js`
is a thin static+API server. Data is CSV/JSON/log files under `data/`.

Page sections (top→bottom): global filter bar → **Report** → Day Timeline (gantt) → Stats/Issues/
Analytics/Step-funnel → Events grid → Dev tasks.

### Key data files
- **`data/version_releases.csv` — `version,build,date,active`: the single source of truth for
  which versions are in play.** `active=1` ⇒ the dashboard offers it, `collect-incremental.sh`
  collects it, the Pages workflow publishes it; `active=0` ⇒ archived (data stays in the repo,
  hidden behind the 🗄 archív toggle, loadable locally, NOT published). Switching a version on/off
  = one character here. `build` feeds `ISSUE_VERSIONS="<v> (<build>)"`.
- `data/issues_<v>.csv`, `data/events_<v>.csv` — Crashlytics issues + per-event rows.
  Column `sdk_version` = the app's `FACEKOM_SDK_VERSION` Crashlytics key (set since 3.8.0) →
  card meta + Keys tab, Timeline2 SDK column, violet first-seen line on the Timeline. Rows that
  predate the column: `COLLECT_MODE=api BACKFILL_SDK_VERSION=1 EVENTS_CSV=… npm run collect`.
- `data/events_<v>.json` — what the dashboard actually loads (built by `build-data.js`, embeds
  every breadcrumb). Committed.
- `data/logs/<event_id>.log` — JSON `{ …, logs_and_breadcrumbs: [...] }` per crash report.
  **LOCAL ONLY — gitignored** (6k+ files / 121 MB). Only `build-data.js` reads them; it refuses to
  rewrite a JSON from fewer logs than it already contains, so a fresh clone can't blank the data.
- `data/developer_tasks.csv` — `id,title,priority,resolution,category,noteFile,attachedSessions`
  (attachedSessions = `|`-joined Firebase session ids).
- `data/investigations.json` — per-FaceKom-id outcome overrides `{ outcome, note, ts }`.
- `data/collect-gaps.jsonl` — append-only record of issues the collector opened but got no event
  out of (3 tries), or where the event list returned fewer keys than the issue list promised. Each
  line says what we asked for (version + window) and what the console actually resolved it to. An
  empty file means nothing was silently dropped; the run's final Telegram message flags new lines.
- `data/reviewed_sessions.json`, `data/version_releases.csv`.
- **`data/backend_versions.csv` — `env,version,since,note`**: hand-kept FaceKom BACKEND version
  timeline (the crash data never names it). `backendOfGroup` picks the newest row of the session's
  env with `since` ≤ session start → `BE …` chip + Backend column in the abort categories, and
  a teal `BE <v> · <ENV>` rollout line on the Timeline (`initial` rows draw none). Prod is
  `initial` (old, number unknown); test/dev run `1.9.11.44` (expected to fix the reconnects). **When
  prod switches, add a `prod,<version>,<date>` row** — earlier sessions keep `initial`.
- **`archive/pre-3.9.0/`** — everything from 3.7.0–3.8.2 (events/issues/investigations/tasks+notes,
  old reports; logs+screenshots local-only/gitignored). Fresh start on 2026-09-28 with 3.9.0: the
  page offers active versions only, no archive toggle, no dev tasks. Read-only reference.
  **2026-11-26: every app version is active again** (G: users on older apps count too). Their
  events/issues CSV+JSON, logs and investigations were copied back from here into `data/`, and
  collect now tops them up from Crashlytics (90-day retention ⇒ the archive copy is the only
  source for anything older). Archive rows predate `sdk_version` → shown as `n/a`
  (`sdkMissingWhy`); `perm` on a pre-3.9.0 app is `perm-old`, not a regression.
- **`archive/pre-cfg-2026-11-26/`** — ALL versions' data up to the prod backend config change
  (2026-11-26 16:57 — first logged as 16:25, moved past session d8ca106b… that ran 16:50–16:56 on the old config): events/issues CSV+JSON, crashes, investigations, collect-gaps. G's call: the
  data before it is unreliable, only what comes after the config matters, so `data/` restarted
  EMPTY (header-only CSVs, `[]` JSONs) with every version still active. **`COLLECT_SINCE`**
  (set in `collect-incremental.sh`) clamps the API collector's interval start, so no window size
  brings pre-epoch events back. Keep analysis of the archive light — the data is known-bad.
- **Event-list cap:** `listSessionEventIds` returns at most **1000** keys per query (the NEWEST
  ones — the start of the window is what gets cut). The collector logs it to `collect-gaps.jsonl`
  as `keys=1000 expected=N`; **tell G whenever an issue hits 1000** (fix then: split the interval).

### Code map (functions in index.html)
- **Load/render:** `loadData()` (reads `version_releases.csv` FIRST → `applyVersionConfig` fills
  `APP_VERSIONS`/`ARCHIVED_VERSIONS`) + `ensureVersionsLoaded()` (lazy per-version, also pulls that
  version's issue CSV) → `renderAll()`. `rebuildIssueIndex()` re-merges the Issue Types table when a
  version arrives late. Globals: `events`, `gVersionFilter` (a version key or `'all'`),
  `gOutcomeFilter`, `gFkFilter`, `investigations`, `devTasks`, `reviewedSessions`.
- **Report view:** `buildReportSessions()` (group all version-scoped events into FaceKom-session
  lanes, across all days) → `renderReport()`. Abort engine: **`deriveAbortExits(group)`** +
  `mergeGroupLogs(group)`; step helpers `stepFromMsg`, `deriveStuckStep`, `deriveLastStepSmart`;
  `ticketOf` (task_t9 → `Task-009`), `toggleReport`, `reportFilterFk`.
- **Day Timeline (gantt):** `buildGanttModel()` → `renderGantt` / `renderGanttTimeline` /
  `renderGanttList`; `buildTimeMap`. Groups by Firebase session, lanes by FaceKom session.
- **Event card:** `renderSessionCard(group, idx)` (reports sorted by end-time, latest/most-complete
  selected), `openGanttCard(sessId)`; `getAbortCause(group)`, `deriveSessionOutcome`, `deriveLastStep`.
- **Dev tasks:** `loadDevTasksFromCSV()`, `renderDevTasks()`, `getTasksForSession(sessId)`.
- **Util:** `esc`/`escAttr`, `fmtTs`, `parseTs`, `gStartTs`/`gEndTs`, `gDayKeyOf`, `normalizeOutcome`,
  `facekomSessionId(ev)`, `fkBase(fk)` (= identity).
- **SDK message localization:** the SDK's status/error strings come out in the DEVICE language —
  en, de (3.7.1+) and hu (3.8.1+) all appear in the same data — and the placeholders move with the
  grammar (hu drops the colon: `Facekom végzett finished státusszal.`). `canonSdkMsg` folds every
  known variant back to the canonical **English** form and `canonEventLang` applies it to
  `nslocalized_description` + every breadcrumb **at load** (both `ensureVersionsLoaded` paths), so
  the data files stay verbatim and every parser downstream matches English only. The original is
  kept on `log.msgRaw` (timeline hover). **New language / new SDK string ⇒ add a row to
  `SDK_MSG_L10N` (+ its token to `SDK_MSG_L10N_HINT`), never a second pattern in a parser.**

## Domain glossary
- **Firebase session** = `session_id_base` (32-char hex). **FaceKom session** = the videoID token
  `<uuid4>[-<unix_ts>]`. **The `-<ts>` suffix is PART of the id** — `<uuid>-<ts>` ≠ `<uuid>` ≠
  `<uuid>-<other ts>` (separate identifications). `fkBase()` is identity; never strip the suffix.
- **Hierarchy:** user → attempt (FaceKom session) → Firebase session → crash report(s). One FaceKom
  session can span several Firebase sessions, even across days. One Firebase session's breadcrumbs can
  hold several retry/close cycles — **merge all its crash reports** to see the full timeline.
- **Duplicate reports:** Crashlytics regularly files the SAME report twice with an identical
  breadcrumb count, and often only ONE copy carries the `identification_link` (⇒ the FaceKom id).
  `deduplicateGroupEvents` merges them (same crash kind + overlapping time + identical step
  sequence, keep the more complete one) and **breaks a tie in favour of the copy that has the id** —
  otherwise event_id order decided and the id could be thrown away. For the same reason
  `renderSessionCard` falls back to any report of the session when the primary has no id; without
  it the card titled itself with the raw Firebase hex while the Day Timeline showed the FaceKom id.
  Collecting via `COLLECT_MODE=api` largely retires the problem: 100% of API-collected rows carry
  the link, against ~90% of the scraped corpus.
- **Verification flow:** voice-liveness-check → deepfake-detection → customerPortrait → idFront →
  idBack → hologram → id-back-video → twoFactor → end(finished)→approve (varies by doc type).
- **Outcome:** approve / aborted / failed / reject / other (`deriveSessionOutcome`); per-FaceKom-id
  override via `investigations`. Reject/fail reason is in `end(status:"failed", … reason = "X")`.
- **≈ possibly approve:** a session that reached `twoFactor` and then just stops being reported —
  no `end(…)` of any status AND no `user initiated closing` — is a **telemetry gap, not a drop-off**
  (nothing can fail at 2FA any more). It derives as `approve` (`isPossiblyApprove`) but carries an
  `≈ possibly` chip everywhere, because the verdict is INFERRED, not SDK-reported. The missing close
  breadcrumb is the whole discriminator: users who really quit at 2FA (no SMS) do log it, and they
  stay `aborted` — they have no `end(aborted)` either, since 2FA isn't a video step. Gate every chip
  and counter on `isPossiblyApproveSession(group, fk)` (an `investigations` outcome override retires
  the marker); `normalizeOutcome`'s enum is deliberately unchanged — `≈ Possibly` is a *view* over
  the approve bucket. These lanes stay listed in the Report on purpose: they're the to-verify queue.
  `buildStepFunnel()` buckets outcomes **separately** from `deriveSessionOutcome` — keep both in sync.
- **PROD / TEST / DEV környezet:** három backend —
  `videoid-mobile.e-szigno.hu` (prod), `videoid-mobile-test.e-szigno.hu` (teszt),
  `videoid-mobile-dev.graphi.intra.microsec.hu` (dev, belső háló). Két független jel dönt, és nem
  mindig egyeznek: (1) az `identification_link` **hostja** = az a backend, amin a session
  **ténylegesen futott**; (2) `configuration` (Crashlytics `CONFIGURATION` key) = az **app build**
  (`PROD Release` / `INT Release`). PROD build teszt QR-rel a teszt backendre megy — ezért a host az
  erősebb jel, a build config csak fallback link nélküli reportokra (`envOfEvent`; `*.intra.*` host
  besorolhatatlanul is dev). Session-szint: egy nem-prod report az egész munkamenetet nem-proddá
  teszi, dev > test > prod sorrendben (`envOfGroup`). A globális **Env** szűrő alapból **PROD**
  (`gEnvFilter`), a `prod` bucket = "ami nem bizonyítottan test/dev", hogy a besorolhatatlan reportok
  ne tűnjenek el. Jelenleg csak 3.8.1-ben van nem-prod forgalom (10-ből 3 teszt lane, dev 0).
- **What counts as an ABORT:** the SDK fires `nextStep: end(status:"aborted")` **only when the user
  leaves a VIDEO step** (voice-liveness, deepfake, customerPortrait, id-back-video, hologram).
  Backgrounding a **non-video** step — e.g. 2-factor to read the SMS (`did enter background … ,
  isVideoStep:false`) — is NORMAL, the user returns, **not** an abort. Don't count every close.
- **Main finding:** ~70% approve; the real failures cluster at the live video steps (deepfake,
  voice-liveness) where the detection stalls and users wait 1–4 min, retry, then quit. See
  `archive/pre-3.9.0/data/notes/Task-009.md` and `archive/pre-3.9.0/non_approved_report.md`
  (pre-3.9.0). Since 3.9.0 the Report opens with an **abort-category table** (`laneAbortCategory`,
  `renderAbortCategories`; click a row to filter). **3.9.0 fixes the mic/camera permission
  problem** — the `perm` category is flagged red as a regression if anything lands there.

## Working conventions (owner = "G", Hungarian; talks via Telegram)
- Reply in **Hungarian** on Hungarian threads. Ack first, then work; report progress, don't go silent.
- After a task: **commit and push** without asking (G checks Pages). Split `git add` and
  `git commit` into separate calls. End commit messages with the Co-Authored-By trailer.
- **Don't send dashboard screenshots** — G verifies the deployed page himself. Still verify locally.
- Don't write the owner's `data/notes/*.md` without an explicit request (his source of truth).
