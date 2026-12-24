# Quizzivy

> **About this wiki.** Generated from the documentation in [docs](https://github.com/Quizzivy/docs), [sdk](https://github.com/Quizzivy/sdk), [api](https://github.com/Quizzivy/api) and [web](https://github.com/Quizzivy/web) on every push to `develop` here and once a day. Edit the files there; changes made on a wiki page are overwritten.

Web app for a private English-teaching centre. Teachers build tests, assign them,
watch attempts, grade the open answers and read the results, with word lists,
courses, a timetable and messages beside them. Students join a class with a code
and take its tests. An Admin runs the centre.

| Address | What it is |
|---|---|
| [`quizzivy.com`](https://quizzivy.com) | the landing site: what Quizzivy is, a request for a call back, the privacy notice, the service's status |
| [`my.quizzivy.com`](https://my.quizzivy.com) | the students' app, and where a class code or link leads |
| [`portal.quizzivy.com`](https://portal.quizzivy.com) | the staff's: the teacher's workspace and the Admin console |
| `api.quizzivy.com` | the API behind the three |

Product language is Vietnamese. Code, comments and docs are English.

This repository holds what the code repositories share: the spec, the plan, the
standing rules and the agent team's records. It publishes the
[wiki](https://github.com/Quizzivy/docs/wiki), which also carries the
documentation of the code repositories.

| Repository | What it holds |
|---|---|
| [`Quizzivy/sdk`](https://github.com/Quizzivy/sdk) | the API contract (`api/openapi.yaml`) and `@quizzivy/sdk` built from it. **A contract change starts there.** |
| [`Quizzivy/api`](https://github.com/Quizzivy/api) | the Go server, the migrations, the seed, the worker images; setup and operations in `docs/setup/` |
| [`Quizzivy/web`](https://github.com/Quizzivy/web) | the React app, the landing site and the design deck (`docs/design/`) |
| `Quizzivy/docs` (this one) | spec, plan, standing rules, the wiki, the project sync |
| [`Quizzivy/infra`](https://github.com/Quizzivy/infra) | the VPS: Compose, Caddy, deploy scripts |

Until the end of October 2026 everything lived in one repository,
`SekiroKenjii/Quizzivy`, which stays readable as an archive. Each new repository
kept the history of its files (D-082). A path written in these documents, such
as `server/internal/...` or `web/src/...`, is the same path in the repository
that now holds it; the wiki links each one there.

## Documents, in order of authority

| | |
|---|---|
| [`docs/quizzivy-spec-v0.3.md`](Spec-v0-3) | Product and engineering spec. Source of truth. |
| [`docs/plan/`](Plan-00-Overview) | Implementation plan derived from it. Start at [`00-overview.md`](Plan-00-Overview); what comes after v1.0 is [`82-after-v1.md`](Plan-82-After-V1). |
| [`api/openapi.yaml`](https://github.com/Quizzivy/sdk/blob/develop/api/openapi.yaml) | The API contract, in `Quizzivy/sdk`. Spec §15 documents it. |
| [`AGENTS.md`](Agent-Working-Rules) | Standing rules for every repository. Read before touching anything. |
| [`CONTRIBUTING.md`](Contributing) | Branch model and PR expectations. |

The schema lives in [`docs/plan/20-data-model.md`](Plan-20-Data-Model),
including a register of every deliberate deviation from the spec sketch.

## Stack

Vite + React 19 + TypeScript (strict), TanStack Query, Zustand, Tailwind v4 +
shadcn/ui, i18next. Go backend, PostgreSQL 18, Cloudflare R2. Fixed by spec §2;
do not swap libraries without approval.

To run the app, start with the README of `Quizzivy/api`, then that of
`Quizzivy/web`.

## This repository

- **The wiki.** `scripts/wiki/build.py` builds it from the files here and from
  the `develop` branch of sdk, api and web ([`docs/wiki.md`](About-the-Wiki)). Edit the source
  file, never the wiki page.
- **The project sync.** `.github/workflows/project-sync.yml` mirrors issue labels
  and `Task: #N` lines onto the org's GitHub Project
  (`scripts/ci/project-sync.mjs` says how). Other repositories can call it.
- **CI** builds the wiki with every link checked and runs the scripts' tests;
  the required check is **CI result**.

## Wiki map

**Start here**

- [Contributing](Contributing)
- [Agent working rules](Agent-Working-Rules)
- [About this wiki](About-the-Wiki)

**Repositories**

- [Quizzivy/sdk: the API contract](Repo-SDK)
- [Quizzivy/api: the server](Repo-API)
- [Quizzivy/api: agent rules](Repo-API-Agent-Rules)
- [Quizzivy/api: contributing](Repo-API-Contributing)
- [Quizzivy/web: the app](Repo-Web)
- [Quizzivy/web: agent rules](Repo-Web-Agent-Rules)
- [Quizzivy/web: contributing](Repo-Web-Contributing)

**Product**

- [Product and engineering spec (v0.3)](Spec-v0-3)
- [Word import specification](Word-Import-Spec)

**Implementation plan**

- [00 Architecture overview](Plan-00-Overview)
- [10 Phase 0: Scaffold and contract](Plan-10-Phase-0)
- [11 Phase 1: Auth, join, shells](Plan-11-Phase-1)
- [12 Phase 2: Admin authoring](Plan-12-Phase-2)
- [13 Phase 3: Assign and take](Plan-13-Phase-3)
- [14 Phase 4: Grade and results](Plan-14-Phase-4)
- [15 Phase 5: Hardening](Plan-15-Phase-5)
- [16 Phase 4.5: The student at a desk](Plan-16-Phase-4-5)
- [17 Word import: milestone plan](Plan-17-Word-Import)
- [18 Word import: teacher workflow](Plan-18-Word-Import-UX)
- [19 Versioned content contract](Plan-19-Content-Contract)
- [20 Data model](Plan-20-Data-Model)
- [30 Risk register](Plan-30-Risks)
- [40 Open items](Plan-40-Open-Items)
- [50 Non-functional requirements](Plan-50-NFR-Registry)
- [60 Backend architecture](Plan-60-Backend-Architecture)
- [91 September 2026 issue remediation](Plan-91-Issue-Remediation)
- [92 Student layouts and interaction rules](Plan-92-Student-UX)

**Redesign (Phase R)**

- [70 Redesign overview](Plan-70-Redesign-Overview)
- [71 R1: Foundations (v0.7.0)](Plan-71-R1)
- [72 R2: Access (v0.8.0)](Plan-72-R2)
- [73 R3: Student console (v0.9.0)](Plan-73-R3)
- [74 R4: Teacher workspace (v0.10.0)](Plan-74-R4)
- [74d D4: Deck update (v0.11.0)](Plan-74d-D4-Deck-Update)
- [74e E1: Moving a question across a group](Plan-74e-E1-Group-Move)
- [75 R5: Admin console and email (v0.12.0)](Plan-75-R5)
- [76 R6: Question types and scoring (v0.13.0)](Plan-76-R6)
- [77 R7: Collaboration (v0.14.0)](Plan-77-R7)
- [77f F1: Assignment modes](Plan-77f-F1-Assignment-Modes)
- [78 R8: Schedule (v0.15.0)](Plan-78-R8)
- [77g F2: Messaging, any student and colleagues](Plan-77g-F2-Messaging)
- [79 R9: Insights (v0.16.0)](Plan-79-R9)
- [80 R10: Learn (v0.17.0)](Plan-80-R10)
- [81 R11: Landing, leads, v1.0 (v1.0.0)](Plan-81-R11)
- [82 After v1.0: pilot, owner's view, operations](Plan-82-After-V1)

**Setup and operations**

- [API: CI](Setup-CI)
- [API: deploying](Setup-Deploy)
- [DNS for quizzivy.com](Setup-DNS)
- [Google OAuth client](Setup-Google-OAuth)
- [Production operations](Setup-Operations)
- [Cloudflare R2 bucket](Setup-R2)
- [Word import worker](Setup-Word-Import-Worker)
- [Web: CI](Setup-Web-CI)
- [Web: deploying](Setup-Web-Deploy)

**Design**

- [Design guide](Design-Guide)
- [Design gaps and decisions](Design-Gaps)
- [Brand kit](Design-Brand)

**Team**

- [Agent team](Team-Agent-Team)
- [Verification environment](Team-Environment)
- [Team ledger](Team-Ledger)
- [R4 readiness](Team-R4-Readiness)
- [R4 verification strategy](Team-Verification)
- [T-R4.51 browser verification](Team-Verification-R4-51)

**Code READMEs**

- [api/ (sdk)](Code-API)
- [api/catalogs (sdk)](Code-API-Catalogs)
- [sdk/ (sdk)](Code-SDK)
- [server/ (api)](Code-Server)
- [web/ (web)](Code-Web)
- [seed/ (api)](Code-Seed)
- [migrations/ (api)](Code-Migrations)
- [docker/minio (api)](Code-MinIO)
- [docker/word-converter (api)](Code-Word-Converter)
- [server/internal/platform/word (api)](Code-Word-Inspection)
- [server/tests (api)](Code-Server-E2E-Fixtures)
- [web/tests (web)](Code-Web-Tests)
- [web/tests/support/content-editor (web)](Code-Content-Editor-Experiment)
- [web/tests/support/deck-harness (web)](Code-Deck-Harness)

**Other**

- [Query review at volume: EXPLAIN capture, 2026-12-16](Api-Docs-Perf-Explain-2026-12-16)
- [Query review at volume: EXPLAIN capture, 2026-12-18](Api-Docs-Perf-Explain-2026-12-18)


---
<sub>Generated from [`README.md`](https://github.com/Quizzivy/docs/blob/develop/README.md) in Quizzivy/docs. Edit that file in its repository; changes made on this page are overwritten.</sub>
<!-- generated by scripts/wiki/build.py; edit the source file in the repository -->
