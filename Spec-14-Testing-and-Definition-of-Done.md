_Section of [Quizzivy — Frontend Portal & Data Model Specification](Spec-v0-3) · [Previous](Spec-13-Database-Design) · [Next](Spec-15-API-Surface)_

## 14. Testing & definition of done

**Unit (Vitest):** zod schemas, utils, take-test store (timer math, resume merge, submit idempotency), integrity buffering and strike counting, join-code normalization, audio plays-remaining reconciliation.

**Component (Testing Library):** each form validates and submits; guards redirect correctly; a renderer test per `QuestionType`; integrity dialog states; audio player states (idle / playing / plays exhausted / seek blocked / load error).

**E2E (Playwright + MSW or a seeded backend):**
1. A teacher logs in → creates a test with one of each question type **including audio** → publishes → assigns. Since R6 the editor also authors True / False / Not given, "Choose N", a word limit, matching and an essay with the IELTS rubric, and the preview draws each.
2. Student logs in with **password** → starts → answers → reloads mid-test → answers persist → submits → sees result.
3. **Join flow:** anonymous visitor opens `/join/:code` → sees class name → Google sign-in (mocked GIS) → account created, enrolled, lands on `/`.
4. **Expired code** → plain error, no account created, nothing leaked about the class.
5. Timer expiry auto-submits.
6. Tab-switch fires `tab_hidden`, warning dialog appears, event lands on the teacher's integrity timeline.
7. Second tab on the same attempt supersedes the first; the first goes read-only.
8. **Audio `maxPlays`:** play twice → play button disabled → **reload** → still disabled (server-authoritative).
9. Student payload assertion: `GET /app/attempts/:id` contains no `isCorrect`, `sampleAnswer`, `transcript`, or `acceptedAnswers`, and none of the result-only keys `correctOptionIds`, `correctAnswers`, `correctMatches`, `correctOptionId`, `band` or `criteria`, nor an explanation, on a paper with every question type. A result read with the score, the answers and the explanations hidden carries none of those keys either.
10. **Word import:** a Word exam and its key go from the Imports page to a draft test with its answers (`import.live.spec.ts`).
11. A paper of every type (`seed/10-dev-question-types.sql`) from start to result: a student answers each type, a "Choose two" replacing its oldest pick and a word limit exceeded, and submits; the auto-marks follow §7; a teacher grades the essay by its criteria; the result shows the band, the criteria, the part tiles, the correct matches and the explanation's image (`question-types.live.spec.ts`).
12. **Accessibility:** axe with the WCAG 2.2 A and AA rules, in both themes, on the Landing, the front door, the engine, a result and the system pages (`a11y.spec.ts`) and, over the development seed, on the three consoles (`a11y.live.spec.ts`). Any finding fails. `keyboard.spec.ts` goes through a whole attempt, a flashcards session, the gradebook's cells and the Landing without the pointer, and fails on a stop that looks the same with the focus as without it.
13. **The landing site's build** on an origin of its own: its pages, the join box, the form's states and the status page (`landing.spec.ts`).

The suites that need a running API are `*.live.spec.ts` and are kept to what only it can show: that the two sides meet. Each release's own (sharing, messages, sessions, flexible papers, lessons, the Admin console) are among them.

**Guards that fail a build without a browser:**
- `bundle-budget.test.ts` builds the app and holds each route in `web/bundle-budgets.json` to its budget (gzip JavaScript); `landing-bundle.test.ts` holds the Landing under 200 KB and free of the app's code. Raising a budget is a reviewed change to that file.
- `ratelimit_walk_test.go` drives every limit past each of its windows, and `testdata/public_responses.golden` lists what each open operation answers (§6.5).
- The design guards of §12: tokens and contrast, no raw colours, the page frame, the strings of both languages.
- The contract checks: an operation declares its permission and its resources, and the two-teacher isolation suite reads both (§5).

**Definition of done for any task:**
- [ ] TypeScript strict passes; no `any` without a comment
- [ ] Lint clean
- [ ] Loading / error / empty states present
- [ ] All strings via `t()`, keys in both `vi` and `en`
- [ ] Keyboard-operable
- [ ] Tests added/updated per the levels above
- [ ] Any DDL reviewed against §13 and the `postgres-best-practices` skill
- [ ] Any new public (unauthenticated) endpoint is rate-limited and leaks nothing (§6.5)
- [ ] No new dependency without a stated reason in the PR description

---

_Section of [Quizzivy — Frontend Portal & Data Model Specification](Spec-v0-3) · [Previous](Spec-13-Database-Design) · [Next](Spec-15-API-Surface)_


---
<sub>Generated from [`docs/quizzivy-spec-v0.3.md`](https://github.com/Quizzivy/docs/blob/develop/docs/quizzivy-spec-v0.3.md) in Quizzivy/docs. Edit that file in its repository; changes made on this page are overwritten.</sub>
<!-- generated by scripts/wiki/build.py; edit the source file in the repository -->
