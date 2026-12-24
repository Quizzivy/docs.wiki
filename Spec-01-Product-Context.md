_Section of [Quizzivy — Frontend Portal & Data Model Specification](Spec-v0-3) · [Next](Spec-02-Tech-Stack)_

## 1. Product context

Quizzivy is a web app for a private English-teaching centre. Its teachers build tests, assign them to their classes, watch attempts, grade the open answers and read the results; they keep word lists, courses, a timetable, attendance, a gradebook and messages beside them. Its students join a class with a code, take its tests and see how they did. Its Admin runs the centre: accounts, roles, settings, usage and the log of what was done.

**This document describes v1.0 as it runs.** The product began as test-taking alone (phases 0 to 4) and grew by releases (§16). What may come after 1.0 is [`docs/plan/82-after-v1.md`](Plan-82-After-V1), and is no part of this document until it ships.

### 1.1 Personas

| Persona | Built-in role | Description |
|---|---|---|
| Owner | Admin | Runs the practice and teaches in it. Holds every permission ("Take tests" only when turned on) and reaches every teacher's data (`scope.all`). Works in the teacher console and in the Admin console. Designed for a desktop or a tablet. |
| Teacher | Teacher | Builds tests, manages students and classes, grades, reads results, over the classes and content they own. Designed for a desktop or a tablet; data-dense UI is fine. |
| Student | Student | Joins a class with a code, takes assigned tests, sees own results. Often on a phone. Needs a calm, focused UI. |

Every page of the two staff consoles also opens on a phone, from 360px, without scrolling sideways (T-R11.15); the work they are made for is done on a wider screen.

Roles are data (`app.roles`), one per user (`users.role_id`). The four built-in roles are Admin, Teacher, Assistant and Student; their grants from the permission catalogue are in [`docs/plan/70-redesign-overview.md`](Plan-70-Redesign-Overview) §4.1, and §5 says how they are enforced. The Assistant role exists with the deck's grants, but v1.0 has no class staff: no class has an assistant and no role picker offers the role (D14, 70 §1; [`docs/plan/82-after-v1.md`](Plan-82-After-V1), T-V12.8).

**Sharing between teachers** (D4, R7). Every piece of content has one owner, and an owner can share a test or a question set with other teachers, each recipient getting **Can use** (read it, preview it, assign it to their own classes, make a copy) or **Can edit** (also change the draft and publish). A recipient finds it under Shared with me. Grantees see what the owner sees, the draft and every version; the owner stays the author, and a co-editor's publish is recorded as theirs. A co-editor's edit never silently changes another test: an edit to a bank question its owner uses elsewhere becomes a copy for this test (§8). Stop sharing ends the grant and nothing else, so classes keep the assignments and results they made with it. Media is not shared on its own.

**Messages** (D17, R7, F2). Each class has one announcement channel, and a staff member and a student, or two staff members, have a direct thread. Any teacher or admin may write to any student, in a class or in none, and to any colleague; a student writes first only to their own teachers and replies in any thread a staff member started. A direct thread is private to its two participants, the Admin included; the centre sees counts, never contents.

### 1.2 Goals (v1)

1. A student can join a class and complete an assigned test on a phone without losing work on refresh, tab close, or brief network loss.
2. A teacher can author a test with mixed question types — including listening — in under 15 minutes without reading docs.
3. Every attempt is reviewable: answers, timing, score breakdown, and an integrity timeline.
4. Codebase is structured so the next feature is a new folder under `features/`, not a rewrite, as word lists and courses were in R10.

### 1.3 Non-goals (v1)

- **Payments and subscriptions.** The AI assistant's credits (§13.10) are a budget that stops the assistant, not a payment: the product bills nobody and takes no card. What the centre spends with the provider is paid for outside Quizzivy.
- **An AI that decides.** The assistant suggests; a teacher accepts, edits or drops. Nothing it returns is saved as a grade, a question or a comment by itself, and no AI response reaches a student.
- **Open public sign-up.** Self-signup exists but is gated behind a class join code (§6). There is no "create an account" entry point without one; the landing site's form asks for a call back and creates no account (§5.9).
- **Multi-tenant / multiple schools.** One organization with several teachers. Each class, test, question, question group and media asset has an owning teacher, and each Word import its creator (§5); the Admin reaches them all. No org/tenant scoping in the schema: a second centre is a second installation, if one ever asks ([`docs/plan/82-after-v1.md`](Plan-82-After-V1), T-DEC.1).
- **Hard proctoring** — webcam, screen recording, screen-lock, remote inspection. §10 covers browser-signal monitoring only; see §10.5 on its limits.
- **Audio transcoding, trimming, or waveform editing.** Upload, validate, serve. Nothing more (§11.2).
- **Speaking/recording questions.** Students listen in v1; they do not record. That is a separate feature with its own storage, consent, and grading model.
- **Custom dashboards.** The Home pages, an assignment's Questions tab, the gradebook and Reports (§8) are what there is; nobody builds a chart of their own.
- **Native mobile apps.** Responsive web only, with no installable app and no push notifications in v1.0.
- **Real-time collaborative authoring.** Two teachers can edit one shared test (R7), but not live: a save based on a revision someone else replaced is refused and names who saved and when (§8, §15), and nothing merges edits or shows another editor's cursor.

---

_Section of [Quizzivy — Frontend Portal & Data Model Specification](Spec-v0-3) · [Next](Spec-02-Tech-Stack)_


---
<sub>Generated from [`docs/quizzivy-spec-v0.3.md`](https://github.com/Quizzivy/docs/blob/develop/docs/quizzivy-spec-v0.3.md) in Quizzivy/docs. Edit that file in its repository; changes made on this page are overwritten.</sub>
<!-- generated by scripts/wiki/build.py; edit the source file in the repository -->
