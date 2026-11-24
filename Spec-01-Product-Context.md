_Section of [Quizzivy — Frontend Portal & Data Model Specification](Spec-v0-3) · [Next](Spec-02-Tech-Stack)_

## 1. Product context

Quizzivy is a web app supporting a private English-teaching practice. Students take tests assigned by their teacher; the teacher/admin builds tests, assigns them, monitors attempts, grades open answers, and reviews results.

**v1 ships one capability end-to-end: test-taking.** Later versions add vocabulary practice, homework, pronunciation drills, and class management. v1 must not paint us into a corner for those, but must not build them either.

### 1.1 Personas

| Persona | Built-in role | Description |
|---|---|---|
| Owner | Admin | Runs the practice and teaches in it. Holds every permission ("Take tests" only when turned on) and reaches every teacher's data (`scope.all`). Works in the teacher console, and from R5 in the Admin console too. **Desktop/tablet only.** |
| Teacher | Teacher | Builds tests, manages students and classes, grades, reads results, over the classes and content they own. **Desktop/tablet only.** Data-dense UI is fine. |
| Student | Student | Joins a class with a code, takes assigned tests, sees own results. Often on a phone. Needs a calm, focused UI. |

Roles are data (`app.roles`), one per user (`users.role_id`). The four built-in roles are Admin, Teacher, Assistant and Student; their grants from the permission catalogue are in [`docs/plan/70-redesign-overview.md`](Plan-70-Redesign-Overview) §4.1, and §5 says how they are enforced. The Assistant role exists with the deck's grants; until the deck draws class staff, no class has an assistant and no role picker offers the role (D14, 70 §1). No screen creates a role or a staff account before R5.

**Sharing between teachers** (D4, R7). Every piece of content has one owner, and an owner can share a test or a question set with other teachers, each recipient getting **Can use** (read it, preview it, assign it to their own classes, make a copy) or **Can edit** (also change the draft and publish). A recipient finds it under Shared with me. Grantees see what the owner sees, the draft and every version; the owner stays the author, and a co-editor's publish is recorded as theirs. A co-editor's edit never silently changes another test: an edit to a bank question its owner uses elsewhere becomes a copy for this test (§8). Stop sharing ends the grant and nothing else, so classes keep the assignments and results they made with it. Media is not shared on its own.

**Messages** (D17, R7, F2). Each class has one announcement channel, and a staff member and a student, or two staff members, have a direct thread. Any teacher or admin may write to any student, in a class or in none, and to any colleague; a student writes first only to their own teachers and replies in any thread a staff member started. A direct thread is private to its two participants, the Admin included; the centre sees counts, never contents.

### 1.2 Goals (v1)

1. A student can join a class and complete an assigned test on a phone without losing work on refresh, tab close, or brief network loss.
2. The admin can author a test with mixed question types — including listening — in under 15 minutes without reading docs.
3. Every attempt is reviewable: answers, timing, score breakdown, and an integrity timeline.
4. Codebase is structured so the next feature (e.g., vocabulary sets) is a new folder under `features/`, not a rewrite.

### 1.3 Non-goals (v1)

- **Payments and subscriptions.** The AI assistant's credits (§13.10) are a budget that stops the assistant, not a payment: the product bills nobody and takes no card. What the centre spends with the provider is paid for outside Quizzivy.
- **An AI that decides.** The assistant suggests; a teacher accepts, edits or drops. Nothing it returns is saved as a grade, a question or a comment by itself, and no AI response reaches a student.
- **Open public sign-up.** Self-signup exists but is gated behind a class join code (§6). There is no "create an account" entry point without one.
- **Multi-tenant / multiple schools.** One organization with several teachers. Each class, test, question, question group and media asset has an owning teacher, and each Word import its creator (§5); the Admin reaches them all. No org/tenant scoping in the schema.
- **Hard proctoring** — webcam, screen recording, screen-lock, remote inspection. §10 covers browser-signal monitoring only; see §10.5 on its limits.
- **Audio transcoding, trimming, or waveform editing.** Upload, validate, serve. Nothing more (§11.2).
- **Speaking/recording questions.** Students listen in v1; they do not record. That is a separate feature with its own storage, consent, and grading model.
- **Rich analytics dashboards.** Per-test and per-student score tables only.
- **Native mobile apps.** Responsive web only.
- **Real-time collaborative authoring.** Two teachers can edit one shared test (R7), but not live: a save based on a revision someone else replaced is refused and names who saved and when (§8, §15), and nothing merges edits or shows another editor's cursor.

---

_Section of [Quizzivy — Frontend Portal & Data Model Specification](Spec-v0-3) · [Next](Spec-02-Tech-Stack)_


---
<sub>Generated from [`docs/quizzivy-spec-v0.3.md`](https://github.com/Quizzivy/docs/blob/develop/docs/quizzivy-spec-v0.3.md) in Quizzivy/docs. Edit that file in its repository; changes made on this page are overwritten.</sub>
<!-- generated by scripts/wiki/build.py; edit the source file in the repository -->
