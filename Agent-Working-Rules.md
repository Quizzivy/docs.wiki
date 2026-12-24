# Quizzivy — Agent Working Rules

Read this file at the start of every session. Read [`docs/quizzivy-spec-v0.3.md`](Spec-v0-3)
before touching any area you have not worked on before, and
[`docs/plan/00-overview.md`](Plan-00-Overview) before touching architecture.

## Four repositories since October 2026 (D-082)

Quizzivy was one repository, `SekiroKenjii/Quizzivy`, until the end of October
2026. It is now split, with each file's history kept, and the old repository is
an archive. These rules apply in every repository; each one's own `AGENTS.md`
adds what is specific to it.

| Repository | Paths named in these rules |
|---|---|
| `Quizzivy/sdk` | `api/openapi.yaml` (the source), `api/testdata/`, `api/catalogs/`, `sdk/` |
| `Quizzivy/api` | `server/`, `migrations/`, `seed/`, `docker/`, `docs/setup/`, the root `Makefile`, `Dockerfile` and `docker-compose.yml`; a pinned copy of `api/openapi.yaml` (`api/sdk-version`) |
| `Quizzivy/web` | `web/`, `docs/design/` (the deck and its proposal pages); its CI and deploy are in [`docs/ci.md`](Setup-Web-CI) and [`docs/deploy.md`](Setup-Web-Deploy) |
| `Quizzivy/docs` (this one) | [`docs/quizzivy-spec-v0.3.md`](Spec-v0-3), [`docs/quizzivy-word-import-spec.md`](Word-Import-Spec), `docs/plan/`, `docs/team/`, the wiki build, the project sync |

A path below means that path in the repository that holds it. Where a section
describes a command (`make dev`, `make gen`) or CI, it now runs in that
repository, and its README and `AGENTS.md` say how; where they and this file
disagree about the mechanics, theirs is current.

## What was built, and what comes next

The product was rebuilt to a design deck release by release, R1 (v0.7.0) to R11 (v1.0.0)
([`docs/plan/70-redesign-overview.md`](Plan-70-Redesign-Overview)). That programme is complete with v1.0.0, and
[`docs/plan/82-after-v1.md`](Plan-82-After-V1) is the plan from there. What it leaves in force:

- `docs/design/deck/` in `Quizzivy/web` is the source of truth for the UI, and the pages under its
  `proposals/` for what was drawn after it. Deliberate departures are in [`docs/design/gaps.md`](Design-Gaps). The
  old mockups and their board ids (A-, F-, G-, S-, E-, B-) are gone; do not cite them.
- The deck's tokens and geometry (control heights, radii, badge and card shapes) are the
  primitives' only ones, and every screen follows the theme. A screen is not restyled on its own: a
  change to its look is a proposal page first.
- Four addresses: `quizzivy.com` is the landing site, `my.quizzivy.com` the students' host,
  `portal.quizzivy.com` the staff's, and `api.quizzivy.com` the API (spec §5.8, §5.9).
- Permissions, not paths, gate the API ("Authentication and authorization" below). An old
  `/admin/*` bookmark that is no route of the Admin console redirects to the same path under
  `/teacher`.

## Sources of truth, in order

1. [`docs/quizzivy-spec-v0.3.md`](Spec-v0-3) — product and engineering spec
2. `docs/plan/` — the implementation plan derived from it
   (`docs/design/deck/` is the UI; spec §12 records the rules drawn from it,
   and [`docs/design/gaps.md`](Design-Gaps) the decided departures)
3. `api/openapi.yaml` in `Quizzivy/sdk` — the API contract; spec §15 is documentation of it
4. The `postgres-best-practices` skill — all DDL and SQL
5. <https://www.postgresql.org/docs/18/index.html> — anything PG-version-specific

Where 1 and 2 disagree, the spec wins and the plan gets corrected.
Where 4 and 5 disagree, the PostgreSQL docs win.
Where 3 and anything disagree, fix `openapi.yaml` in sdk first, then move the
pin in api and web to the version it publishes.

Install the skill with `npx skills add neondatabase/postgres-skills`. One live
conflict to know: the skill teaches the pre-18
`ADD CHECK NOT VALID → VALIDATE → SET NOT NULL` pattern. PG18 has a native
`ALTER TABLE … ADD CONSTRAINT c NOT NULL col NOT VALID`; per rule 5, use it.

## Non-negotiable

- Target PostgreSQL 18. Do not write DDL that silently degrades on 16/17.
- No `SELECT *` anywhere in application code.
- Student-facing payloads never contain `isCorrect`, `sampleAnswer`,
  `acceptedAnswers`, or `transcript`. The session payload (`GET
  /app/attempts/:id`) also never carries the result-only keys:
  `correctOptionIds`, `correctAnswers`, `correctMatches`,
  `correctOptionId`, `band` or `criteria`; they appear only on the result,
  behind the review policy. There is a test asserting this (E2E 9); do
  not weaken it.
- Every unauthenticated endpoint is rate-limited and leak-reviewed in the
  same PR that adds it.
- Never remove or skip a failing test to make CI green. Fix it or flag it.
- No new dependency without a stated reason in the PR description.
- Never commit secrets. `.env.example` stays current; `.env` stays ignored.
- **Never hand-edit generated code.** `server/gen/openapi/`, `server/gen/contract/` and
  the SDK in `sdk/` (all but `index.*`, `README.md` and `package.json`'s
  fields other than `version`) come from
  `api/openapi.yaml`. Change the contract and run `make gen`. CI fails on drift.
- **The contract is the SDK** (`@quizzivy/sdk`, D-080). Keep a change additive:
  a breaking one (`make sdk-check` says) needs the `contract-breaking` label,
  a D-entry or the owner's approval in the PR body, and a release-notes line
  for tabs loaded before the deploy. Never touch `info.version` outside the
  release PR.
- **`attempt_events`, `audit_log` and `messages` are append-only.** The app
  role has no `UPDATE` or `DELETE` on them. Do not grant it. A message is
  deleted in one place only: D16's anonymisation of an account's direct and
  colleague conversations, as `quizzivy_maintenance`.
- **A direct message is readable by its two participants only, a staff
  member and a student or two staff members** (D17, F2). `scope.all` never
  opens one, and neither does any other permission: an Admin's id answers a
  direct or colleague thread, its messages and its files as a missing one
  does. Widening who may start a thread (any staff member to any student, any
  colleague to any colleague) never widens who reads one: a thread is
  addressed by its counterpart, so naming someone opens the caller's own
  thread with them. The data export carries counts, never contents. Class channels are class content and follow class scope.
  Message posts, reads and uploads are not audited (`messages` is the
  record), and an email never carries a message body.
- **The AI assistant never writes a grade, a question or a comment.** A
  suggestion is stored only when a teacher accepts it through an existing write
  (the import's reader returns printed lines as evidence, and review and the
  transactional commit decide what enters a test). No AI operation sends a
  student's name, email or id, a class or an attempt id; `operations_test.go` and
  `ai_flow_test.go` assert it. `ANTHROPIC_API_KEY` is a `config.Secret`, is never
  logged, and no error, log line or panic carries it. The tiers' models and
  prices are configuration, and no model identifier is committed.
  `ai_usage_ledger` is append-only like `audit_log`: the app role has no
  `UPDATE` or `DELETE` on it.
- **The refresh call is single-flight.** Concurrent 401s must await one shared
  promise. Parallel rotations trip reuse detection and log the user out on every
  cold load. See [`docs/plan/30-risks.md`](Plan-30-Risks) R-06.

## Code style

**Comments.** The code says what it does; a comment says only what the code
cannot: the contract of an exported identifier, in one paragraph, and a
package comment naming the context's model. No comment inside a function
body. No doc comment on an unexported identifier. Directives (`//go:`,
`//nolint`) are not comments. The reasoning behind a decision belongs in the
commit message or in `docs/plan/`. This applies to the frontend as well.

- **No comment on the `package` declaration** except the package comment.
- Doc comments follow Google's style: start with the identifier's name, state
  what it is and any non-obvious contract, and stop.
- **Never use an identifier marked `Deprecated`.** `make lint` runs staticcheck,
  whose SA1019 fails the build on one.

**Go.** Google's Go Style Guide, strictly. `gofmt`, `go vet` and `staticcheck`
all have to be clean — `make lint` runs all three.

**React.** Vercel's react-best-practices, strictly:
<https://github.com/vercel-labs/agent-skills/tree/main/skills/react-best-practices>
The ones this codebase keeps hitting are narrow effect dependencies (depend on
primitives and stable callbacks, not objects), subscribing to derived state
rather than raw objects, and Set/Map for repeated lookups in a keystroke path.
`web/src/components/ui/**` is vendored shadcn and is exempt.

## Verified platform facts (PG18)

Checked against the docs, not recalled. Do not re-derive; do not assume otherwise.

- `uuidv7()` is built-in, no extension. Signature `uuidv7([shift interval])`.
- **Virtual generated columns are the PG18 default** and `final_score` uses one.
  Verified against 18.6: they **cannot be indexed** ("indexes on virtual
  generated columns are not supported"), cannot carry `UNIQUE` or `PRIMARY KEY`,
  and cannot have extended statistics. They **can** take `NOT NULL` and **can**
  be referenced by a `CHECK`, and `sum()` over one works normally. Do not write
  `ORDER BY final_score` on a cross-attempt query.
- `OLD`/`NEW` in `RETURNING` work in all four DML statements, but capturing an
  audit diff in one statement requires a **data-modifying CTE** feeding the
  `INSERT`. A bare `UPDATE … RETURNING` then `INSERT` is a read-then-write race.
- **Google sign-in does NOT use the GIS SDK.** This is an approved deviation
  from §2, not an oversight: GIS `initCodeClient` cannot send a `code_challenge`,
  and §5.3 requires PKCE. We build the authorization request ourselves against
  Google's `authorization_endpoint` with S256. Do not "fix" this by reintroducing
  `accounts.google.com/gsi/client`.
- **`CLIENT_IP_HEADER` must never be `X-Forwarded-For`.** Proxies *append* to
  that header, so a client can prepend its own value and choose its own
  rate-limit bucket, defeating §6.5 on exactly the endpoints it protects. Name
  only a header the infrastructure overwrites: `CF-Connecting-IP` behind
  Cloudflare's proxy, `X-Real-IP` set by Caddy on the VPS. The server refuses
  to start otherwise.
- **`unaccent()` is STABLE in PG18 — both the 1-arg and the 2-arg form.** It
  cannot go directly in an index expression. Use `app.immutable_unaccent()`,
  which pins the dictionary and asserts immutability. Changing the unaccent
  dictionary requires reindexing anything built on it.
- **`pg_trgm` is case-insensitive but not accent-insensitive.** `'nghé' ILIKE
  '%nghe%'` is false. Vietnamese search must go through
  `app.immutable_unaccent(lower(...))` on both the index and the query.
- **An `ON DELETE RESTRICT` key refuses as `23001 restrict_violation`**, not
  `23503 foreign_key_violation`, which a `NO ACTION` key raises. Map a refused
  delete through `db.ForeignKeyViolation`, which takes both;
  `constraints_test.go` pins the 23001 on `attendance_marks_session_id_fkey`.
- `NOT NULL … NOT VALID` exists **only** as
  `ALTER TABLE … ADD CONSTRAINT c NOT NULL col NOT VALID`. It is not in the
  `CREATE TABLE` grammar and not available via `SET NOT NULL`. On a greenfield
  table, declare `NOT NULL` inline — it is free.

`server/internal/platform/db/tests/pg18_test.go` pins all four. If it fails, the docs changed
and the plan needs revisiting.

## The composition root

`cmd/api/main.go` builds a logger, calls `core.Run`, sets the exit code.
`internal/core` is the composition root and the only package that knows every
module:

| package | holds |
|---|---|
| `core` (`core.go`) | `App`: config, signals, lifecycle, `Handler()`, `Serve()` |
| `core/wiring` | `Build`: one file per module, repository → `Application` → transport, in dependency order, starting with `access.go`, which refuses a database whose `app.permissions` lacks a key this binary knows; returns the `Assembly` (transports, the access application as `Principals`, token issuer, identity application, the AI `Completer` and the AI credits application). `ai.go` builds the AI module over the provider, which is nil without `ANTHROPIC_API_KEY`; `organization.go` builds the organization module over the media bucket, so a logo is stored when storage is configured and an upload answers `501` when it is not, and hands identity and classes its `SignInPolicy` query; `import_worker.go` gives the import worker the same provider and credits (`scanReader`) when the key is set, and no reader when it is not; `user_imports.go` gives identity the user imports when the import worker is configured (none, so `501`, without it) and builds `UserImportsWorker`, the runner the import worker drains after its own queue; `exports.go` builds the data export over the import bucket (a nil application, so `501`, without the import worker's configuration) and `ExportsWorker`, the runner the import worker drains after the user imports; `content_transfer.go` gives identity the adapter that moves one user's content to another; `email.go` builds `Mail`, the email outbox modules enqueue into and the dispatcher that sends it (Resend, or the sink directory outside production), which `Serve` and the import worker both run |
| `core/adapters` | platform clients behind module ports (`Google`, `AudioProbe`, and `AI`, the Anthropic client behind the ai module's `Completer`), one module's handlers behind another's port (`Media`, `MediaKinds`, and `ai_reads.go`: the tests, questions, attempts and identity reads the AI operations take), and `Principals`: the access module's `ResolvePrincipal` as `httpx.PrincipalResolver`. `adapters.NewAI` returns a nil `Completer` without the key, and every AI operation then answers `501 AI_OFF` and `GET /public/status` says `ai: false`, as media does without storage; `PDFPages` draws a scan's pages for the worker's AI reader; `ContentTransfer` moves a user's classes, tests, questions, question groups, media and assignments in one transaction; `LogoStore` and `LogoChecker` (through `imagesafe`) are the organization's logos; `ExportTable` and `UserImportTables` write and read a table through `tabular`, and `UserImportBudget` is the outbox's daily allowance |
| `core/router` | `Deps`, whose `Principals` resolves who a request acts as for the permission and docs gates (`New` refuses a nil one), `Modules`, the `Server` composite embedding every module's `http` type, `New` (middleware order, `/livez`, `/healthz`, `/docs`), `RateLimits` (per address or body field) and `PrincipalRateLimits` (per signed-in user) for contract operations, and `ServiceRateLimits` for the routes beside it |
| `core/jobs` | background commands (`PruneRefreshTokens`, whose 24-hour tick also runs `Housekeep`, the daily housekeeping whose steps `core/housekeeping.go` assembles, `PruneNotifications`, `RunEmail`, which sends the outbox in the API and in the worker, and `ReleaseStaleAiReservations`, which runs only when the provider is configured) |
| `core/maintenance` | the operator's commands `cmd/maintenance` runs as `quizzivy_maintenance` (`MAINTENANCE_DATABASE_URL`, never set on the API): `retention-sweep`, which a timer on the server runs nightly ([`docs/setup/operations.md`](Setup-Operations)), `retain-integrity`, `anonymize-user`, the maintenance windows, `rekey-join-codes`, `ai-credits` and `ai-reservations-sweep`; writes are dry runs until `-apply`, and the role holds what `00139_grant_maintenance_role.sql` grants, so a command that needs more grants it in its own migration |
| `platform/httpserver` | the HTTP server, its timeouts and graceful shutdown |

A new module is wired in `wiring/<module>.go`. An optional dependency stays a
nil interface (see `adapters/media.go`) so its operations answer 501, never a
nil-pointer 500. A cross-module need is a port typed as the other module's
handler (`cqrs.CommandHandler[…]`/`cqrs.QueryHandler[…]`) where one operation
is enough, and an adapter in `core/adapters` where several are. The dependency
rules between `domain`, `application`, `repositories`, `http`, `platform`,
`shared` and `core` are in [`docs/plan/60-backend-architecture.md`](Plan-60-Backend-Architecture) and enforced
by `core/tests/architecture_test.go`.

## Repository map

As in the monorepo; the table at the top says which repository holds each
directory now.

```
api/openapi.yaml   the contract — edit this first, then `make gen`
sdk/               @quizzivy/sdk, generated from the contract; the web links it (sdk/README.md)
web/               quizzivy-web
  src/             spec §3 layout -- source only, no tests; a feature's teacher
                   pages are in features/<name>/pages/teacher/ and an Admin's in
                   features/<name>/pages/admin/, the shells in layouts/TeacherLayout.tsx,
                   layouts/AdminLayout.tsx and layouts/shell/; features/notifications
                   is the bell and its preferences in both consoles; users, roles, audit,
                   exports, organization, ai-credits and api-reference are the Admin
                   console's, and admin-overview is its Overview; features/sharing is
                   the share dialog, Shared with me and the access helpers (R7),
                   features/messages the teacher's and the student's Messages (R7),
                   features/calendar the teacher's Calendar, New session and the
                   session popover (pages/teacher/) and the student's This week at
                   /week (pages/student/, R8), features/attendance the Attendance
                   page and a class's register (R8), features/gradebook the teacher's
                   Gradebook, its export dialog and term menu (pages/teacher/) and the
                   student's Grades at /grades (pages/student/, R9), and features/reports
                   the teacher's Reports (R9); features/vocabulary is the teacher's word
                   lists, features/courses the teacher's Courses, a course and the lesson
                   editor, features/learn the student's Learn, Course, Lesson and Flashcards
                   pages and Home's Practice card, and features/learning the teacher's
                   Assign dialog, class table and class progress, which word lists and
                   courses share (R10); features/landing is quizzivy.com, a build of its
                   own that imports nothing of the app's entry, and features/leads the
                   Admin's Consultation requests (R11); lib/i18n/schedule.ts is the one
                   formatter of slots, schedule lines, weeks, days and times for every
                   schedule surface
  tests/           units/ integration/ e2e/ support/ -- see web/tests/README.md
server/            Go module `quizzivy`: a modular monolith
  internal/core/     composition root: wiring/ router/ adapters/ jobs/
  internal/platform/ technical adapters (db context + repository base, storage, google, probe, httpx, httpserver, apidocs, anthropic, email, secrets, tabular, imagesafe, ...);
                     anthropic is the AI provider's client and the only package that imports its SDK;
                     email is the outbox, its templates and its senders (Resend, or a sink directory);
                     secrets seals short-lived values under SECRETS_KEY; tabular writes the CSVs people
                     download and reads the CSV and XLSX files they upload
  internal/shared/   kernel: cqrs, actor, paging, audit, stats, opt, validation, content,
                     access (permission keys, Principal, Scope, CanActOn), visibility (who a teacher reaches),
                     answered (when a saved answer counts as answered), schedule (the assignment status and close rules, a student's override of them, and the lock and recompute that move a deadline in progress),
                     ties (who has taught whom, R7), provenance (a row's last writer, R7), filetype (attachment sniffing, R7)
  internal/modules/  one directory per bounded context, four layers each:
                     domain/ application/{command,query,ports,model} repositories/ http/, tests in <layer>/tests/;
                     access (roles, grants, the principal cache; http/ serves /admin/roles);
                     ai (the provider port, the credits and the nine suggestions) is D4's, with
                     domain/prompts/ for each feature's prompt and schema;
                     notifications (the store, the kinds and their producers, the
                     due-time items, a user's switches) is R4's;
                     organization (the centre's one settings document: details, logos, sign-in
                     policy, retention), audit (the Admin console's read of the audit log) and
                     exports (an Admin's data export) are R5's; identity's and exports'
                     application/worker/ is the runner cmd/import-worker drives;
                     leads (the consultation requests of the landing site's form: the open
                     operation, the Admin's list, the notice to the centre) is R11's;
                     sharing (the grants of a test or a question set, the colleague
                     directory, Shared with me) and messaging (class channels, direct
                     threads, attachments, read pointers) are R7's;
                     timetable (weekly series, one-off sessions and per-date changes,
                     the calendar, attendance and its rates, the student's week) is R8's,
                     and serves classes the derived schedule and dashboard today's sessions;
                     gradebook (the gradebook, its CSV and Excel export, Reports and a
                     student's Grades: read models over the results, attendance and
                     activity other modules write, never written through; one counted-attempt
                     rule for all of them) is R9's;
                     vocabulary (word lists, words, flashcard assignments, the review
                     schedule, practice days) and courses (courses, units, lessons, the
                     classes that take one, the release rules, progress) are R10's
  tests/             end-to-end tests (build tag e2e)
  gen/openapi/       generated, committed, never hand-edited (gen/contract/ too)
migrations/        goose, forward-only, 00001…
seed/              seed data — never in a migration
docs/plan/         the plan; 20-data-model.md is the schema authority; 70–81 are
                   Phase R, 82 what comes after v1.0
docs/design/deck/  the design deck; pages drawn here since are in its proposals/
```

A vertical slice is one `web/src/features/<name>/`, one
`server/internal/modules/<name>/`, and one section of `api/openapi.yaml`.

**A series occurrence has no row until it is changed or marked** (R8, data
model D-82, D-83) — verified against `modules/timetable`. Occurrences are
computed for the range a read asks for (`domain.OccurrenceManager.Expand`,
two queries for any number of classes), and nothing materialises them on
read. An occurrence's id is `{seriesId}.{yyyymmdd}`, its scheduled date, and
stays the same whether or not its row exists; a one-off's is its row's uuid,
and an occurrence row's own uuid is never a session id. The write that needs
the row (a per-date change, the first mark) creates it in its own transaction
with `INSERT … ON CONFLICT (series_id, series_date) DO NOTHING`, under the
class row's lock and then the series'. A new reader of sessions goes through
the timetable's loaders, which also leave out a session of an archived class
from its archiving on; it never reads `class_sessions` alone.

**Tests use the public surface.** Every Go test file lives in a `tests/`
directory under its layer as an external package; a test that needs a
private identifier is testing the wrong thing. Database-backed tests carry
the `integration` tag, end-to-end tests the `e2e` tag; `make test-api` runs
unit, integration and end-to-end in that order.

## Authentication and authorization

- **Every operation that requires a bearer token declares `x-permission`** in
  `api/openapi.yaml`, and `httpx.RequirePermission` enforces it on every
  request; the path is not the gate. The server refuses to start when an
  operation declares none, or a key its path's tree does not take
  (`httpx.PermissionRequirements`), and `permissions_test.go` pins the whole
  map in `testdata/permissions.golden`. The catalogue, the pseudo-keys and the
  guards that are not permissions (the subset rule, strict student targets,
  the last admin, sign-in lockout) are in [`docs/plan/70-redesign-overview.md`](Plan-70-Redesign-Overview)
  §4.
- **A temporary password opens two operations.** While `Principal.MustChangePassword`
  is set, `RequirePermission` answers `403 PASSWORD_CHANGE_REQUIRED` to every operation
  that needs a bearer token except one declaring `x-allows-temporary-password: true`,
  which only an operation open to `self` may (`getCurrentUser` and `changePassword`).
  A new operation never declares it. A test that acts as a student made with a
  temporary password changes it first (`loginSettled` in `server/tests`).
- **A permission says what a caller may do; `access.Scope` says whose rows.**
  Repositories take an `access.Scope`, which only `scope.all` widens. Another
  teacher's id answers exactly as a missing one does: 404, or for a reference
  in a body the error an unknown id gets. The teacher workspace's six content
  lists (`listTests`, `listQuestions`, `listQuestionGroups`, `listMedia`,
  `listWordImports`, `listAssignments`) pass
  `httpapi.ScopeFromContext(ctx).Own()`, with their facets, tags and counts,
  so an Admin's list holds what a teacher's would (DG-53). The AI bank
  clean-up's read of the caller's questions (`AIQuestions.Own`, in
  `core/adapters/ai_reads.go`) is a seventh. A read or a
  write by id never calls `Own`.
- **Student targets go through `app.student_like_roles` and nothing else.** No
  query reads `users.role` to decide who is a student, so an Admin with "Take
  tests" turned on is never a student target.
- **The subset rule lives in `access.CanActOn`.** Call it; do not restate it.
- **A new `/teacher/*`, `/app/*` or `/me/*` operation needs an entry in the
  isolation suite** (`server/tests/isolation_cases_test.go`), and its
  `x-resource` names a kind for every uuid it takes; a `/teacher/*` list also
  declares `x-resource-list`. `TestAnotherTeachersIdsAnswerAsMissingOnes`
  fails naming an operation the table lacks, and `resource_contract_test.go`
  a uuid without a kind.
- **The Admin console's operations are under `/admin/*`** and declare an Admin
  key: that tree takes `people.users.manage`, `people.roles.manage`, the
  `system.*` keys, `ai.credits.manage`, `scope.all` and `workspace.admin`, and
  is the only tree that may name a hidden key (`scope.all`,
  `system.api_reference`, `system.data_export`, `system.leads`), which only the
  Admin wildcard holds (`httpx.PermissionRequirements`). The console's web
  routes and their guard are under "Design".
- **A session belongs to the web host it was opened at** (spec §5.8). The web
  is one build on two hosts, the student's (`my.quizzivy.com`) and the staff's
  (`portal.quizzivy.com`), and the API tells them apart by the request's
  `Origin`, read against `STUDENT_APP_URL` and `STAFF_APP_URL`
  (`access.Hosts.AudienceOf`). Each audience has its own refresh cookie, which
  `identity/http/cookie.go` reads and sets and nothing else may; a session's
  audience is stored with it and named in its access token; `RequirePermission`
  refuses a student session under `/teacher` and `/admin` and a staff session
  under `/app`; and `Audience.Admits` decides, each time a session is opened or
  refreshed, whether the account belongs at that host. Any other origin, and no
  `Origin` at all, is `any`: one host for every account, which is what local
  development and most tests are. A new operation that opens a session goes
  through `IssueSession`; a new read or write of the session list filters by
  the request's audience.
- **Everything the contract does not explicitly open requires a bearer token**,
  derived from `api/openapi.yaml`'s `security`. Thirteen operations are open —
  login, Google sign-in, refresh, logout, `POST /join/preview`, the integrity
  beacon `POST /app/attempts/{id}/events`, `GET /public/status`,
  `GET /public/organization`, `GET /public/organization/logo`,
  `POST /auth/set-password/check`, `POST /auth/set-password`, the landing
  site's consultation form, `POST /public/leads`, and Resend's webhook,
  `POST /public/email-events` (R7) — and the list is pinned by
  `theOpenThirteen` in `core/router/tests/auth_middleware_test.go`, so a
  fourteenth takes an argument. The webhook's credential is the Svix
  signature over the body as it arrived, keyed with `RESEND_WEBHOOK_SECRET`:
  it answers `204` or `401`, both empty, whatever the delivery says, `501`
  without the secret, and is limited to 120 a minute per address before the
  signature is checked.
- **The landing site is not a web host** (spec §5.9). `quizzivy.com` is a
  build of its own (`web/dist-landing`, from `web/src/features/landing`) with
  no sign-in and no session. It asks the API for nothing when it opens, and
  its two calls, `POST /public/leads` and `GET /public/status`, carry no
  credentials. The API admits its origin (`LANDING_URL`, one origin in
  production, a list only for the length of a test) to those two
  operations and no other (`router.LandingOperations`), never with
  credentials, and refuses to start when such an origin is in
  `CORS_ALLOWED_ORIGINS` or is a web host. A new call from the landing site
  is a new entry in that list and a line in its leak review. Its code imports
  nothing of the app's entry (stores, the API client, the app's strings, the
  router), which `web/tests/integration/landing-bundle.test.ts` holds, with
  the Landing's first load under 200 KB.

## `pnpm typecheck`, never `tsc --noEmit`

`web/tsconfig.json` is a solution file: `"files": []` plus project references.
Plain `tsc --noEmit` follows neither, so it checks **zero files and exits 0** --
it will happily "pass" on a file containing `const n: number = "a string"`.

Use `pnpm typecheck` (`tsc -b --noEmit`), which is what CI runs. This cost real
time once: a type-level contract assertion was silently never evaluated.

## Two things about the middleware chain

- **`oapi-codegen` applies the middleware slice in reverse**: the LAST entry
  wraps outermost and therefore runs FIRST. `router.New` passes the list through
  `inExecutionOrder`, so what is written top-to-bottom is what a request
  actually travels. Add new middleware to that list in the position you want it
  to RUN. `TestAuthenticationIsDecidedBeforeValidation` (`validate_test.go`) and
  `TestBodyLimitPrecedesJSONValidation` (`hardening_test.go`) pin the direction.
- **Two rate limiters run at two places in that list.** `httpx.RateLimit` runs
  first, before authentication, over `RateLimits()`: buckets keyed by the
  client address or by a field of the body, for every open operation and the
  in-app join. `httpx.PrincipalRateLimit` runs directly after
  `RequirePermission` and before the body limit, over `PrincipalRateLimits()`:
  one `perActor` bucket per entry, keyed by `ratelimit.PrincipalKey`, the
  resolved principal's user id. A limit "per user" or "per actor" goes in the
  second registry, and so does every authenticated operation that mints a
  credential, so staff behind one address do not share a budget. An anonymous
  or forbidden caller of such an operation is answered 401 or 403 and spends
  none. An entry there for an open operation stops the server at start-up
  (`httpx.AssertPrincipalRoutesGated`): no principal exists on one. `/docs` and
  `/docs/openapi.json` are served beside the list and stay per address
  (`ServiceRateLimits()`).
  `TestRateLimitsRunBeforeAuthenticationAndThePermissionGate`
  (`permissions_test.go`) and
  `TestThePrincipalLimiterRunsAfterTheGateAndBeforeTheBody`
  (`principal_limits_test.go`) pin the two positions.
- **The maintenance gate is outside that list.** `httpx.Maintenance` wraps the
  mux inside CORS, `CORS(Maintenance(mux))`, so it runs before rate limiting and
  authentication: during a window every route answers `503 MAINTENANCE`, an
  expired token included, and only `GET`/`HEAD` `/livez`, `/healthz` and
  `/public/status` pass. It runs only when the path matches a route under some
  method (`routedOnly` in `router.go`): a path no route serves gets the
  envelope's `404 NOT_FOUND` without a read of the window snapshot, so scanners
  cannot make it read the database. Inside the gate, `servedMethodOnly` answers a
  known path under a method it does not serve with `405 METHOD_NOT_ALLOWED` and
  `Allow`, and serves `HEAD` on an open `GET` as that `GET` without a body;
  `HEAD` on a `GET` that needs a token is the same 405.
  `maintenance_gate_test.go` pins its position and `unrouted_test.go` these
  answers.
- **The contract is enforced at runtime, once, in `httpx.ValidateRequests`.**
  Do not hand-write `required` / length / format checks in a handler; put the
  constraint in `api/openapi.yaml` and it is enforced everywhere. Handlers still
  own rules the schema cannot express — "the current password must be correct"
  is not a schema constraint.

## The API contract

`api/openapi.yaml` is hand-authored; everything else generates from it.
`oapi-codegen` → Go server interfaces. `openapi-typescript` → TS types. MSW
fixtures are validated against it with `ajv` so mocks cannot drift.

Zod schemas stay hand-written for form input, each carrying a type-level
`Expect<Equal<…>>` assertion against the generated request type. Drift fails
`tsc`, not review.

Adding an endpoint means: a PR in `Quizzivy/sdk` that edits `openapi.yaml`,
with the `Quizzivy/api` PR that implements it open and green on that contract;
after the sdk merge, api pins the version it published in `api/sdk-version`
and runs `make gen`, and web runs `make sdk VERSION=…`; each commits the
result. The READMEs of sdk, api and web describe each step.

## Local development

In `Quizzivy/api` for the database, the API and the worker:

```
docker compose up -d     postgres:18 + minio
make migrate             goose up, as quizzivy_migrate
make seed
make gen                 regenerate from the pinned contract (api/sdk-version)
make dev                 api on :8080, plus the worker when imports are configured
```

and in `Quizzivy/web` for the app: `make dev-web`, on :5173 against the API on
:8080.

Use `localhost` for both, never a `127.0.0.1`/`localhost` split — that is
cross-site and hides the cookie behaviour described in
[`docs/plan/00-overview.md`](Plan-00-Overview) §4.1. The same holds for the two web hosts: to run
them locally, or in a test, use two ports of `localhost`, never `my.localhost`
and `portal.localhost`, which are other sites than `localhost` (spec §5.8; the
web's E2E serves one build on 4173, 4174 and 4175).

Seven local-dev facts worth not rediscovering:

- **The `postgres:18` image changed its data layout.** The volume mounts at
  `/var/lib/postgresql`, and the image puts data in a version subdirectory
  beneath it. Mounting at `/var/lib/postgresql/data` — correct for 17 and
  earlier — makes the container refuse to start.
- **Roles are created by `docker/initdb/`, not by a migration.** `CREATE ROLE`
  needs superuser and `quizzivy_migrate` deliberately is not one. `pg_trgm` and
  `unaccent` are *trusted* extensions, so the migrate role can install them
  itself — verified. A volume made before R5 has no `quizzivy_maintenance`, and
  migration 00139 fails for want of it: run
  `docker compose exec -T -e PGUSER=postgres db /provision/provision-db.sh`
  once (`scripts/provision-db.sh`, idempotent).
- **The API refuses to start without `JOIN_CODE_KEY`** in `.env`: standard
  base64 of exactly 32 random bytes, generated with `openssl rand -base64 32`.
  A code sealed under a key the server no longer holds can be neither read nor
  redeemed. `JOIN_CODE_KEY_PREVIOUS` is set only while rotating
  ([`docs/setup/operations.md`](Setup-Operations)).
- **`make test-api`'s end-to-end tier needs MinIO** (`make up`): the isolation
  suite uploads real images, audio and Word sources, through the compose
  endpoint and buckets unless `S3_*` and `IMPORT_S3_BUCKET` say otherwise.
- **`NOTIFY_EMAIL_EVENTS` turns notification emails off by event** (R7):
  unset or empty, every one is sent; `none` sends none; a comma list sends only
  the events it names, whatever each recipient's switches say. The names are
  `attempt.flagged`, `assignment.extended`, `assignment.due_soon`,
  `assignment.closing`, `result.ready`, `content.shared`,
  `class.teacher_changed`, `attempt.submitted`, `message.received`,
  `summary.weekly`, `ai.allowance_warning`, `ai.credit_request` and
  `ai.credit_request.decided` (`.env.example`). The API and the worker each log
  the set at start-up.
  `RESEND_WEBHOOK_SECRET` (the webhook's signing secret) is read by the API
  only; without it bounces and complaints are not received.
- **Without Resend, email lands in a directory.** Without
  `RESEND_API_KEY` and `EMAIL_FROM` (production refuses to start without
  them, and without the web hosts' `STUDENT_APP_URL` and `STAFF_APP_URL`,
  which the links are built from), every message, a set-password
  link included, is a JSON file under `EMAIL_SINK_DIR` (default
  `tmp/email-sink`, relative to the process: `server/tmp/email-sink` under
  `make dev`). Without `SECRETS_KEY` a message that carries a secret cannot be
  queued at all.
- **The import worker runs more than Word imports.** `cmd/import-worker` drains
  Word imports, then user imports, then data exports, and sends the email
  outbox as the API does. Without `IMPORT_PROCESSING_ENABLED` user imports and
  the data export answer `501`; `make dev` sets it, and starts the worker, when
  `IMPORT_S3_BUCKET` is set.

**Volume and the perf job** (R9, T-R9.10, T-R9.11). `make seed-volume` loads
`seed/volume/volume.sql`, a centre after about three years (400 students, 900
assignments, 24,000 attempts and about a million attempt events), into a
freshly migrated local database of its own that holds nothing else
([`seed/README.md`](Code-Seed), "The volume seed"). `make seed` never loads it. The target
refuses a `MIGRATE_DSN` whose host is not `localhost`, `127.0.0.1`, `::1` or a
CI service (`postgres`, `db`), and any host when `QUIZZIVY_MANAGED=1`. The
nightly perf job, `.github/workflows/perf.yml` in `Quizzivy/api` (also run on
demand), sets up Postgres 18 as the `ci.yml` server job does, provisions and
migrates the database, loads the volume seed, and runs
`go test -tags perf ./tests/...` in `server/` against it, measuring the p95
budgets of [`docs/plan/50-nfr-registry.md`](Plan-50-NFR-Registry) (NFR-E04). It never touches
production.

Three database roles: `quizzivy_migrate` owns the schema and runs goose;
`quizzivy_app` is what the API connects as and owns nothing;
`quizzivy_maintenance` is what `cmd/maintenance` connects as, with the column
grants of migration 00139, and is never set on the API.

## Migrations

- goose, SQL, forward-only, **one concern per file**, sequential zero-padded
  names (`00016_create_test_versions.sql`).
- Every file has a `-- +goose Down` that actually works. CI runs up/down/up.
- Every task that touches the DB names its migration file in the PR.
- `CREATE INDEX CONCURRENTLY` cannot run in a transaction — mark those files
  `-- +goose NO TRANSACTION`. It is only needed once a table has rows, so none
  of `00001`–`00022` uses it.
- Expand-contract for anything breaking; never in one migration.
- The inventory and the reasoning behind every constraint and index are in
  [`docs/plan/20-data-model.md`](Plan-20-Data-Model). Read the deviation register in §12 before
  changing a table — every deviation it lists from the spec sketch is
  deliberate.

## Tests

`web/tests/` sits beside `web/src/`, split by cost: `units/` (fast, no build, no
browser), `integration/` (several real layers at once), `e2e/` (Playwright
against a production build), `support/` (harness, not tests). [`web/tests/README.md`](Code-Web-Tests)
has the placement rule. `@/` is `src/`, `@tests/` is `tests/`.

Go tests stay beside the code they cover, as is idiomatic.

**A database test that commits rows owns their removal, and must not disturb
anyone else's.** Most integration tests commit through a pool and delete their
rows in `t.Cleanup`; a few roll back one transaction, the better choice when a
test needs only one (a race, or a start against a schedule, needs two and has
to commit). A test that commits:

- registers `t.Cleanup` before its first insert, gives each cleanup statement
  only the arguments it uses (pgx refuses one with unused ones), and fails the
  test on a cleanup error rather than dropping it (`_, _ =` leaked a whole run's
  fixtures once);
- keeps its rows out of global views while they exist: packages run
  concurrently, and a row started in the future sorts first in every
  "recent" list another test reads.

Verify on a database created for the purpose, as CI does, not on the dev
database.

**One E2E suite talks to a real API: `*.live.spec.ts`, the `live` Playwright
project, run with `pnpm e2e:live`.** Everything else is stubbed on purpose --
those tests are about what the browser does, and the server's behaviour is
covered by Go tests against a real Postgres. The live suite exists for claims
that are about the two halves meeting: E2E 1a uploads a real mp3 so §11.1's
sniff, size check and duration probe run rather than being mocked. Adding a case
there needs a reason of that kind; the default is `pnpm e2e`. A live spec that
waits on real time (E2E 5's one-minute deadline) is in the `slow` project
instead, `pnpm e2e:slow`, which the Slow tail workflow runs nightly and by hand, and no
pull request waits for ([`docs/ci.md`](Setup-Web-CI) in web).

It needs `make up`, `make migrate`, `make seed`, and the API on :8080 with
`http://localhost:4173` in `CORS_ALLOWED_ORIGINS`. Kill any leftover `vite
preview` before re-running: `reuseExistingServer` is on outside CI, so
Playwright reuses it and serves the build that server started with -- which
looks exactly like your fix not working.

**Four suites guard the whole product, and none is told about a new page by itself** (R11). A new
route, limit or open operation gets its line in the one it belongs to, in the same PR:

- `a11y.spec.ts` and `a11y.live.spec.ts` scan the pages with axe (WCAG 2.2 A and AA, both themes)
  and fail on any finding; `keyboard.spec.ts` goes through the main journeys without a pointer.
- `web/bundle-budgets.json` holds what each route may download, and `bundle-budget.test.ts` builds
  the app and checks it. Raising a budget is a decision of its own, not part of a feature.
- `ratelimit_walk_test.go` drives every limit past each of its windows. It reads the two registries,
  so a new limit is covered by being there.
- `testdata/public_responses.golden` lists every status, header and field of the open operations. A
  line added there is the leak review, and is argued in the PR.

## CI

Each repository has its own: [`docs/setup/ci.md`](Setup-CI) in api, [`docs/ci.md`](Setup-Web-CI) in web,
the README in sdk, and [`docs/wiki.md`](About-the-Wiki) here. The planner below is api's and
web's. What to keep in mind while working:

- **A job is skipped only when the same files passed it and have not failed
  it since.** `scripts/ci/plan.mjs` names the set of files each job reads and
  hashes it; a job records its outcome for that hash, and Plan skips the job
  while the newest record is a pass. So a change to a README normally runs no
  code job.
- **Each job checks out only its set.** A test that reads a file outside its
  own tree needs that path in the set's `include`, in the same PR. Data the
  API and the web both check (the join-code format, the audit sentences) comes
  from `@quizzivy/sdk`, never from the other repository. Never make a test
  skip when a file is missing.
- **"Re-run all jobs" runs everything**, and so does a push to `main`. Use the
  first when a skipped job should be run again.
- **The required check is CI result**, not the individual jobs, and only a
  pull request's run reports it. A new job goes in `JOBS` and in that job's
  `needs`, or Plan's own test fails.

## Git workflow

Gitflow, in each repository. `main` is released only and tagged; `develop` is
integration. A release ships sdk first, then api, then web (each repository's
[`CONTRIBUTING.md`](Contributing)).

- One task from a phase file = one branch = one PR: `feature/t-<phase>-<n>-<slug>`
  off `develop`.
- Phase R's tasks were `T-R<k>.<n>` on `feature/t-r<k>-<nn>-<slug>`, off the
  release's integration branch `work/redesign-r<k>`, which was cut from `develop`
  and merged back `--no-ff` when the release was complete. The tasks after v1.0
  are `T-V11.<n>`, `T-V12.<n>`, `T-OPS.<n>` and `T-DEC.<n>`, each an issue on the
  board ([`docs/plan/82-after-v1.md`](Plan-82-After-V1)). D4 ran the same way
  under its own names: `T-D4.<n>` on `feature/t-d4-<nn>-<slug>`, off
  `work/deck-d4`. E1 (the escalation release of 2026-10-14) did too:
  `T-E1.<n>` on `feature/t-e1-<nn>-<slug>`, off `work/escalation-e1`.
- A release is `release/<version>` → `main` → back-merge to `develop`. Merging to
  `main` deploys to production.
- `hotfix/<slug>` off `main`, merged to both.
- Never commit directly to `main`, `develop` or a `work/**` branch. The branch
  rules refuse it: a change reaches them by pull request, merged with a merge
  commit, and `develop` and `work/**` also need **CI result** to pass
  ([`docs/setup/ci.md`](Setup-CI), "Branch rules").

Tasks are issues on the org's GitHub Project; the sync that keeps it current is
here (`scripts/ci/project-sync.mjs`). A pull request names its issue in a line `Task: #N` (or `Part of: #N`),
and progress is reported with `status:` and `next:` labels on the issue.

**A behavioural change never rides along in a formatting sweep.** A commit that
reformats or restrips comments across many files must contain nothing else — the
diff a reviewer opens is thousands of lines, and a real change inside it is
invisible however carefully the commit message names it. Put it in its own
commit on the same branch, so the diff for it is the size of the change.

## Design

Build the UI from the deck in `docs/design/deck/`, and follow spec §12, which
records the rules drawn from it. Read a page's script, not only its markup: the
option sets, labels, defaults and breakpoints live there. The prototype chrome
never ships (the screen-switcher pills, demo accounts, "Try" hints, the canvas
theme buttons, the "Coming next" screen). Where the deck and a decision
disagree, [`docs/design/gaps.md`](Design-Gaps) says which wins and what to build meanwhile.

Colours come from CSS variables / Tailwind tokens, never hard-coded. The deck's
palette is a teal-grey neutral scale, a charcoal primary, the lime brand accent
(`--accent-c`, with soft and ink tones) for progress, counts and current
states, and semantic success, warning, danger and info tones. Every page has a
dark theme: components read tokens and never branch on the theme. The
exceptions to "no hard-coded colour" are provider marks that identify the
provider: `GoogleMark` on a button that hands the user to Google, and the
deck's Google G that marks a Google sign-in in the admin Users table. Do not
add another without the same argument.

`tests/units/styles/no-raw-colours.test.ts` refuses a Tailwind palette class,
or a literal hex, `rgb()`/`rgba()` or `oklch()` colour, in every `.ts`/`.tsx`
file under `src/` except `GoogleMark.tsx`; the literal values behind the tokens
live in `src/index.css`, which it does not scan.

No rounded box carries a border on one side only (the owner, 2026-11-12): no
card, panel, callout or quote with rounded corners and an accent edge along its
top or its side, in the app or in an email. It is the stock look of generated
UI. Set such a box apart by space, by a quieter ground (`--muted`, `--hover`)
or by a hairline all the way round. The rule is about boxes, not about lines
that mark a state: the lime line on the grading queue's active row and the line
under the selected tab are the deck's and stay.

Every control has a visible `:focus-visible` ring, although the deck draws none.
Its colour is `--focus`, which `tokens.test.ts` holds at 3:1 or more on `--bg`,
`--card`, `--sidebar` and `--muted` in both themes.
A control paused with `aria-disabled` stays focusable and fades its colours, never
the element's opacity, which halves its focus outline. `Button` and `Switch` draw
that look for every variant, so a caller sets `aria-disabled` and adds no fade of
its own; under forced colours a paused control takes `GrayText`.
Continuous motion (the marquee on overflowing titles, the live dot) pauses on
hover and focus and is static under `prefers-reduced-motion`.

Integrity UI follows the deck (decided 2026-09-26). On the student side: the
red timer in the last five minutes, and "Your teacher has been told" once a
student is past the allowance under `flag` or `auto_submit`; a `warn` policy
never names the teacher. Since R4 (T-R4.46) the teacher's roster shows the
flags and "Flagged". The teacher judges; the app reports —
the product never concludes that a student cheated.

The student app lives in `StudentLayout`, at the root of the student host
(`/`, `/classes`, `/assignments/:id`, `/settings`; spec §5.8), whose one outlet
stays mounted at every width, so forms survive resizing. A link to a student
page is written without a prefix, and code that needs the student host's origin
(a join link) takes it from `studentOrigin()`, never from `window.location`. The shell branches at 768px in code
(`useMediaQuery("(min-width: 768px)")` and `min-[768px]:`, never `md:`): the
destinations sit in the top bar from 768 and in a bottom tab bar below it. A
detail route declares `handle.detail`: below 768 the header swaps the logo for
a back arrow and the title and the tab bar hides, and from 768 Intro and
Result draw their own back link. Each page is one centred column with its own
maximum width: Home and Classes 960px, Test intro 720px, Result 820px,
Settings 760px. A new threshold inside a page that is not the shell's 768 is a
container query on the container named `student`, which the roots of both
student layouts declare; nothing queries it yet. The thresholds that exist
beside 768 are not on it: `min-[360px]:` on the Test intro's facts strip,
`engine-lg:` (1024px, where the 44px floor ends) on the engine's blanks, answer
field and sheet squares and on the audio player's seek track, and the
load-error card's own container, `load-error`. `engine-lg:` is `lg:` except
inside a teacher's preview frame narrower than 1024px (`data-engine-narrow`),
where it does not apply, so a phone frame on a wide window draws the phone's
sizes. `.student-surface`, on the
shell's `<main>`, on `FocusLayout` and on the engine's preview, puts a 44px
floor on buttons below 1024px, or in such a frame; a control the deck draws
smaller opts out in its own classes. `DeckDialog`
(`components/shared/`) is the frame of the student's dialogs; the "You left
the test" alert (`StrikeDialog`, 420px) and the question sheet draw their own
on the dialog primitive.

The teacher console lives in `TeacherLayout` (`layouts/shell/`), which reads the
leaf route's `handle` (`TeacherHandle`: the whole breadcrumb trail, the content's
maximum width, a collapsed start) and keeps one outlet mounted at every width.
From 768px the sidebar is in the page's flow, 248px expanded or 60px collapsed,
as the user last chose (`quizzivy.sidebar`); it never collapses by itself.
Below 768 it is a drawer that closes on every navigation. That 768 is the
shell's only viewport breakpoint: a teacher page lays itself out by the width
of `<main>`'s content (`useContentWidthAtLeast`, `useContentBand`), so
collapsing the sidebar can move a page into its next layout. A unit test of a
page in the shell calls `contentWidth(px)` (`tests/support/contentWidth.ts`)
first, because jsdom measures 0.

The Admin console lives in `AdminLayout` on the same shell: `ConsoleShell`
(`layouts/shell/`) is the frame both layouts render, each with its own
destinations (`teacherNav.ts`, `adminNav.ts`) and top-bar end. Its routes are
under `/admin`, behind `AdminWorkspace` and then `RequirePermission`
(`app/guards/`), and each declares `handle.crumb` and `permission`, the
`x-permission` of the operation its page opens with, and never a width: every
Admin page renders in the teacher's page frame (DG-205, `page-frame.test.ts`); the guard answers the 403 page to a user who
lacks it, and `adminNavFor` leaves such a destination out of the sidebar.
`tests/units/contract/admin-nav.test.ts` holds the table to the contract. An
`/admin/...` path that is not one of the console's (`consolePath` in
`app/adminPaths.ts`) is a teacher address from before R4 and redirects. A
console address for a user without the workspace answers the 403 page, except
`/admin` and `/admin/classes` (`hasTeacherTwin`), which are teacher pages too
and redirect.

The take-test engine runs in `FocusLayout` and asks every width question through
`useEngineWidthAtLeast` (`take-test/width.ts`): the window's width there, and the
frame's measured width in a teacher's preview (`EngineWidthContext`). It branches
at the shell's 768px. From 768, a question whose group has shared content (a
material or a recording) splits into the stimulus pane and the question pane; the
question pane is on `--sidebar` with a column at most 600px wide beside shared
content, and on `--bg` at most 720px alone or on a phone. Below 768 the shared
content is a drawer from the left over the question, `min(88%, 420px)` wide, opened
from a handle at the screen's edge or by a swipe; closed, it stays mounted and
`inert`, so the place in the passage and a playing recording survive. A shared
recording's card stands at its audio node in the stimulus pane (the drawer below
768), never in the question pane. Above every question the column states its
section's title and instructions (`sectionHead`; nothing on a paper of one section
with no instructions). The sections rail, a 236px `<aside>` before the panes, shows
from 900px on a question with no shared content and from 1180px on one with it, so
from 900 to 1179 it comes and goes between questions; the footer is then Previous,
the key hint and Next. Everywhere else the footer's middle is the grid button,
which opens the question sheet, a bottom sheet below 768 and a 560px card from it;
its label takes the short form beside shared content from 768 and below 420.
There is no strip of numbered squares, no navigator column and no width
preference. Two or more consecutive single-choice members bound to gaps of one
material, none with an image or audio of its own, are one stop (`paperStops`,
`ClozeBody`): Previous, Next and the arrows step over the run, and its squares stay
one per question, tied within a row. The timer draws each digit in a cell one zero
wide, because Be Vietnam Pro has no tabular figures. Unit tests of a phone board
pin `viewport("phone")`, and a test of the rail's thresholds passes the width as a
number (`tests/support/viewport.ts`); jsdom answers "wide" by default.

A paper's questions are dealt inside their section: `DealManager.Present`
keeps section order and shuffles within each, so the rail and the sheet can head
each part. A single-section paper deals exactly as it did before sections
reached the payload.

## Language

Vietnamese first. Write the `vi` string, then `en`. No English-only
user-facing text ever reaches a commit. Code, comments, commit messages,
and docs are English. The deck is English except the Landing and Splash
pages: its English is the `en` string, and the `vi` string is ours to write.

Design for longer Vietnamese strings; avoid fixed-width labels.

The web's strings are split by surface, `web/src/lib/i18n/locales/{vi,en}/{common,auth,student,teacher,admin}.json`
(T-R11.12a), and the landing site has two files of its own, `web/src/features/landing/locales/{vi,en}.json`:
a new key goes in the file of the route tree that renders it, and in `common` when the
entry chunk or two audiences render it (a student's screen and a teacher's, say). A key only the
teacher and the Admin console render goes in `teacher`. `tests/integration/i18n-surfaces.test.ts`
names the file a misplaced key belongs in.

## Per-PR checklist

- [ ] TypeScript strict passes; no `any` without a comment
- [ ] Lint clean
- [ ] Loading / error / empty states present
- [ ] Keyboard-operable; visible focus
- [ ] All strings via `t()`, keys in both `vi` and `en`
- [ ] Tests added or updated at the right level (spec §14)
- [ ] Each new test names the single production change that makes it fail and
      the existing test it is not a copy of; a Playwright test names the claim
      only a browser, or only a real server, can prove
- [ ] DDL reviewed against spec §13, [`docs/plan/20-data-model.md`](Plan-20-Data-Model), and the
      `postgres-best-practices` skill; migration file named
- [ ] New public (unauthenticated) endpoint: rate-limited **and** leak-reviewed
      in this PR (§6.5)
- [ ] `make gen` run and generated files committed if the contract changed
- [ ] `.env.example` updated if config changed
- [ ] New dependencies listed with reasons
- [ ] Screens compared with the deck at 360, 768, 1024, 1280 and 1440, light
      and dark, in the browser — not from code
- [ ] Every new or changed operation that requires the bearer token declares
      `x-permission` (an open one declares none), and a `/teacher/*`,
      `/app/*` or `/me/*` one has its isolation-suite entry

## High-risk areas — extra care

`features/take-test/`, `features/integrity/`, `features/media/`,
`web/src/features/ai/`, `server/internal/modules/access/`,
`server/internal/modules/ai/`, and anything touching `attempts`,
`test_versions`, `users.role_id` or an owner column (`owner_id` on tests,
questions, question groups and media assets; `classes.teacher_id`;
`users.created_by`). Run the relevant unit tests before and after every change
to these. Do not refactor them opportunistically while doing something else.

**The AI assistant** reads student answers, holds a paid key and meters money.
An operation reserves its feature's ceiling before the provider is called and
ends the reservation with `Finish`, the one place on the call path that settles
or releases. An operation of several calls, the bank clean-up, reserves once,
sums what its calls were billed (`command.Tally`) and ends with one `Finish`.
Only `Reserve`, `Settle`, `Release` and the stale-reservation sweep touch
`used_credits` and `reserved_credits`, and the pool and each teacher's
allowance are two constraints the database enforces. Prompts live in
`modules/ai/domain/prompts/`. Only `core` imports `platform/anthropic`, and the
module's domain and application layers import no platform package. Run the five
canaries and `make test-api-integration` on a task's branch point and its last
commit, and put both runs in the pull request. A task never needs the key to
pass CI: every suite covers the nil adapter's 501 and the web's hidden entry
points, and the live smoke runs on the builder's machine with the key in `.env`.

**Access and ownership.** A write that ends someone's access revokes their
refresh families, bumps `session_epoch` and calls `Principals.Forget` in one
command ([`docs/plan/70-redesign-overview.md`](Plan-70-Redesign-Overview) §4.2). Every insert names its
owner itself, a test fixture and a seed too: the `BEFORE INSERT` fill triggers
went with 00106 (T-R3.2), and an insert that omits an owner fails with `23502`.
A user write sets `role_id`; the legacy `role` column went with 00105. The
`users_last_admin` trigger refuses any change that leaves no active Admin.

**Soft delete and the reference check are two tables, so the lock must be taken
on both sides.** `SoftDelete` locks the row it is deleting and then counts
references in another table — and a `FOR UPDATE` on one table does not block an
`INSERT` into a different one, so on its own that only orders concurrent
deletes. The foreign key does not help either: `ON DELETE RESTRICT` fires on a
real `DELETE`, not a soft one.

Anything inserting into `app.test_section_questions`, `app.test_section_units`
or `app.question_set_items` must call `questions.LockForDraftUse` first, so both
operations contend on the same row.
`TestLockForDraftUseSerialisesAgainstDelete` drives both halves concurrently and
fails within two attempts without it.

**A draft only references questions its test's owner owns** (R2's invariant,
T-R2.12a; R7 keeps it under sharing). When anyone who is not the test's owner,
an Admin included, creates a question in a shared test, adds one from their
own bank or copies one in, the result lands in the owner's bank with
`created_by` recording the actor (`forTestId`, `copyQuestionsForTest`). So the
owner can always manage every question in their drafts, and `LockForDraftUse`
stays sufficient. Do not add a path that puts another teacher's question into
a draft.

**Copy-on-write is decided per edit, under the question's lock** (T-R7.6). A
non-owner's edit of a bank question in a test or set they can edit
(`editTestQuestion`, `updateQuestion?setId=`) goes through
`questions/repositories.WriteInContext`, and `ContextUse`, which counts the
question's other drafts and sets, runs after `LockForDraftUse` in the same
transaction. When anything else references the question the edit forks it: the
fork belongs to the question's owner, is created by the editor, and only the
edited test or set is re-pointed. The owner's own edits never fork. Without
the lock, an edit grant on test A silently changes test B, which was never
shared; `TestAnEditDecidesItsForkUnderTheQuestionsLock` fails on its first
attempt without it.

The same applies to `app.media_assets`: anything inserting into
`app.test_version_questions` must call `media.LockForVersionUse` first, or a
publish can freeze a reference to an asset a concurrent delete is removing.
`TestLockForVersionUseSerialisesAgainstDelete` covers it. Since R10 it applies as
well to anything that puts a media reference on a word (`app.words.audio_asset_id`)
or a lesson (`app.course_lessons.media_asset_id`, and
`app.course_lesson_media_references`, the files its text names);
`TestAWordOrALessonAndADeleteOfItsFileSerialise` drives both, as `word` and `lesson`.

**A start asks the lesson gate only for a course's test lesson** (R10).
`StartOrResume` reads `course_lesson_id` from the assignment; when it is set and no
attempt is live, it asks the courses module through `ports.LessonGate` and answers
`409 LESSON_LOCKED` when the lesson is not open to the student. An assignment
without a course never reaches the gate, and a live attempt resumes whatever the
gate would say. With no gate wired, a lesson's test is locked, never open. R-14 in
[`docs/plan/30-risks.md`](Plan-30-Risks) says why.

Five tests are canaries. If one starts failing, something load-bearing broke —
fix the cause, never the test:

- `server/internal/modules/tests/application/tests/publish_snapshot_test.go` —
  editing a bank question after publish must not change the published version.
  Without this, versioning is decorative.
- `web/tests/units/media/audio-player.test.tsx` — `.play()` must be called in
  the same synchronous tick as the click. Any `await` before it breaks iOS
  Safari silently.
- `TestTheSameClientSeqFromTwoSessionsBothPersist` in
  `server/internal/modules/attempts/application/tests/events_test.go` — the same
  `client_seq` from two `session_id`s must both persist. This is what stops a
  resumed attempt's timeline vanishing.
- `web/tests/units/api/client.refresh.test.ts` — five concurrent 401s must issue
  exactly one refresh.
- `web/tests/integration/router-chunks.test.ts` — the teacher tree and the Admin
  console must stay out of the entry chunk, and the console out of every student
  and teacher page's chunk. It runs a real build; reading the router and trusting `lazy`
  would not catch the regression that actually happens.

[`docs/plan/30-risks.md`](Plan-30-Risks) explains what each one is guarding.

**A debounced autosave owes the user two flushes it will not do by itself.**
`useAutosave` holds an edit for 1.5s. Unmounting has to save what is pending --
in the builder, "type, then click the next question" swaps the editor inside
that window, and clearing the timer loses the edit silently while the indicator
still reports the previous save. Publishing has to flush every autosave on the
screen first, because a version snapshots what is SAVED. Both were real bugs
that shipped past every unit test and were caught by E2E 1a; `builder/
autosave-unmount.test.tsx` pins the first.

## Agent team

Multi-agent work runs as the team in [`docs/team/README.md`](Team-Agent-Team): the primary session is the
Tech Lead, and the five specialists are defined in `.claude/agents/`, each pinned to its
model. [`docs/team/ledger.md`](Team-Ledger) is the team's checkpoint: read it after an interruption. The
team adds no rule; this file still governs.

## When you are unsure

Ask one precise question. Do not guess on §5 (auth), §6 (join codes),
§10 (integrity), §11 (audio), or §13 (data model). Guessing in these
areas is more expensive than waiting for an answer.

Check [`docs/plan/40-open-items.md`](Plan-40-Open-Items) first — the question may already be there with
a stated default, in which case build the default and move on.

## Keeping documents current

When a decision changes, edit the spec section and record the change in the
spec's changelog (§18), then correct the affected plan file. A plan that
disagrees with what was built is worse than no plan. The spec, this file and the
plan change in the release that changes the behaviour, never batched at the end:
v1.0's reading of all of them against the code (T-R11.14) found what each release
had left behind, and is not a habit to rely on.

**The spec's version is numbered at release, not per PR.** On an integration
branch (`develop`, `work/**`) a task PR never edits the version line. It adds its
bullets under the one heading at the top of the changelog,
`**Changes pending (R<k>, v<version>)**` (R5's was `(R5, v0.12.0)`), each
bullet starting with its task id (`T-R5.15 §15 …`). The release PR sets the version line to the next free number
and renames the heading `**Changes since v0.NNN**`, where NNN is the version the
release replaces. A hotfix off `main` numbers
itself, because it is its own release, and its back-merge carries the number
down. Migration numbers and the `D-nn` ids of [`docs/plan/20-data-model.md`](Plan-20-Data-Model) are
permanent ids, not a version, and keep the rule in [`docs/team/README.md`](Team-Agent-Team).

The wiki is generated from these documents and those of sdk, api and web
([`docs/wiki.md`](About-the-Wiki)). Edit the file in its repository, never a wiki page.


---
<sub>Generated from [`AGENTS.md`](https://github.com/Quizzivy/docs/blob/develop/AGENTS.md) in Quizzivy/docs. Edit that file in its repository; changes made on this page are overwritten.</sub>
<!-- generated by scripts/wiki/build.py; edit the source file in the repository -->
