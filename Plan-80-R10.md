# R10 — Learn (v0.17.0)

The release that adds learning between tests. Teachers get Vocabulary (word lists, words with
pronunciation, flashcard assignments to classes) and Courses (units, lessons of five kinds,
release rules, progress). Students get Learn, the Course and Lesson pages, a Flashcards session
with spaced repetition, and the Practice card on Home. Word lists and courses join R7's sharing,
and a course share carries read and assign access to what the course uses.

R10 runs after R7 ([`77-r7.md`](Plan-77-R7): `content_shares`, the share dialog, Shared with me, make-a-copy,
the email channel and its scheduler) and R9 ([`79-r9.md`](Plan-79-R9)), whose read models it narrows.
Vocabulary lands before Courses inside the release, because a flashcards lesson points at a word
list (70 §2 rule 7). Screens are compared with `docs/design/deck/Quizzivy Teacher.dc.html`
(Courses, course detail, Vocabulary, word list) and `Quizzivy Student.dc.html` (`learn`,
`course`, `lesson`, `flash`, and Home's Practice card). Branch `work/redesign-r10` is cut from
`develop`.

The work touches three high-risk areas named in AGENTS: `media` (a new kind and new references),
`attempts` (test lessons start through the lesson gate) and `assignments` (test lessons are
assignments). Every task that touches them runs the module's unit tests and the five canaries on
its branch point and on its last commit:

- `server/internal/modules/tests/application/tests/publish_snapshot_test.go`
- `web/tests/units/media/audio-player.test.tsx`
- `server/internal/modules/attempts/application/tests/events_test.go`
- `web/tests/units/api/client.refresh.test.ts`
- `web/tests/integration/router-chunks.test.ts`

**Deliverable:** word lists, words and pronunciation; flashcard assignments with a new-words
allowance and a daily reminder; an SM-2 variant scheduler with streaks; video as a media kind;
courses with units, reading, video, listening, flashcards and test lessons, release rules, pace
and progress; test lessons delivered as assignments; sharing and transitive access for both
kinds; the student's Learn, Course, Lesson and Flashcards pages and the Home Practice card; and
learner payloads that carry no answer key.

**Exit criteria:**

- Every new teacher and student screen matches the deck at 360, 768, 1024, 1280 and 1440, light
  and dark (T-R10.21). What the deck does not draw matches the approved R10 pages.
- The scheduler's intervals match the deck's labels for a new card and follow the formula in this
  file's decisions after it, pinned by unit tests.
- A student can finish a course end to end: a reading lesson, a video lesson, a flashcards lesson
  and a test lesson whose attempt runs through the normal engine. A locked lesson refuses its
  content and its test.
- R2's isolation suite covers every new operation, including the shared-course paths. E2E 9
  walks every new `/app/*` operation with its key list unchanged.
- The migrations pass goose up/down/up and are rehearsed on a copy of the production database.
- The five canaries pass untouched; every CI step of 70 §8 is green locally, including
  `pnpm e2e:live`.
- Released to production as `v0.17.0`.

**The screens follow the approved pages.** Thuong approved the seven R10 pages with every default on
2026-12-18 (Quizzivy/web#240, `docs/design/deck/proposals/R10 *.dc.html` in `Quizzivy/web`). Each
screen task names its page; where the page and the deck differ, the page is the reference, and its
copy table holds the Vietnamese and English strings.

**Schema changes** (numbers assigned at merge; new tables are empty when created, so their indexes
are inline; indexes on populated tables are in their own `-- +goose NO TRANSACTION` files):

| File | Task | Notes |
|---|---|---|
| `00183_create_word_lists.sql` | T-R10.1 | |
| `00184_create_words.sql` | T-R10.1 | audio composite FK to `media_assets (id, kind)` |
| `00185_create_flashcard_assignments.sql` | T-R10.1 | |
| `00186_create_word_reviews.sql` | T-R10.1 | |
| `00187_create_practice_days.sql` | T-R10.1 | |
| `00188_add_media_kind_video.sql` | T-R10.2 | enum value only; Down leaves an unused value in place |
| `00189_allow_video_media_assets.sql` | T-R10.2 | checks replaced `NOT VALID`, then validated |
| `00190_create_courses.sql` | T-R10.3 | |
| `00191_create_course_units.sql` | T-R10.3 | |
| `00192_create_course_lessons.sql` | T-R10.3 | |
| `00193_create_course_classes.sql` | T-R10.3 | |
| `00194_create_lesson_progress.sql` | T-R10.3 | append-only for the app role |
| `00195_add_assignments_course_lesson.sql` | T-R10.3 | nullable, FK `NOT VALID` then validated |
| `00196_index_assignments_course_lesson.sql` | T-R10.3 | NO TRANSACTION, CONCURRENTLY |
| `00197_guard_word_recordings.sql` | T-R10.3 | `00113`'s guard for `words.audio_asset_id` |
| `00198_add_practice_reminder_event.sql` | T-R10.6 | R7's `notification_preferences_event_check` widened |
| `00199_create_course_lesson_media_references.sql` | T-R10.7 | the files a lesson's `body` names, one row each |
| `00200_grant_maintenance_learn.sql` | T-R10.8a | `SELECT (owner_id)` on `word_lists` and `courses` for D16's owner check |
| `00201_add_course_classes_started_units.sql` | T-R10.8b | the units a moved start date may not close again |
| `00202_add_content_shares_word_list.sql` | T-R10.10 | plain FK; R7's three CHECKs replaced (T-R7.1's recipe) |
| `00203_index_content_shares_word_list.sql` | T-R10.10 | NO TRANSACTION, CONCURRENTLY |
| `00204_add_content_shares_course.sql` | T-R10.10 | plain FK; R7's three CHECKs replaced (T-R7.1's recipe) |
| `00205_index_content_shares_course.sql` | T-R10.10 | NO TRANSACTION, CONCURRENTLY |

**New operations**, each declaring its `x-permission` (70 §4.1: word lists map to
`content.questions.write`, courses and lessons to `content.tests.write`):

| Operation | `x-permission` | Task |
|---|---|---|
| `GET`, `POST /teacher/word-lists`; `GET`, `PATCH`, `DELETE /teacher/word-lists/{id}` | `content.questions.write` | T-R10.4 |
| `POST /teacher/word-lists/import`, `POST /teacher/word-lists/{id}/import` | `content.questions.write` | T-R10.4 |
| `GET /teacher/word-lists/{id}/classes` | `content.questions.write` | T-R10.4 |
| `GET`, `POST /teacher/word-lists/{id}/words`; `PATCH`, `DELETE /teacher/words/{id}`; `POST /teacher/word-lists/{id}/words/bulk` | `content.questions.write` | T-R10.4 |
| `GET /teacher/word-lists/{id}/stats`, `GET /teacher/word-lists/{id}/classes/{classId}/students` | `people.students.read` | T-R10.4 |
| `POST /teacher/word-lists/{id}/classes`; `PATCH`, `DELETE /teacher/word-lists/{id}/classes/{classId}` | `teaching.assignments.write` | T-R10.5 |
| `GET /app/flashcards`, `GET /app/flashcards/session`, `POST /app/flashcards/reviews` | `learning.take_tests` | T-R10.5 |
| `GET`, `POST /teacher/courses`; `GET`, `PATCH`, `DELETE /teacher/courses/{id}`; `PUT /teacher/courses/{id}/outline`; `POST /teacher/courses/{id}/publish` | `content.tests.write` | T-R10.8a |
| `POST /teacher/courses/{id}/units`; `PATCH`, `DELETE /teacher/units/{id}` | `content.tests.write` | T-R10.8a |
| `POST /teacher/units/{id}/lessons`; `GET`, `PATCH`, `DELETE /teacher/lessons/{id}` | `content.tests.write` | T-R10.8a |
| `GET /teacher/courses/{id}/preview`, `GET /teacher/courses/{id}/classes` | `content.tests.write` | T-R10.9 |
| `POST /teacher/courses/{id}/classes`; `PATCH`, `DELETE /teacher/courses/{id}/classes/{classId}` | `teaching.assignments.write` | T-R10.8b |
| `GET /teacher/courses/{id}/progress`, `GET /teacher/courses/{id}/classes/{classId}/students` | `people.students.read` | T-R10.9 |
| `GET /app/courses`, `GET /app/courses/{id}`, `GET /app/lessons/{id}`, `POST /app/lessons/{id}/complete` | `learning.take_tests` | T-R10.9 |

No public operation is added.

**Order of work.** Schema first (T-R10.1–T-R10.3). Then the vocabulary backend (T-R10.4–T-R10.6)
and the media work (T-R10.7), then courses (T-R10.8a, T-R10.8b, T-R10.9), then sharing
(T-R10.10) and the leak suite (T-R10.11). Each screen waits for its backend; T-R10.22, a
teacher screen added later, sits after T-R10.14. At most four agents at a time.

**Decisions taken in this file, worth a second look.**

- **The scheduler is an SM-2 variant whose first intervals are the deck's labels.** A card's state
  is ease (starts 2.5, clamped to 1.3–3.0), interval in days, repetitions and lapses. On a card
  never reviewed, or on the review after an Again: Again is due in 1 minute, Hard in 1 day, Good in
  3 days and Easy in 7 days. After that, with interval I and ease E: Hard gives `max(1,
  round(I × 1.2))`, Good `max(3, round(I × E))` and Easy `max(7, round(I × E × 1.3))`, all capped
  at 365. Ease changes by −0.20 (Again), −0.15 (Hard), 0 (Good) and +0.15 (Easy). Again counts a
  lapse and the card is re-shown later in the same session. There is no random fuzz: a
  deterministic schedule can be tested and explained to a student.
- **The grade buttons show the card's actual next interval.** For a new card they read exactly as
  the deck draws them ("Again < 1 min", "Hard 1 day", "Good 3 days", "Easy 1 week"). For a
  reviewed card they show what the button will do ("Good 8 days"), because a static label would
  be wrong from the second review on.
- **A word is "known" when its interval is at least seven days and its last grade was not
  Again.** One definition serves the student's "15 of 28 known", the teacher's "Students know it"
  and "Mastered on average". Seven days means the student answered Easy once or Good twice.
- **How a word is going has four names, and no word has two** (the approved Vocabulary page). Over the
  students of the actor's classes that have the list: *not started*, none of them has graded it;
  *mastered*, 70% or more know it; *hard*, at least three have graded it and half or more of their
  last grades are Again or Hard; *learning*, the rest. They are tested in that order.
- **New words arrive at the class's daily allowance, in list order.** A student in two classes
  with the same list gets the larger allowance, not the sum. A flashcards lesson ignores the
  allowance for its own list, because a lesson asks the student to meet every word in it. Due
  reviews are never capped.
- **Streaks count local days.** A day counts when the student grades at least one card between
  00:00 and 24:00 in their time zone (R4's profile setting). The streak is the run of such days
  ending today or yesterday. `practice_days` holds one row per student and day.
- **Pronunciation is an uploaded audio file per word, falling back to the browser's speech
  synthesis** (DG-95). No server-side text-to-speech: it would be a new third-party dependency
  sending word lists off-site for a feature the browser already has. The Listen button is hidden
  when neither is available.
- **Video is a new media kind, uploaded like audio and never transcoded** (DG-94). MP4 only, up to
  95 MiB and 30 minutes, sniffed from the `ftyp` box, with the duration read by the existing MP4
  probe. The size cap comes from the edge: `api.quizzivy.com` is proxied by Cloudflare, whose
  Free plan refuses a request body over 100 MB ([`docs/setup/dns.md`](Setup-DNS)), so a larger cap would
  answer 413 before the API saw the file. 95 MiB holds about 13 minutes at 1 Mbit/s (a 720p
  screen recording) and about 6.5 minutes at 2 Mbit/s, so for most files the size binds before
  the 30 minutes. It goes through the existing streaming upload route with its read and write
  deadlines raised for the upload (the server's 120 s `WriteTimeout` would otherwise cut it off),
  one video upload at a time per API process, so two teachers cannot fill the machine's disk.
  Presigned direct upload stays out of v1 ([`15-phase-5.md`](Plan-15-Phase-5)); anything larger is O-R10.1. WebM is
  refused: MP4 plays in every browser students use, and a second container would need a second
  probe. It plays in `<video controls preload="metadata">` from a signed URL; the CSP's
  `media-src` already allows R2.
- **Lesson bodies are the existing content model, edited with the existing editor, saved
  explicitly** (DG-94). Reading, video notes and listening notes are `semantic_v1` documents
  (`server/internal/shared/content`), edited with `ContentEditor` and rendered with
  `ContentView`. The lesson editor saves with a button and a dirty guard rather than autosave. A
  lesson has no publish snapshot to protect, and explicit save avoids the two flushes AGENTS
  requires of every debounced autosave.
- **A course's test and flashcards lessons may point only at the course owner's tests and word
  lists.** The command checks it under the course row lock. This keeps the whole course
  manageable by its owner, makes transitive access through a course share well defined, and lets
  R5's ownership transfer move a teacher's courses, tests and word lists together. Media is
  exempt: assets are immutable and may be shared by reference, as R7's copies already are, but a
  word or lesson may bind only an asset the actor can read (T-R7.7's readable-asset definition).
- **A test lesson is delivered as an ordinary assignment, created through the assignments
  `Create` port.** There is one assignment per test lesson per assigning teacher, targeting that
  teacher's classes that have the course, marked by `assignments.course_lesson_id`. A partial
  unique index on `(course_lesson_id, created_by)` makes the sync idempotent, and the sync takes a
  per-course advisory lock (the registry in [`20-data-model.md`](Plan-20-Data-Model)). Attempts, autosave, integrity,
  grading and the leak guarantees are reused unchanged. Timing, attempts, integrity and review
  rules come from the assigning teacher's assignment defaults (R4). The window opens at
  assignment and closes 365 days later. R7's in-API notification scheduler (T-R7.14) gains an
  `extend-course-windows` rule that extends a window by another 365 days when its course is still
  assigned to that teacher's classes and fewer than 30 days remain, audited as System, under the
  scheduler's advisory lock `(73819, 42)`. Its next due time joins the scheduler's candidates, so
  it adds no wake of its own. It is not a `cmd/maintenance` step: R1's window commands move
  deadlines only when an operator runs them, and R5's nightly sweep is D16's retention job, which
  applies only once `RETENTION_SWEEP_ENABLED` is set, so an extension there could stop silently.
  Release rules are enforced by the lesson gate, not by the window.
- **The lesson gate runs in the attempt start path, through a port.** `StartOrResume` asks the
  courses module whether the lesson is open for the student, only when the assignment has a
  `course_lesson_id`, and answers `409 LESSON_LOCKED` otherwise. Resuming an attempt is never
  refused, following R1's maintenance rule.
- **Course-lesson assignments stay out of places that describe the class's test schedule**:
  Home's Coming up, due-time notifications, R7's due-soon, closing and `after_close`
  result-release emails, R8's teacher calendar and the student's week, the dashboard's Today,
  "Closing in 24 h", taking now and submissions, the teacher summary's live assignments,
  Gradebook, Reports and student Grades (O-R9.2). They stay in Grading and in the teacher's
  Assignments list, labelled "{course} · lesson {n}", because someone has to grade them. The
  Settings tab shows "Managed by the course" on Test & timing and Window.
- **Release rules are evaluated per student when read, never stored and never timed.** A unit is
  open when its rule holds (open now; every published lesson of the previous unit done; or its
  date reached), when the course has started for the student's class, and, with the "One unit a
  week" pace, when `starts_on + (n − 1) weeks` has passed. Inside an open unit, lessons open in
  order, one after the previous is done (Thuong, 2026-12-18). What has opened stays open: a lesson
  published late, which `course_lessons.published_at` tells, locks nothing a student had already
  reached, and a start date moved later closes no unit (T-R10.8b). No timer flips a flag, so nothing queries the database
  on a schedule.
- **Test-lesson completion is derived; other completions are stored.** Reading, video and
  listening lessons complete on "Mark as done", and a flashcards lesson when every word of its
  list has been reviewed once. These write `lesson_progress`. A test lesson is complete when the
  student has handed in an attempt on its assignment. Deriving that from `attempts` keeps
  `submit.go`, a high-risk path, free of a courses dependency.
- **A course share carries read and assign access to what the course uses, never edit access.**
  With a Can use or Can edit grant on a course, a teacher can read and assign the course, preview
  its lessons, see the published versions of its lesson tests, and read its word lists and media.
  Editing a lesson test or a word list still needs a grant on that test or list. Revoking the
  course grant does not change classes that already have the course: students keep learning in
  it, and the teacher who assigned it can still unassign their own class.
- **Copying a course copies what it points at.** R7's make-a-copy for a course copies the course,
  its units and lessons, every word list its flashcards lessons use, and every test its test
  lessons use (as new draft tests through R7's test copy, which copies bank questions on write).
  Media is referenced by id. A copied test lesson stays a draft until its copied test is
  published. The invariant above rules out a copy that points at someone else's tests.
- **"Reset progress" resets the actor's students only.** A word list shared with another teacher
  may be practised in their classes too. Resetting deletes the review state of the chosen words
  for students in the actor's classes that have the list assigned, and nobody else's.
- **Words go into a list three ways: one word, pasted text, or a file** (the approved Vocabulary
  page). An import goes into an open list, or makes a new one with a name and a level, and both
  answer a preview first, which writes nothing.
- **Deleting follows what students lose.** A word is deleted outright, with its review state, as
  the deck's confirm says ("Students lose their progress on them"). A lesson is deleted outright:
  its stored completions go with it, and its test lesson's assignments are closed early and
  detached (`course_lesson_id` set NULL), so attempts and grades survive as a closed assignment.
  Word lists and courses are soft-deleted, and refused with `409` while a class has them or a
  lesson uses them.
- **Deleting a class removes its flashcard and course assignments, not students' progress.**
  `flashcard_assignments.class_id` and `course_classes.class_id` cascade: they are the class's
  configuration, and without the cascade R2's 409 on class delete would refuse every class that
  ever practised.
- **Learner payloads are their own Go types.** `StudentLesson`, `StudentCourse` and
  `FlashCard` share nothing with the teacher types, so a new teacher field cannot reach a student
  by accident. A listening lesson has no script field; its text is `body`, which is never named
  `transcript` (E2E 9's forbidden key).
- **Stats that describe named students need `people.students.read`.** The words list, the
  vocabulary cards and the course cards carry `knownPercent`, `masteredPercent` or
  `averageCompletion` only when the caller holds that key, and null otherwise, as R4's summary
  does. The stats and progress operations declare it outright.
- **The daily practice reminder needs both switches, and cards due.** It is sent when the teacher
  kept "Daily reminder at 19:00" on for the class, the student kept "Daily practice reminder" on,
  cards are due and the student has not practised today. It is an item in the app, materialised on
  read like R4's due-time items. R10 sends no email for it (Thuong, 2026-12-18), so there is no
  template, no scheduler rule and no wake.
- **The classes that have a list or a course are added, changed and removed one operation each**,
  not set as a whole. Every class keeps its own settings, and giving a list to another class never
  changes or removes the first (the approved Assign And Follow page).

---

### T-R10.1 — Vocabulary schema
**Depends on:** —
**Touches:** `migrations/NNNNN_create_word_lists.sql`, `migrations/NNNNN_create_words.sql`, `migrations/NNNNN_create_flashcard_assignments.sql`, `migrations/NNNNN_create_word_reviews.sql`, `migrations/NNNNN_create_practice_days.sql` (all new), `server/internal/platform/db/tests/{constraints,migrate,privileges}_test.go`, `server/internal/modules/identity/repositories/delete.go` (T-R2.13's `referencedBy` map) and its integration test, [`docs/plan/20-data-model.md`](Plan-20-Data-Model)
**Size:** M
**Done when:**
- [x] `create_word_lists`:
      - `id uuid PK DEFAULT uuidv7()`, `owner_id` FK users `RESTRICT`
      - `name text` 1–120, `level text` in R4's level set (`pre_a1` … `c2`, DG-62) or NULL,
        `description text` ≤ 500
      - `created_by`, `updated_by` (FK users, `SET NULL` for `updated_by`), `created_at`,
        `updated_at` (the `app.set_updated_at()` trigger), `deleted_at`
      - index `(owner_id, updated_at DESC) WHERE deleted_at IS NULL`
- [x] `create_words`:
      - `id`, `list_id` FK word_lists `CASCADE`, `ordinal integer`, `term text` 1–120,
        `part_of_speech text CHECK IN ('noun','verb','adjective','adverb','phrasal_verb')` or
        NULL, `meaning text` ≤ 300, `example text` ≤ 500
      - `audio_asset_id uuid`, `audio_asset_kind app.media_kind`, a composite FK to
        `media_assets (id, kind)` `RESTRICT`, with `CHECK ((audio_asset_id IS NULL) =
        (audio_asset_kind IS NULL))` and `CHECK (audio_asset_kind IS NULL OR audio_asset_kind =
        'audio')` (D-05's pattern)
      - `created_at`, `updated_at`
      - unique index `(list_id, lower(term))`; `UNIQUE (list_id, ordinal) DEFERRABLE INITIALLY
        IMMEDIATE` (D-13); index `(audio_asset_id) WHERE audio_asset_id IS NOT NULL`
- [x] `create_flashcard_assignments`:
      - `id`, `word_list_id` FK `RESTRICT`, `class_id` FK classes `CASCADE`
      - `new_words_per_day smallint NOT NULL DEFAULT 10 CHECK IN (5,10,15,20)`,
        `daily_reminder boolean NOT NULL DEFAULT true`
      - `assigned_by` FK users `RESTRICT`, `assigned_at`
      - `UNIQUE (word_list_id, class_id)`; index `(class_id)`
- [x] `create_word_reviews`:
      - `student_id` FK users `CASCADE`, `word_id` FK words `CASCADE`, PK `(student_id, word_id)`
      - `ease numeric(3,2) NOT NULL CHECK (ease BETWEEN 1.30 AND 3.00)`, `interval_days smallint
        NOT NULL CHECK (interval_days BETWEEN 0 AND 365)`, `repetitions integer`, `lapses
        integer`, both ≥ 0
      - `due_at timestamptz NOT NULL`, `last_grade smallint CHECK (last_grade BETWEEN 1 AND 4)`,
        `last_review_id uuid NOT NULL`, `first_reviewed_at`, `last_reviewed_at`
      - index `(student_id, due_at)`
- [x] `create_practice_days`: `(student_id FK users CASCADE, day date, reviews integer NOT NULL
      CHECK (reviews > 0), PRIMARY KEY (student_id, day))`.
- [x] Grants: the app role gets `SELECT, INSERT, UPDATE, DELETE` on the four content and review
      tables, and `SELECT, INSERT, UPDATE` on `practice_days`. Every Down drops its table.
- [x] The users FKs that raise 23503 on a user delete join T-R2.13's constraint-name map in
      `identity/repositories/delete.go`: `word_lists_owner_id_fkey` and
      `word_lists_created_by_fkey` as `referencedBy: owned_content`, and
      `flashcard_assignments_assigned_by_fkey` as `referencedBy: assignments`. A `deleteUser`
      integration test on a user who owns a word list answers 409 with that value, never a 500.
- [x] Tests: `constraints_test.go` refuses a video asset on a word, a duplicate term in a list
      (case-folded), and out-of-range ease and interval; `privileges_test.go` pins the grants;
      goose up/down/up.
- [x] [`20-data-model.md`](Plan-20-Data-Model) gains the five tables, their reasons, and a deviation row for review
      state kept per student and word instead of a review log.

**As built:** `00183` to `00187` (data model §72, D-89). `word_reviews` has one index the list above
does not name, `(word_id)`, for the cascade from a word and T-R10.4's stats. The kind `video` does not
exist until T-R10.2, so `constraints_test.go` refuses a picture as a word's recording here, and the
video case joins it there.

---

### T-R10.2 — Video as a media kind
**Depends on:** —
**Touches:** `migrations/00188_add_media_kind_video.sql`, `migrations/00189_allow_video_media_assets.sql` (both new), `server/internal/modules/media/{domain/asset.go,domain/manager.go,application/command/upload.go,http/media.go}`, `server/internal/platform/probe/{probe.go,mp4.go}`, `server/internal/platform/probe/testdata/` (a short MP4, new), `server/internal/core/adapters/probe.go`, `api/openapi.yaml` (`MediaKind`, the upload operation's `x-max-body-bytes`), generated code, [`docs/plan/20-data-model.md`](Plan-20-Data-Model)
**Size:** M
**Done when:**
- [x] `add_media_kind_video` runs `ALTER TYPE app.media_kind ADD VALUE IF NOT EXISTS 'video'` and
      nothing else, because a value added in a transaction cannot be used before it commits.
      Down raises while any row uses `video`, and otherwise leaves the value in place: an unused
      enum value is harmless, and rebuilding the type would break the composite FKs to
      `media_assets (id, kind)` (`00011`, `00017`, `00037`) and the CHECKs that cast to
      `app.media_kind` (`00014`, `00017`, `00037`). `IF NOT EXISTS` lets the second Up of goose
      up/down/up pass. [`20-data-model.md`](Plan-20-Data-Model) §12 records the deviation.
- [x] `allow_video_media_assets` replaces, each added `NOT VALID` and then validated:
      - the MIME check, adding `video/mp4`
      - the kind/MIME check, with one arm per kind (`audio/%`, `image/%`, `video/%`)
      - the duration check: `duration_ms` is required for audio and video, with at most
        300,000 ms for audio (spec §11.1) and 1,800,000 ms for video
      - R4's per-kind byte check, adding video at up to 99,614,720 bytes (95 MiB, under
        Cloudflare's 100 MB request-body limit)
      - on every table that references `media_assets (id, kind)` from a question or group
        (`questions`, `test_version_questions` and the group asset and recording tables of
        `00037`/`00039`; the migration names each), a check that the kind is not `video`

      Down restores the previous checks and refuses while a video row exists.
- [x] Upload: a body is video when it starts with an ISO BMFF `ftyp` box whose major brand is
      `isom`, `iso2`, `mp41`, `mp42` or `avc1`. The duration comes from the existing
      `mvhd` walk. The route's read and write deadlines are both raised to 15 minutes for this
      kind through `http.ResponseController` (`SetReadDeadline` and `SetWriteDeadline`), since
      the server's 120 s `WriteTimeout` also bounds a long upload's handler. A process-wide
      semaphore of 1 guards video uploads, and a second concurrent one answers
      `429 UPLOAD_BUSY` with `Retry-After`. The bytes stream to the temp file as today, never into
      memory.
- [x] `MediaKind` gains `video`. The media library list accepts `kind=video`. The upload
      operation's `x-max-body-bytes` becomes 95 MiB plus the multipart allowance, still under
      Cloudflare's 100 MB.
- [x] Tests:
      - probe unit: the MP4 fixture's duration; WebM, a renamed MP3, a truncated box and a
        `moov` loop are refused
      - integration: the size and duration caps, the semaphore
      - constraints: a video asset on a question is refused
      - goose up/down/up, with the enum Down raising while a video row exists
- [x] The media unit tests and the five canaries run before and after (high-risk area).

**As built:** `00188` and `00189` (data model §73, D-90). Four things differ from the list above:

- A file is a video when its `ftyp` brand may be one **and** it holds a picture track. Android's
  recorder writes a voice memo under `mp42` or `isom`, so the brand alone would turn sound into video.
  `M4V ` and `dash` join the brands.
- The place for one upload at a time is taken only past audio's 50 MiB: at once when the request
  declares its length, otherwise when the copy passes it. Audio and short videos are never told that
  the server is busy.
- Replacing a file takes the same limits, the same deadlines and the same `429` as an upload.
- The write deadline is 17 minutes and the read deadline 15, so that a file whose last byte arrives
  late can still be stored and answered.

Caddy's `read_timeout` of 120 s cut a slow upload too; Quizzivy/infra#38 raises it for the two
upload routes and has to reach the server before v0.17.0. A short `.mp4` with a picture was stored as
audio until now. From here it is a video, and a question refuses it.

---

### T-R10.3 — Course schema
**Depends on:** T-R10.1, T-R10.2
**Touches:** `migrations/00190_create_courses.sql`, `migrations/00191_create_course_units.sql`, `migrations/00192_create_course_lessons.sql`, `migrations/00193_create_course_classes.sql`, `migrations/00194_create_lesson_progress.sql`, `migrations/00195_add_assignments_course_lesson.sql`, `migrations/00196_index_assignments_course_lesson.sql` (all new), `server/internal/platform/db/tests/{constraints,migrate,privileges}_test.go`, `server/internal/modules/identity/repositories/delete.go` (T-R2.13's `referencedBy` map) and its integration test, [`docs/plan/20-data-model.md`](Plan-20-Data-Model)
**Size:** M
**Done when:**
- [x] `create_courses`: `id`, `owner_id` FK users `RESTRICT`, `title` 1–160, `level` (R4's set)
      or NULL, `description` ≤ 500, `status text NOT NULL DEFAULT 'draft' CHECK IN
      ('draft','published')`, `created_by`, `updated_by`, timestamps, `deleted_at`; index
      `(owner_id, updated_at DESC) WHERE deleted_at IS NULL`.
- [x] `create_course_units`: `id`, `course_id` FK `CASCADE`, `ordinal smallint`, `title` 1–160,
      `release_rule text CHECK IN ('open','after_previous','on_date')`, `release_on date`,
      `CHECK ((release_rule = 'on_date') = (release_on IS NOT NULL))`, timestamps; `UNIQUE
      (course_id, ordinal) DEFERRABLE INITIALLY IMMEDIATE`.
- [x] `create_course_lessons`:
      - `id`, `unit_id` FK `CASCADE`, `ordinal smallint`, `UNIQUE (unit_id, ordinal) DEFERRABLE
        INITIALLY IMMEDIATE`
      - `kind text CHECK IN ('reading','video','listening','flashcards','test')`, `title`
        1–160, `status text NOT NULL DEFAULT 'draft' CHECK IN ('draft','published')`, `minutes
        smallint CHECK (minutes BETWEEN 1 AND 240)`
      - `body jsonb` (a `semantic_v1` document, validated by the application), with a CHECK
        that `body` is NULL for flashcards and test lessons
      - `media_asset_id`, `media_asset_kind` (composite FK to `media_assets (id, kind)`
        `RESTRICT`), `word_list_id` FK `RESTRICT`, `test_id` FK tests `RESTRICT`
      - per-kind checks: a video lesson may hold only a `video` asset, a listening lesson only
        an `audio` asset, a flashcards lesson only `word_list_id`, a test lesson only `test_id`,
        and a reading lesson none of them; a published lesson must hold the one its kind needs
      - partial indexes on `media_asset_id`, `word_list_id` and `test_id` where not NULL
- [x] `create_course_classes`: `course_id` FK `RESTRICT`, `class_id` FK classes `CASCADE`,
      `starts_on date NOT NULL`, `pace text NOT NULL CHECK IN ('self_paced','unit_per_week')`,
      `assigned_by` FK users `RESTRICT`, `assigned_at`; PK `(course_id, class_id)`; index
      `(class_id)`.
- [x] `create_lesson_progress`: `lesson_id` FK `CASCADE`, `student_id` FK users `CASCADE`,
      `completed_at timestamptz NOT NULL DEFAULT now()`, PK `(lesson_id, student_id)`, index
      `(student_id)`. The app role gets `SELECT, INSERT` only (append-only, like
      `attempt_events`); `privileges_test.go` asserts no `UPDATE` or `DELETE`.
- [x] `add_assignments_course_lesson` adds `course_lesson_id uuid` (nullable, no default: the R9
      binary's inserts leave it NULL, which is correct) and a FK to `course_lessons` `ON DELETE
      SET NULL`, added `NOT VALID` and validated in the same file. Down drops the column.
- [x] `index_assignments_course_lesson` is `-- +goose NO TRANSACTION`: `CREATE UNIQUE INDEX
      CONCURRENTLY assignments_course_lesson_teacher_key ON app.assignments (course_lesson_id,
      created_by) WHERE course_lesson_id IS NOT NULL`. Down drops it `CONCURRENTLY`.
- [x] Every other Down drops its table.
- [x] The users FKs that raise 23503 on a user delete join T-R2.13's constraint-name map in
      `identity/repositories/delete.go`: `courses_owner_id_fkey` and `courses_created_by_fkey` as
      `referencedBy: owned_content`, and `course_classes_assigned_by_fkey` as
      `referencedBy: assignments`. A `deleteUser` integration test on a user who owns a course
      answers 409 with that value, never a 500.
- [x] Tests: each per-kind check; a published test lesson without a test refused; the deferred
      ordinal swap; an assignment inserted with the R9 column list (the old-binary insert test);
      goose up/down/up.
- [x] [`20-data-model.md`](Plan-20-Data-Model) gains the tables and deviation rows for test lessons delivered as
      assignments and for `lesson_progress` being append-only.

**As built:** `00190` to `00196` (data model §74, D-91 to D-93). One column is not in the list above:
`course_lessons.published_at`. The direction the owner approved on 2026-12-18 (Quizzivy/web#239) keeps
a lesson open once a student has reached it, even when a lesson is published before it. T-R10.9 can
only tell the late lesson by when it was published, next to `lesson_progress.completed_at`.
Lessons also carry `00113`'s guard against naming a file the sweep removed, and `00197` adds it to words,
which T-R10.1 had left out.

---

### T-R10.4 — Word lists and words
**Depends on:** T-R10.1
**Touches:** `server/internal/modules/vocabulary/` (new: `domain/{list,word,commands,errors,repository}.go`, `application/{app.go,command/{create_list,update_list,delete_list,add_word,update_word,delete_word,bulk_words,import_words}.go,query/{lists,list,words,stats,class_progress,student_progress}.go}`, `repositories/{lists,words,stats}.go`, `http/{lists,words}.go`), `server/internal/core/wiring/vocabulary.go` (new), `server/internal/core/router/{modules.go,server.go}`, `server/internal/platform/tabular/`, `api/openapi.yaml` (tag `teacher-vocabulary`), generated code
**Size:** L
**Done when:**
- [x] The package comment names the model: word lists owned by a teacher, their words, and each
      student's review state.
- [x] Lists (`content.questions.write`):
      - `GET /teacher/word-lists?q=&page=` → `{items: [{id, name, level, wordCount, classes:
        [{id, name}], masteredPercent | null, updatedAt, access: owner|edit|use, owner: {id,
        name}}], page, total}`
      - `POST {name, level?}` → 201
      - `GET /{id}` → the list, its `access` and `owner`
      - `PATCH /{id} {name?, level?, description?}`: owner or edit grant
      - `DELETE /{id}`: owner only; soft delete; `409 WORD_LIST_IN_USE` while a class has it or
        a lesson points at it, naming the classes and lessons the actor can read and counting the
        rest
- [x] Words:
      - `GET /teacher/word-lists/{id}/words?page=&limit=&band=` (limit 10 by default, as the deck
        pages; `band=not_started|learning|hard|mastered` keeps the words in that band, as decided
        above, and `page` and `total` follow it) → `{items: [{id, term, partOfSpeech, meaning, example, audioAssetId,
        knownPercent | null, band | null}], page, total}`
      - `POST {term, partOfSpeech?, meaning?, example?, audioAssetId?}`; `PATCH`, `DELETE
        /teacher/words/{id}`: owner or edit grant; a duplicate term answers `409 WORD_EXISTS`
      - `POST /teacher/word-lists/{id}/words/bulk {action: move|reset_progress|delete,
        wordIds (≤ 200), targetListId?}`. Move keeps review state and needs a target list with
        the same owner. Reset deletes review state for students in the actor's classes that have
        the list. Delete removes the words and their state. The result reports per-word failures,
        for R4's `BulkActions`.
- [x] Import, into a list (`POST /teacher/word-lists/{id}/import`; owner or edit grant) or as a new
      one (`POST /teacher/word-lists/import`, with `name` and `level?`), multipart `{file (≤ 2 MB)
      | text, firstRowIsHeader, preview}`:
      - columns: word, part of speech, meaning, example; parts of speech accepted in vi and en;
        pasted text holds one word a line, with the columns separated by tabs, as a copied sheet
        has them
      - at most 2,000 rows; a word already in the list or earlier in the file is skipped
      - → `{listId | null, added, skipped, rejected, rows: [{row, term, partOfSpeech, meaning,
        outcome: added|skipped|rejected, reason | null}], rowsTruncated}`: the first 100 rows, with
        every rejected row among them up to 100
      - `reason` is a code, `TERM_EMPTY`, `TERM_TOO_LONG`, `PART_OF_SPEECH_UNKNOWN`,
        `MEANING_TOO_LONG` or `EXAMPLE_TOO_LONG`, so the page words it
      - with `preview`, the same answer, and nothing is written: no list, no word, no audit row
      - CSV through `encoding/csv` with BOM handling. XLSX through R5's `tabular` reader, with
        excelize's `UnzipSizeLimit` and `UnzipXMLSizeLimit` set and the streaming row reader.
        Cell text is stored as typed and never evaluated.
      - synchronous in the API: 2 MB and 2,000 rows with no hashing is not a heavy job under 70's
        rule
- [x] `GET /teacher/word-lists/{id}/stats` (`people.students.read`) → `{studentsPractising,
      studentsAssigned, masteredPercent, bands {notStarted, learning, hard, mastered}}` over
      active students of the actor's classes that have the list, or of one of them with
      `?classId=`. `bands` counts the list's words in each band, and the four add up to the list.
- [x] Progress, for the list's second tab:
      - `GET /teacher/word-lists/{id}/classes` → `[{class: {id, name}, newWordsPerDay,
        dailyReminder, students, practisedThisWeek, knownPercent}]`, the actor's classes alone. The
        last three are null without `people.students.read`; the settings are not
      - `GET /teacher/word-lists/{id}/classes/{classId}/students?page=&practised=no`
        (`people.students.read`) →
        `{items: [{student, wordsMet, wordsKnown, lastPractisedAt | null}], page, total}`, those
        who have not practised this week first, then by last practised
      - a week runs from Monday in the student's zone
- [x] `knownPercent` and `masteredPercent` are null unless the caller holds
      `people.students.read`.
- [x] Reads follow R7's share-aware scope (owner, grant, or `scope.all`). A write needs owner or
      edit; delete needs owner. Other teachers' lists answer 404, and a use grantee's writes
      answer 403. Every operation joins R2's isolation suite.
- [x] Every operation declares `x-resource` in T-R2.16's per-parameter form, and this PR adds
      the kinds `word-list` and `word` to the enum: the path `{id}` (`word-list` or `word`), the
      bulk body's `/wordIds` (`word`) and `/targetListId` (`word-list`), and `/audioAssetId`
      (`media`). `GET /teacher/word-lists` and the words list declare `x-resource-list`.
- [x] Writes are audited through the data-modifying CTE pattern (`word_list.*`, `word.*`).
      Audio references go through T-R10.7's lock. An `audioAssetId` must be a readable asset
      under the media module's definition (T-R7.7: own, `scope.all`, or referenced by content the
      actor can read, including shares and T-R10.10's transitive arm); anything else gives the
      same not-found validation error as a missing asset.
- [x] Tests:
      - unit: import parsing (header toggle, vi and en parts of speech, duplicates, each reason, a
        row with `=CMD()` stored literally, pasted text)
      - integration: CRUD, bulk move and reset scope, delete refused in use, 409 on a duplicate
        term, a preview that writes nothing and then answers as the import does, the four bands at
        their edges, the two progress reads
      - the XLSX zip-bomb fixture refused by the unzip limits
      - contract and isolation

**As built** (Quizzivy/api#165). The contract is Quizzivy/sdk#55.

- The actor's classes are the active classes they teach, with `scope.all` too. An archived class is
  not counted and stops no deletion; deleting the list removes its link. Since T-R10.9 the list's
  class rows show it last, marked `archived`.
- `masteredPercent` is also null when no active student has the list. T-R10.5's contract change
  says so in the summary.
- A bulk move locks both lists in id order, and every write to a list's words takes the list's
  lock first. T-R10.5 takes the same lock when it gives a list to a class, so a list cannot be
  given while it is being deleted.
- Grants joined the one read predicate, `visibility.WordListAccess`, with T-R10.10.
- The recording's lock is still T-R10.7's. The check that the asset is readable and not removed
  from storage is in place.

---

### T-R10.5 — Spaced repetition and flashcard assignments
**Depends on:** T-R10.4
**Touches:** `server/internal/modules/vocabulary/{domain/{schedule,session}.go,application/command/{add_classes,update_class,remove_class,review}.go,application/query/{student_home,session}.go,repositories/{assignments,reviews}.go,http/{assignments,student}.go}`, `api/openapi.yaml` (tag `student-flashcards`), generated code
**Size:** L
**Done when:**
- [x] `domain/schedule.go` holds the scheduler exactly as decided in this file, as a pure function
      `Next(review, grade, now)`, plus `Preview(review, now)`, which gives the four
      intervals for the buttons.
- [x] The classes that have a list (`teaching.assignments.write`), one operation each:
      - `POST /teacher/word-lists/{id}/classes {classIds (≤ 50), newWordsPerDay, dailyReminder}`
        gives the list to these classes with one setting. A class that already has it is left as it
        is, and no other class is touched
      - `PATCH …/classes/{classId} {newWordsPerDay?, dailyReminder?}` changes one
      - `DELETE …/classes/{classId}` takes it away from one; students keep their state
      - every class must be in the actor's class scope (404 otherwise)
      - reading needs only a read grant, so a use grantee can assign a shared list (D4)
- [x] `GET /app/flashcards` (`learning.take_tests`) → `{dueToday: {total, review, new}, minutes,
      nextDue: {on, count} | null, lists: [{id, name, class: {id, name}, words, known, due}], streak: {current, week: [{date, practised}]}}`:
      - lists come from the student's classes' flashcard assignments
      - `dueToday.review` counts reviews due before the end of the student's local day, and
        `dueToday.new` what is left of today's new words
      - `nextDue` is the next day with words due and how many, when nothing is due today
      - `minutes` is `ceil(cards × 20 s ÷ 60)`
      - the week runs Monday to Sunday in the student's zone
- [x] `GET /app/flashcards/session?listId=&lessonId=` → `{cards: [{wordId, term, partOfSpeech,
      meaning, example, audioAssetId, isNew, intervals: {hard, good, easy}}], remaining}`:
      - `intervals` are days. Again has none: the card comes back a minute later, in the session
      - `audioAssetId` is what the page asks `getMediaUrl` for, once T-R10.7 lets a student
        reach it
      - due cards first (oldest due), then new cards within the allowance, at most 50
      - `lessonId` (a released flashcards lesson, T-R10.9) lifts the allowance for that list
      - a list the student cannot reach answers 404
- [x] `POST /app/flashcards/reviews {reviewId, wordId, grade: again|hard|good|easy,
      lessonId?}` → `{dueAt, intervalDays, known}`:
      - locks the `(student, word)` row
      - idempotent on `reviewId`: a replay returns the stored outcome and changes nothing
      - upserts `practice_days` in the same transaction
      - with `lessonId`, inserts `lesson_progress` when that grade completes the lesson's list
        (every word reviewed once)
      - the client never sends an interval
      - there is no undo operation: the page holds a student's last grade back until the next one
        (T-R10.17)
- [x] Student payloads are the `FlashCard` and `FlashcardsHome` types, used by nothing else.
- [x] `x-resource` (T-R2.16's form): the three class operations declare their path `{id}`
      (`word-list`), and the body's `/classIds` or the path `{classId}` (`class`); the session declares query `listId` (`word-list`) and
      `lessonId` (`lesson`); the review declares body `/wordId` (`word`), `/lessonId` (`lesson`)
      and `/reviewId` (`none`, a client idempotency key). Whichever of this task and T-R10.8a
      merges first adds the `lesson` kind.
- [x] Tests:
      - unit: the scheduler table for new cards, a lapse, the ease floor and ceiling, the
        365-day cap, previews
      - integration: the allowance with two classes (the larger wins), lesson mode, the local-day
        boundary in `Asia/Ho_Chi_Minh`, the streak across a missed day, review idempotency under
        two concurrent posts, an unreachable word refused
      - a second `POST …/classes` leaves the first classes' settings alone
      - isolation for the three class operations, including A's class in B's `classIds`; the three student
        operations in T-R2.16's two-student pair; E2E 9's walk gains them too (T-R10.11)

**As built** (Quizzivy/api#166). The contract is Quizzivy/sdk#57.

- Practising within a lesson is built behind the port `Lessons`, which T-R10.9 connects to the courses.
- An archived class cannot be given a list: 409 `CLASS_ARCHIVED`. The whole request is refused when
  one of its classes is archived or is not the actor's.
- As with the figures, the actor's classes are the ones they teach, with `scope.all` too.
- A new word graded beyond the day's allowance is accepted. The allowance decides what the home and
  the session offer, not what a grade may name.
- A replay is recognised while its grade is the word's latest one. `word_reviews` keeps one
  `last_review_id`, so a grade sent again after a newer one counts as a new grade. The page sends
  one word's grades in order (T-R10.17).
- `nextDue` counts tomorrow's new words together with the reviews due that day.

---

### T-R10.6 — Daily practice reminder
**Depends on:** T-R10.5, R4 T-R4.10a/b
**Touches:** `migrations/00198_add_practice_reminder_event.sql` (new), `api/openapi.yaml` (`NotificationKind`, the preference event enum), generated code, `server/internal/modules/notifications/{application/command/materialise_due.go,repositories/due.go}`, `server/internal/modules/vocabulary/application/query/reminders.go` (new)
**Size:** S
**Done when:**
- [x] `add_practice_reminder_event` replaces the check R7's `widen_notification_preference_events`
      left under the name `notification_preferences_event_check` (T-R7.13's seven keys) with one
      that adds `practice.reminder`, added `NOT VALID` and validated. Down first deletes
      `practice.reminder` rows, then restores R7's seven-key check exactly as that file writes it.
- [x] The default is on. The student's switch covers the app alone: R10 sends no email (Thuong,
      2026-12-18), so there is no template and no scheduler rule.
- [x] `MaterialiseDue` inserts `practice.reminder` (dedupe `practice:{studentId}:{local date}`,
      params `{count}`) once 19:00 local has passed, when the student has cards due, has not
      practised today, and at least one of their classes has the list with `daily_reminder` on.
      It opens `/learn/flashcards`.
- [x] Tests: the four conditions, each off; the dedupe.

**As built:** `00198` (data model §64). The contract is Quizzivy/sdk#58.

- The param is `count`, the name every other kind uses for a number, and not `due`.
- `count` is all the student has waiting today, new words within the allowance included, over every
  list they can reach. The reminder switch of a class decides only whether the item is written: one
  list with words due and the reminder on is enough.
- The evening runs from 19:00 to midnight on the student's own clock. A student who opens the app
  only after midnight finds no item for the evening that passed.
- The vocabulary module answers whom to remind, through the notifications module's port `Practice`.
- The preferences are eight rows. A settings page opened before the API is updated holds seven, so
  saving it answers 400 until the page is reloaded.

---

### T-R10.7 — Media referenced by lessons and words
**Depends on:** T-R10.2, T-R10.3, T-R10.4
**Touches:** `migrations/00199_create_course_lesson_media_references.sql` (new), `server/internal/modules/media/{repositories/references.go,repositories/retention.go,repositories/delete.go,repositories/replace.go,application/command/delete.go,application/query/{mint_for_student,signed_url}.go,application/ports/ports.go}`, R4's media replace command, `server/internal/core/adapters/media.go`, `server/internal/modules/{vocabulary,courses}/application/query/asset_reach.go` (new), `server/internal/modules/media/application/tests/versionref_test.go`
**Size:** M
**Done when:**
- [x] `create_course_lesson_media_references`: a row for each picture or recording a lesson's `body`
      names, written with the body, as `question_media_references` (`00154`) is for a question's
      prose: `(lesson_id, media_asset_id)`, the composite key onto `media_assets (id, kind)` with
      `RESTRICT`, an index on the asset, and `00113`'s guard. The delete guard, the sweep, the
      usage view and a student's reach read these rows, not the JSON.
- [x] The sweep of retired files (`retention.go`, `namedFile`) counts words, lessons and the rows
      above. Without it, the sweep removes a file a word or a lesson still uses.
- [x] Every insert or update that names an asset on a word, or on a lesson (its media, or an
      asset referenced from its `body`), calls `media.LockForVersionUse` first, so it contends
      with a concurrent delete on the same row. `TestLockForVersionUseSerialisesAgainstDelete`
      gains two siblings, one for a lesson and one for a word, which drive both halves
      concurrently.
- [x] The delete guard counts lessons (not deleted) and words, and `409 MEDIA_IN_USE` names them
      ("{lesson} in {course}", "{word} in {list}"). The usage view (R4) lists them.
- [x] R4's replace re-points words and lessons under the owner filter T-R7.7 gives it for bank
      questions: only words of lists, and lessons of courses, owned by the asset's owner or
      editable by the actor. Other owners' words and lessons keep the old asset, which stays
      served, and the response counts what it left. Published test versions are untouched
      (DG-09); `publish_snapshot_test.go` passes untouched.
- [x] Student reachability: a student may mint a URL for an asset used by a word of a list they
      can reach (T-R10.5), or by a lesson open to them (T-R10.9, including images in its body).
      Media asks through two ports typed as the vocabulary and courses query handlers, wired in
      `core/adapters/media.go`. A draft lesson's asset, a locked lesson's asset and another
      class's course asset answer 404.
- [x] Teacher reachability is the media module's readable-asset definition (T-R7.7), whose
      "referenced by content the actor can read" arm gains words and lessons, including through a
      course share (T-R10.10). The same definition checks every binding on a word (T-R10.4) and on
      a lesson's media and body (T-R10.8a).
- [x] Tests: the two lock races, the guard, the sweep beside a word, a lesson and a picture in a
      body, replace (including another owner's copied word and
      lesson left on the old asset), each reachability case; the media unit tests and the five
      canaries before and after.

**As built:** `00199` (data model §74). T-R10.9 gave students the files of open lessons, and T-R10.10
gave a shared list and a shared course their files.

- The delete answers `MEDIA_REFERENCED`, the code in use since R2, and not `MEDIA_IN_USE`. Its details
  gain `words` and `lessons`. The library row counts both and names those of the file's owner.
- A draft lesson uses a file as a published one does. A word of a deleted list and a lesson of a
  deleted course do not.
- A replacement repoints the words and lessons of the file's owner alone, which is the filter bank
  questions have had since T-R7.7. Those the actor may only edit keep the old file and are counted.
- A word takes its file's lock before it names it, and so does a lesson since T-R10.8a.
- A student plays the recordings of the lists they practise, through the media module's port
  `StudentReach`, and since T-R10.9 the files of the lessons open to them. A file outside that reach
  answers 403, as it did for a test's files, and not 404.
- A teacher reads a file through a word list or a course they can read: their own, one shared with
  them, or a list or a published version that a shared course's published lesson holds (T-R10.10).

---

### T-R10.8a — Course authoring
**Depends on:** T-R10.3, T-R10.4, T-R10.7
**Touches:** `server/internal/modules/courses/` (new: `domain/{course,unit,lesson,outline,commands,errors,repository}.go`, `application/{app.go,command/{create_course,update_course,delete_course,save_outline,add_unit,update_unit,delete_unit,add_lesson,update_lesson,delete_lesson}.go,query/{courses,course,lesson}.go}`, `repositories/{courses,units,lessons}.go`, `http/{courses,units,lessons}.go`), `server/internal/core/wiring/courses.go` (new), `server/internal/core/router/{modules.go,server.go}`, `api/openapi.yaml` (tag `teacher-courses`), generated code, `migrations/00200_grant_maintenance_learn.sql` (new), R5's `server/internal/core/maintenance/anonymize.go`, `server/internal/core/maintenance/tests/retention_test.go`, `server/internal/platform/db/tests/privileges_test.go`
**Size:** L
**Done when:**
- [x] The package comment names the model: a course, owned by a teacher, is units of ordered
      lessons that open by rule, and its progress per student.
- [x] Courses (`content.tests.write`):
      - `GET /teacher/courses?status=&page=` → `{items: [{id, title, level, status, units,
        lessons, classes: [{id, name}], averageCompletion | null, access, owner}], counts:
        {all, published, draft}, page, total}`
      - `POST {title, level?, description?}` → 201, as a draft
      - `GET /{id}` → the course, its `access` and `owner`, and `units: [{id, title,
        releaseRule, releaseOn, lessons: [{id, kind, title, status, minutes, wordCount,
        questionCount, missing: body|media|word_list|test | null}]}]`. `missing` is what a lesson
        still needs before it can be published, and null when it is finished
      - `PATCH /{id} {title?, level?, description?}`
      - `POST /{id}/publish {withFinishedDrafts}` publishes the course, and with the flag its
        finished drafts too, all or nothing; `422 COURSE_HAS_NO_LESSON` when no lesson would be
        published. A published course stays published
      - `DELETE /{id}`: owner only; soft delete; `409 COURSE_ASSIGNED` while a class has it
- [x] Outline: `PUT /teacher/courses/{id}/outline {units: [{id, lessonIds}]}` reorders units and
      lessons, and moves lessons between units, in one transaction under the course row lock.
      The deferrable ordinal uniques absorb the swap. Every existing unit and lesson must appear
      exactly once (`422 OUTLINE_MISMATCH` otherwise).
- [x] Units: `POST /teacher/courses/{id}/units {title, releaseRule, releaseOn?}` (appended);
      `PATCH`, `DELETE /teacher/units/{id}`. Delete removes the unit's lessons, with T-R10.8b's
      detach for test lessons.
- [x] Lessons:
      - `POST /teacher/units/{id}/lessons {kind, title}` → a draft
      - `GET /teacher/lessons/{id}` → the full lesson with `body` and its reference
      - `PATCH {title?, body?, minutes?, mediaAssetId?, wordListId?, testId?, status?, unitId?}`:
        `status` with the fields saves and publishes in one request; a null `minutes` goes back to
        the estimate; `unitId` moves the lesson to the end of another unit of the same course
      - `DELETE`, which closes and detaches its assignments (T-R10.8b) in the same transaction
- [x] Lesson rules:
      - `body` validates as a `semantic_v1` document; its asset references go through T-R10.7's
        lock
      - `mediaAssetId` and every asset referenced from `body` must be a readable asset under the
        media module's definition (T-R7.7, widened by T-R10.7); anything else gives the same
        not-found validation error as a missing asset
      - a reading lesson's `minutes` defaults to its word count at 200 per minute; a video or
        listening lesson's comes from the asset's duration, rounded up
      - `wordListId` and `testId` must belong to the course owner (`422
        LESSON_REFERENCE_NOT_OWNED`), and a test needs a published default version
      - checked under the course row lock
- [x] Writes need owner or an edit grant, and delete needs the owner. Others answer 404, use
      grantees 403. Audited (`course.*`, `course_unit.*`, `course_lesson.*`). Every operation
      joins R2's isolation suite.
- [x] Every operation declares `x-resource` in T-R2.16's per-parameter form, and this PR adds
      the kinds `course`, `unit` and `lesson` to the enum: the path `{id}` (`course`, `unit` or
      `lesson`), the outline body's unit ids (`unit`) and lesson ids (`lesson`), and a lesson's
      `/mediaAssetId` (`media`), `/wordListId` (`word-list`) and `/testId` (`test`).
      `GET /teacher/courses` declares `x-resource-list`.
- [x] R5's ownership transfer moves a user's courses and word lists in the same transaction as
      their tests (the invariant holds after it). Grants whose grantee becomes the owner are
      removed first, as R5 does for tests. R5's data export gains the ten new tables, formula
      escaped.
- [x] D16 anonymisation: `core/maintenance/anonymize.go`'s owner check (R5's "skipping users who
      own classes or content", widened by R7 to question sets) gains `word_lists.owner_id` and
      `courses.owner_id`, counted the way R5 counts its own content tables.
      `grant_maintenance_learn` grants `quizzivy_maintenance` `SELECT` on `word_lists` and
      `courses`, as R5's rule for a widened `cmd/maintenance` command requires, and
      `privileges_test.go` pins it. Down revokes it.
- [x] Tests:
      - unit: the outline validator, minutes
      - integration: CRUD, the owner-only reference rule, publish with and without the finished
        drafts and with none, `missing` for each kind, a lesson moved to another unit and refused
        another course's, the outline move across units, delete refused while assigned, the transfer
      - `retention_test.go`: a disabled account that owns only a word list, or only a course, is
        skipped and counted
      - contract and isolation

**As built** (the server; `00200`, data model §74). The contract is Quizzivy/sdk#60 and
Quizzivy/sdk#61. The assignments a deleted unit or lesson closes and detaches came with T-R10.8b.

- Two refusals were added to the list above. `422 LESSON_INCOMPLETE` answers publishing a lesson, or
  keeping one published, without what its kind needs; `missing` in its details names it. `409
  COURSE_FULL` answers a 61st unit or a 501st lesson; `limit` names which.
- The full lesson answers the minutes its teacher set and the estimate apart, so the editor can show
  both. A row of the outline answers one number: the minutes set, or else the estimate.
- Reading time counts every word of the text, a picture's description included. Flashcard and test
  lessons have no estimate. An estimate stops at 240 minutes, the most a teacher can set.
- A published lesson whose test was deleted is `missing` a test. It can be returned to draft; any other
  change is `LESSON_INCOMPLETE` until it is given another. A list or a file a lesson uses cannot be
  deleted (T-R10.4, T-R10.7).
- A reference belongs to the course's owner, whoever saves it: an Admin cannot put their own list in a
  teacher's course. A missing list and another teacher's answer alike. A test that has never been
  published is `409 TEST_NOT_PUBLISHED`.
- A save that changes nothing writes nothing, is not audited and leaves the course where it stands in
  the list. A lesson's text is audited as changed, never as its words.
- Deleting a course is refused while a class that is not archived has it. An archived class stops no
  deletion and loses the course, as with word lists.
- Every write locks the course, then the lesson, then its list or test, then its files in id order.
  The transfer takes courses, lists, tests and files in the same order.
- The transfer's answer and its audit row count `courses` and `wordLists`. A course or a list also
  keeps its owner in a role that has the teacher workspace, as a question set does. The
  grants a new owner held to a moved course or list go with the transfer since T-R10.10.
- The export's ten files are `word_lists`, `words`, `flashcard_assignments`, `word_reviews`,
  `practice_days`, `courses`, `course_units`, `course_lessons`, `course_classes` and
  `lesson_progress`. No file is named in them: `words.csv` says whether a word has a recording.
- `course_lesson_media_references` is not exported, since the body already holds what it lists.

---

### T-R10.8b — Assigning a course; test lessons as assignments
**Depends on:** T-R10.8a
**Touches:** `migrations/00201_add_course_classes_started_units.sql` (new), `server/internal/modules/courses/{application/command/{add_classes,update_class,remove_class,sync_lesson_assignments,extend_course_windows}.go,application/ports/assignments.go (new),repositories/assignment_sync.go (new),http/classes.go (new)}`, `server/internal/modules/assignments/{domain/commands.go,domain/assignment.go,repositories/write.go,repositories/assignments.go,repositories/student.go,application/query/{list,for_student}.go}`, `server/internal/modules/attempts/{application/ports/lesson_gate.go (new),application/command/start_or_resume.go}`, `server/internal/modules/notifications/repositories/{due.go,weekly.go}`, R7's `server/internal/core/jobs/notify_schedule.go` and `server/internal/core/jobs/tests/notify_schedule_test.go`, `server/internal/modules/timetable/application/query/{calendar,student_week}.go` (R8), `server/internal/modules/dashboard/{application/query/nav.go,repositories/postgres.go}`, `server/internal/modules/gradebook/repositories/{gradebook,reports,grades}.go`, `server/internal/core/wiring/{courses,attempts,assignments}.go`, `api/openapi.yaml` (`Assignment.courseLesson`, the student assignment's `courseLesson`), generated code, [`docs/plan/20-data-model.md`](Plan-20-Data-Model) (the advisory-lock registry)
**Size:** L
**Done when:**
- [x] The classes that have a course (`teaching.assignments.write`), one operation each, as
      T-R10.5 has them for a list:
      - `POST /teacher/courses/{id}/classes {classIds (≤ 50), startsOn, pace}`: the course must be
        published and readable by the actor (owner, grant, or `scope.all`); a class that already has
        it is left as it is
      - `PATCH …/classes/{classId} {startsOn?, pace?}` changes one
      - `DELETE …/classes/{classId}` takes it away from one, after a revoked share too, because the
        class is the actor's
      - each class must be in the actor's class scope, and other teachers' classes are untouched
- [x] A start date moved later, or a pace made slower, closes no unit that was open ("Chương học viên
      đã mở vẫn mở"). `add_course_classes_started_units` adds `course_classes.started_units integer
      NOT NULL DEFAULT 0 CHECK (started_units >= 0)`. `PATCH` writes the number of units the start
      date and the pace had let through by then, never lowering it, and for those units the release
      rules no longer ask about either. The table is empty when the column is added.
- [x] `x-resource` (T-R2.16's form): the three operations declare the path `{id}` (`course`), and
      the body's `/classIds` or the path `{classId}` (`class`), so A's class is substituted into
      each alone.
- [x] `domain.WriteInput` gains `CourseLessonID`, settable only through the port and never through
      the HTTP contract. The courses module declares `AssignmentCreator` and `AssignmentUpdater`
      ports typed as the assignments `Create` and `Update` command handlers (AGENTS: a
      cross-module need is a port typed as the other module's handler).
- [x] `SyncLessonAssignments(courseID)` runs after classes are added or removed, a test lesson's
      publish and a lesson's delete. Under
      `pg_advisory_xact_lock(hashtextextended('course:' || course_id::text, 0))`, the per-course
      key this task adds to [`20-data-model.md`](Plan-20-Data-Model)'s advisory-lock registry (the single-`bigint` key
      space, which never overlaps the registry's `(73819, n)` pairs), for each published test
      lesson and each teacher with classes on the course, it ensures one assignment:
      - `created_by` that teacher, targeting exactly their classes that have the course
      - the test's default version
      - rules from the teacher's `preferences.assignmentDefaults`
      - window from now to now + 365 days, extended by `extend-course-windows` below

      The unique index makes a lost race an idempotent no-op. A teacher with no classes left gets
      their assignment closed early.
- [x] `extend-course-windows` (`courses/application/command/extend_course_windows.go`) is a rule
      of R7's notify scheduler (`core/jobs/notify_schedule.go`), not a `cmd/maintenance` step:
      - it runs under the scheduler's `pg_try_advisory_xact_lock(73819, 42)`, then each course's
        sync key above
      - each course-lesson assignment with fewer than 30 days left, whose course is still
        assigned to one of its teacher's classes, gets `closes_at` + 365 days through the
        `AssignmentUpdater` port (the managed-field 409 below guards the HTTP contract, not the
        port), audited as System
      - its next due time, the earliest such `closes_at` − 30 days, joins the scheduler's
        candidates, so it adds no wake of its own (PR-7)
      - a second run changes nothing; it needs no maintenance-role grant, since it runs as the
        app role
- [x] A course-lesson assignment refuses changes to Test & timing and Window with
      `409 ASSIGNMENT_MANAGED_BY_COURSE`. Extend, close, reopen, Integrity and Results work as for
      any assignment.
- [x] The lesson gate: `attempts/application/ports/lesson_gate.go` declares `LessonGate` typed as
      the courses query handler `LessonOpenFor(studentID, lessonID)`. `StartOrResume` consults it
      only for assignments with a `course_lesson_id`, before creating a new attempt, and answers
      `409 LESSON_LOCKED`. Resume is never refused. It is wired in `wiring/attempts.go`.
- [x] Exclusions (`course_lesson_id IS NULL`) in:
      - the student's assignment lists (R3's `ForStudent`, so Home's Coming up)
      - R4's `MaterialiseDue`
      - R7's scheduler candidates in `due.go` and `weekly.go`: the student's due-soon at close
        − 24 h and − 1 h, the teacher's closing email, and the `after_close` result release
      - R8's `/teacher/calendar` assignment events (opens and closes) and `/app/week` due items
      - R4's dashboard Today, "Closing in 24 h", `takingNow` and `submissions`, and
        `/teacher/summary`'s `liveAssignments` (`nav.go`)
      - R9's gradebook, reports and student grades

      The teacher's Assignments list keeps them, with
      `courseLesson: {courseId, courseTitle, lessonNo}`. The student's assignment detail carries
      `courseLesson: {courseId, lessonId}`, so the intro's back link returns to the lesson.
- [x] Tests:
      - integration: the sync's idempotency under two concurrent calls, the targets after assign
        and unassign, a grantee's own assignment, publish then sync, the managed-field 409
      - `notify_schedule_test.go`: `extend-course-windows` extends at 29 days left, leaves 31
        days alone, leaves a course no longer assigned alone, and a second run changes nothing;
        its next due time is computed
      - the gate: locked start refused, resume allowed, an ordinary assignment unaffected
      - one test per exclusion above, each with an ordinary assignment beside the course lesson
      - the attempts and assignments unit tests, and the five canaries, before and after
        (high-risk areas)

**As built** (the server; `00201`, data model §28 and §74). The contract is Quizzivy/sdk#62.

- `POST …/classes` answers `409 COURSE_NOT_PUBLISHED` for a draft course and `409 CLASS_ARCHIVED` for an
  archived class. All the classes are given the course, or none.
- The courses repository declares the port and calls it in its own transaction (`Assignments`, in
  `repositories/assignment_sync.go`), so a class and its assignments change together or not at all. The
  adapter, `core/adapters/lesson_assignments.go`, runs the assignments module's own Create, Update,
  Reopen and Extend handlers over that transaction. Nobody is notified of an assignment made this way.
- What a teacher's defaults leave unset is what the assignment form starts from: strict, 45 minutes, one
  attempt, the score on submitting, copy and paste blocked, leaving flagged after 3 seconds.
- A teacher's last class leaving closes their assignment and leaves it no class. Giving the course again
  opens it for another 365 days. One a teacher closed by hand stays closed.
- A published test lesson given another test gets a new assignment. The old one is closed and detached,
  and a student who had handed it in keeps the lesson as done, so nothing it had opened closes.
- Deleting a course closes and detaches the assignments of an archived class, the only kind that can
  still have it.
- A detached assignment is an ordinary closed one: it has its papers, and counts in the Gradebook and
  Reports as one a teacher made.
- A class given to another teacher keeps the assignments it has, where its papers are; lessons
  published from then on are delivered by the new teacher. R5's transfer leaves an assignment whose
  lesson the new owner also delivers, since a lesson has one assignment per teacher.
- The gate reads the student's class that starts the course first, archived ones left out, as T-R10.9
  says of every student read. A handed-in paper on any assignment of a lesson finishes it, whichever teacher gave it.
- The extension is `ExtendCourseWindows`, which `core/jobs.WithCourseWindows` runs after each of the
  scheduler's runs, in a transaction of its own under the same key. It uses the Extend handler, whose
  audit row holds the old and the new close. Its file is `extend_windows_rule.go`: a name ending in
  `_windows.go` builds on Windows alone.
- Home's Recent activity and the counts of answers to grade keep course lessons, as Grading does.
- The web names the course and the lesson on the assignments list and on the assignment, and locks its
  timing and window, since Quizzivy/web#290 (T-R11.15): this task had built them in the server only.

---

### T-R10.9 — Learner courses, release rules and progress
**Depends on:** T-R10.8b, T-R10.5
**Touches:** `server/internal/modules/courses/{domain/release.go (new),domain/progress.go (new),application/query/{student,progress,lesson_open}.go,application/ports/sittings.go (new),application/command/complete_lesson.go,repositories/{student,progress}.go,http/{student,progress}.go}`, `api/openapi.yaml` (tag `student-courses`), generated code
**Size:** L
**Done when:**
- [x] `domain/release.go` is a pure function over the course outline, the class's `starts_on` and
      `pace` and `started_units`, the student's completions and "today" in the student's zone. It returns each unit's
      state (`done`, `open`, `locked` with reason `after_unit`, `on_date` or `pace`, and the
      opening date) and each lesson's state (`done`, `current`, `available`, `locked`). It is the
      only implementation: the student reads, the gate and media reachability all call it.
- [x] Completion: stored rows in `lesson_progress`, plus test lessons with a handed-in attempt on
      their assignment for this student. Only published lessons of published courses count. A
      student reaches a course through their classes; with several classes on it, the earliest
      `starts_on` applies.
- [x] Student operations (`learning.take_tests`):
      - `GET /app/courses` → `[{id, title, class: {id, name}, level, done, total, upNext:
        {lessonId, unitNo, unitTitle, lessonNo, lessonsInUnit} | null}]`
      - `GET /app/courses/{id}` → `{id, title, class, teacherName, done, total, units: [{id, no,
        title, state, lockReason, opensOn, done, total, lessons: [{id, kind, title, minutes,
        words, questions, state, isNew}]}]}`. `isNew` marks a lesson published after the student
        had finished its unit, until it is done
      - `GET /app/lessons/{id}` → `StudentLesson {id, course: {id, name}, unit: {no, title}, lessonNo,
        lessonsInUnit, kind, title, minutes, body | null, media: {assetId, kind} | null,
        wordList: {id, words} | null, test: {assignmentId, status:
        not_started|in_progress|submitted|graded, score | null} | null, done, next: {id, title} |
        null}`. A locked lesson answers `409 LESSON_LOCKED {courseId, reason:
        after_lesson|after_unit|on_date|pace, lesson: {id, title} | null, unitNo, afterUnitNo |
        null, opensOn | null}`, which names what comes first, and none of the lesson's content. A
        draft lesson or an unreachable course answers 404.
      - `POST /app/lessons/{id}/complete` for reading, video and listening lessons only:
        idempotent, and returns `{done, total, next}`
- [x] `test.score` appears only when the student's result page would show it (R9's rule).
- [x] Teacher operations:
      - `GET /teacher/courses/{id}/progress?classId=` (`people.students.read`) → `{students,
        averageCompletion, currentUnitForMost, lastActivityAt, needAttention}`, for the actor's
        classes or one of them
      - `GET /teacher/courses/{id}/classes` → `[{class: {id, name}, startsOn, pace, students,
        averageCompletion, needAttention, archived}]`, the actor's classes alone, the archived ones
        last. The three figures are null without `people.students.read`
      - `GET /teacher/courses/{id}/classes/{classId}/students?page=&limit=&attention=`
        (`people.students.read`) → `{items: [{student, done, total, lesson: {id, title} | null,
        reason: not_started|stuck|behind_pace | null, days, unitsBehind}], page, total}`, those
        with a reason first, most days first. Not started: no completion three days after
        `starts_on`. Stuck: the current lesson unchanged for three days or more. Behind pace: the
        expected unit is ahead of the current one
      - `GET /teacher/courses/{id}/preview` (`content.tests.write`) → the student shape with
        every published lesson available and each test lesson's `testId` and default version, for
        R4's test preview
- [x] Tests:
      - unit: `release_test.go` covers each rule, the pace floor, sequential lessons, a date
        rule in the student's zone, a lesson published late before the current one, a start date
        moved later, and an unpublished lesson skipped
      - integration: completions stored and derived, the earliest start across two classes,
        locked 409 with no body and each of its reasons, complete idempotency, the progress reads
        and each reason for attention
      - isolation, and the student cross-class 404 in T-R2.16's two-student pair; `x-resource`
        declares the path `{id}` (`course` or `lesson`) and progress's query `classId` (`class`)

**As built** (the server; no migration). The contract is Quizzivy/sdk#63.

- `getStudentLesson` names its course as `{id, name}`, so the page's back link has a title.
- A unit with no published lesson is neither shown nor numbered, so the numbers a student reads have no
  gap. A unit that waits for the one before it waits for the last unit that has lessons.
- `LESSON_LOCKED` from `startOrResumeAttempt` has no details: the lesson's own page says what comes first.
- A test lesson's `test` is the student's own hold on the assignment that delivers it. It comes from the
  assignments module's `StudentDetail` query behind the port `Sittings`, so a score shows there exactly
  when it shows on the assignment's page. It is null while no assignment delivers the lesson.
- `completeLesson` keeps the first moment. For flashcards and test lessons it answers 400.
- The earliest class decides everywhere: the student's reads, the gate and `getCourseProgress`. Between
  two classes that start on one day it is the one given the course first.
- `getCourseProgress` counts a student of two classes once and leaves archived classes out.
  Its `lessons` gives, for each published lesson in the course's order, how many of those students
  finished it (added for T-R10.13: the approved Course Detail draws it on every lesson row as
  "{done}/{n}"). It comes from the rows already read, so the query count is unchanged.
  `listCourseClasses` and `listCourseStudents` still answer for an archived class, whose
  `needAttention` is 0.
- A day counts against a student from the latest of the class's start, the day the class was given the
  course and the day they joined. Nobody needs a look before the class starts, or with every open
  lesson done.
- `averageCompletion` on the courses list counts handed-in test lessons, as the progress reads do.
- A flashcards lesson that is still locked answers 404 to the practice operations. The lesson's page is
  the one that says why.
- A student's reach to files takes in the open lessons' media, the pictures in their bodies and the
  recordings of their word lists (T-R10.7's box).
- A word list's archived classes stay in its rows, marked `archived`, as the approved Vocabulary page
  draws them. T-R10.4's figures still leave them out.

---

### T-R10.10 — Sharing word lists and courses; transitive access
**Depends on:** T-R10.4, T-R10.8a, R7's sharing module
**Touches:** `migrations/00202_add_content_shares_word_list.sql`, `migrations/00203_index_content_shares_word_list.sql`, `migrations/00204_add_content_shares_course.sql`, `migrations/00205_index_content_shares_course.sql` (all new), `server/internal/modules/sharing/`, R7's share-aware scope predicates, `server/internal/core/adapters/sharing.go`, `api/openapi.yaml` (`ShareKind`), generated code, R2's isolation suite
**Size:** L
**Done when:**
- [x] Each `add_content_shares_*` migration follows the recipe in T-R7.1's `create_content_shares`
      header (`content_shares` stores no owner):
      - `word_list_id uuid REFERENCES app.word_lists ON DELETE CASCADE` (or `course_id uuid
        REFERENCES app.courses ON DELETE CASCADE`), nullable, the FK added `NOT VALID` and then
        validated; no owner column and no composite FK
      - `content_shares_one_resource` replaced with
        `num_nonnulls(test_id, question_set_id, word_list_id) = 1` in the word-list file, and
        `num_nonnulls(test_id, question_set_id, word_list_id, course_id) = 1` in the course file
      - `content_shares_kind_check` replaced with `kind IN ('test','question_set','word_list')`,
        then `kind IN ('test','question_set','word_list','course')`
      - `content_shares_kind_matches` replaced with one equality per kind, `(kind = 'test') =
        (test_id IS NOT NULL) AND (kind = 'question_set') = (question_set_id IS NOT NULL) AND …`
        through the file's new kind
      - each replacement CHECK added `NOT VALID` and then validated

      Down refuses while a share of that kind exists, and otherwise restores the three previous
      CHECKs and drops the column.
- [x] Each `index_content_shares_*` file is `-- +goose NO TRANSACTION`: `CREATE UNIQUE INDEX
      CONCURRENTLY … (word_list_id, grantee_id) WHERE word_list_id IS NOT NULL` (and the course
      twin). Down drops it `CONCURRENTLY`.
- [x] `ShareKind` gains `word_list` and `course`. R7's grant, change, revoke, remove-from-my-list,
      Shared with me and notification paths accept them. Make a copy copies a word list (words
      and audio references), and a course as decided above.
- [x] `GET /teacher/shared-with-me` accepts `kind=word_list|course`, and its `counts` gain
      `wordList` and `course`. The web side is T-R10.22.
- [x] Access on read models: word list and course reads return `access: owner|edit|use` and
      `owner`. A use grant reads, assigns and copies; an edit grant also edits words, units and
      lessons; neither shares further or deletes (D4).
- [x] Transitive access: R7's readable predicate for tests and for word lists gains an arm,
      "used by a published lesson of a course the actor can read". It allows reading and
      assigning (published versions only for tests) and never writing: write predicates are
      unchanged. Media reachability follows (T-R10.7).
- [x] An edit grantee adding a test or flashcards lesson may pick only the owner's tests and
      lists that the grantee can read (the owner-only rule of T-R10.8a).
- [x] The isolation suite gains the shared-course paths:
      - teacher C, with no grant, gets 404 on the course, on its lesson test through the test
        operations, and on its word list
      - teacher B, with a use grant, can read and assign, and gets 403 on writes to the course,
        the test and the list
      - after revocation, B gets 404 on the course, while B's class keeps the course and its
        students can still start an open test lesson
- [x] Tests: the four migrations (up/down/up), including a share whose kind disagrees with its
      column refused; the kinds and counts in Shared with me; copy of a course with a word list and a
      test; the transitive arm; the isolation cases above.
- [x] The four migrations rehearsed on a copy of the production database, before v0.17.0.
      Rehearsed on 2026-12-21 on the VPS, in a throwaway `quizzivy-postgres:18` with no network,
      from `pg_dumpall --globals-only` and `pg_dump -Fc` of production (21 MB, at 00182): all of
      00183 to 00205 ran as `quizzivy_migrate` in 135 ms together, the slowest 14 ms (00183); no
      constraint was left unvalidated and no index invalid. The container and dump were removed.

**As built** (`00202` to `00205`, data model §62). The contract is Quizzivy/sdk#64.

- `visibility.CourseAccess` and `WordListAccess` read grants. `TestVersionsAccess` is new: it is
  `TestAccess`, or `use` for a test that a published lesson of a live course shared with the caller
  holds. Only reading versions, the preview of a version, a new assignment and the files of versions
  ask it. Through a course, a test's draft answers 404 and a write 403.
- The arm starts from a grant. A course's owner owns the lists and the tests of its lessons, or may
  already read them, so ownership needs no arm of its own.
- An edit grantee picks a list or a test for a lesson among the course owner's that they can read
  (`LESSON_REFERENCE_NOT_OWNED` otherwise). What the lesson already held may stay.
- `POST /teacher/word-lists/{id}/copy` copies the words in their order and names the same
  recordings. `POST /teacher/courses/{id}/copy` copies each list and each test its lessons use once,
  in the same transaction. No class, no progress and no grant comes along. Each copy is audited as
  created, and as `share.copied`.
- The copy of a test is of its draft, as a test's own copy is, so whoever copies a course shared with
  them holds the draft of its tests. A copied test has no published version, so a copied test lesson is a
  draft until the test is published. The other lessons keep their status.
- A lesson that names a test without a published version keeps naming it, and its `missing` is `test`.
  Before this, the lesson read as if it had no test, and the next save would have dropped it.
- Word lists and courses have no question count in Shared with me.

---

### T-R10.11 — Learner leak guarantees
**Depends on:** T-R10.5, T-R10.9, T-R10.7
**Touches:** `web/tests/units/contract/openapi-contract.test.ts` (the static walk of every schema reachable from `/app/*`), `web/tests/e2e/payload-leak.live.spec.ts` (E2E 9), `web/tests/e2e/support/live.ts`, `seed/04-dev-e2e.sql`
**Size:** M
**Done when:**
- [x] The static walk covers every schema reachable from the new `/app/*` operations and finds
      none of `isCorrect`, `sampleAnswer`, `acceptedAnswers` or `transcript` at any depth. The key
      list is unchanged.
- [x] E2E 9 seeds a course with each lesson kind and an assigned word list, then walks `/app/courses`,
      `/app/courses/{id}`, every `/app/lessons/{id}`, `/app/flashcards`, the session and a review
      response. It asserts:
      - a test lesson exposes only `assignmentId`, `status` and a released `score`, and its
        questions arrive only through `/app/attempts/*`
      - a locked lesson's response has no `body`, `media` or `wordList`
      - a draft lesson and a draft course are absent
      - another class's course and list answer 404
      - the meaning on a card is present, as the card's back by design
- [x] The PR carries the leak review of each new student operation.

**As built:** the static walk runs in Quizzivy/sdk, where the contract is, and covers every `/app/*`
operation it names, so the new ones came under it as they were added. The seed is Quizzivy/api#173
(with the leak review), E2E 9 and the web's contract pin are Quizzivy/web#241. The seed also holds a
locked unit and a second class with a course and a list of its own.

---

### T-R10.12 — Teacher: Vocabulary and word list
**Depends on:** T-R10.4, T-R10.5, T-R10.10, D4 in production (the AI panel, T-D4.34, and the
`ai` module, T-D4.30 to T-D4.32)
**Touches:** `api/openapi.yaml` (`generateWords`), generated code, `server/internal/modules/ai/{domain/prompts/words.go,application/query/generate_words.go,http/}`, `server/internal/core/router/{ratelimits.go,tests/testdata/permissions.golden}`, `server/tests/isolation_cases_test.go`, `server/internal/modules/ai/application/tests/operations_test.go`, `web/src/features/ai/kinds/vocab.ts` (new), `web/src/features/vocabulary/` (new: `pages/teacher/{VocabularyPage,WordListPage}.tsx`, `components/{WordListCard,WordTable,WordDialog,WordPreview,ImportWordsDialog,NewWordListDialog,PronounceButton,MoveWordsDialog}.tsx`, `api.ts`, `input.ts`, `speech.ts`), `web/src/features/learning/components/{AssignDialog,ClassSettingsDialog,ClassesTable,ClassStudents}.tsx` (new, shared with T-R10.13), `web/src/app/router.tsx`, `web/src/layouts/teacherNav.ts`, `web/src/features/search/CommandPalette.tsx`, `web/src/lib/i18n/locales/{vi,en}.json`, `web/tests/units/vocabulary/` (new), `web/tests/units/contract/teacher-nav.test.ts`
**Reuses:** `CardGrid`, `DataTable`, `Pager`, `BulkActions`, `RowMenu`, `FormDialog`, `ProgressBar`, R4's media picker, R7's share dialog and access banner
**Size:** L
**Drawn on:** `R10 Vocabulary.dc.html`, `R10 Assign And Follow.dc.html`
**Done when:**
- [x] Routes `/teacher/vocabulary` and `/teacher/vocabulary/:id`, lazy, with crumbs "Vocabulary"
      and "Vocabulary › {list}". The Content group gains Vocabulary (`layers`) after Courses, as
      the deck orders them, with `content.questions.write`. The palette gains "Vocabulary".
- [x] Vocabulary: "Vocabulary" / "Word lists students practise as flashcards.", with a search, Import words
      (secondary) and New word list (primary). Cards show level, updated, name, "{n} words ·
      {classes}" (or "Not assigned") and a Mastered bar ("—" when null).
- [x] New word list: Name (required), Level Pre-A1…C2 (DG-62). The same dialog edits both under
      "Sửa thông tin". Import words: the file (CSV or XLSX), the new list's name, filled from the
      file's and editable, its level, and "First row is a header"; then the preview, then the new
      list opens with a toast.
- [x] Word list: header with name and level; Add word, Assign to class (primary), and "…" (Share,
      "Generate from text", "Sửa thông tin", Delete list, whose refusal names the classes and the
      lessons). "Generate from text" shows only while the AI entry points do (`useAiAvailable`).
      Two tabs: "Từ" and "Lớp và tiến độ", the second counting the teacher's classes.
- [x] Progress, on "Từ", only with `people.students.read` and once a class has the list: "{p}%
      mastered on average"; one bar in four parts, "Đã thuộc", "Đang học", "Khó" and "Chưa học",
      from `stats.bands`; legend buttons with their counts, toggles with `aria-pressed` that filter
      the table through `?band=` and reset the page.
- [x] "Lớp và tiến độ": a row per class with how many have not practised this week, the average
      known and the class's settings, and "…" (Edit, "Bỏ giao"); a class opens its students, paged,
      with "Chưa ôn tuần này" as a filter and "Nhắn tin" on each row, which opens the direct
      message.
- [x] "Generate from text" opens D4's AI panel in its `vocab` kind: "Generate words from a text" /
      "Picks the words your students need to understand a passage, with meanings and new example
      sentences."; Text (7 rows, up to 8,000 characters), How many words 8 / 12 / 20, Students’
      level A2 / B1 / B2, Meanings in Tiếng Việt | English. Each suggestion shows the term, its
      part of speech and level as tags, the meaning, and the example as a note; the primary "Add
      {n} to {list}" calls the add-word write once for each accepted word, and a `WORD_EXISTS` is
      counted in the toast, not shown as an error. The panel, its states and its credit note are
      D4's (T-D4.34); this task adds the kind.
- [x] `generateWords` (`POST /teacher/ai/words/generate`, `ai.use`): `{text, count, level,
      meaningLanguage}` → `{items: [{term, partOfSpeech, level, meaning, example}], usage}`. It is
      a suggestion and writes nothing. It runs on the fast tier, reserves 20 credits and settles
      the metered usage (`74d` section G: about 2 credits), takes 10 a minute and 100 an hour per
      actor, answers 501 while the adapter is nil, sends the text, count, level and language and
      nothing else (D20), and has its isolation-suite entry; `permissions.golden` gains the
      operation in this pull request. `operations_test.go` drives it through the fake
      `Completer` and asserts the request holds no name, email or id.
- [x] Table: Word (pronounce button, part of speech), Meaning, Example (from 880 content width),
      "Students know it" (from 600) with a bar in one colour, and "Khó" or "Chưa học" in words;
      "1–10 of {n} words".
- [x] Row menu: Edit, Play pronunciation, Delete. Bulk: Move to list, Reset progress ("Students
      start these words again from the beginning."), Delete ("Students lose their progress on
      them.").
- [x] Word dialog, three ways to add: one word, pasted words, or a file. One word: Word (required),
      Part of speech, Meaning, Example sentence, and Pronunciation (upload or pick audio, R4's
      picker); the dialog stays open for the next. Pasted words and a file show `WordPreview`, with
      each refused row's reason, before anything is added.
- [x] Pronounce: plays the word's audio when present, else `speechSynthesis` with an English
      voice. The button is hidden when neither is available.
- [x] Assign to class: the classes in a list with a search, ticked ones first and the ones that have
      it at the end, marked "Đã giao"; New words a day 5/10/15/20 (default 10) and "Daily reminder
      at 19:00" (on) for the classes being added. Editing one class opens its own settings.
- [x] A use grant hides every edit control and shows Assign to class and "Make a copy". An edit grant shows R7's
      banner ("Changes you make are saved to {owner}'s list").
- [x] States (DG-83): skeletons; "No word lists yet." with New word list; "No words in this list
      yet." with Add word; errors with retry.
- [x] Unit tests: the column drops at 880 and 600 (content width), bars, the progress card's bands
      and legend filters, bulk confirms, use and edit modes, the pronounce fallback, the three
      ways to add and the preview's reasons, a class added without touching another, the Generate button hidden while AI is off, the add of accepted words with one
      duplicate, zod assertions against the generated types.
- [x] Compared with the approved page and the deck's Vocabulary and word list at the five widths, light and dark. Keys
      vi first and listed.

**As built, the server's half** (Quizzivy/sdk#65, Quizzivy/api#174): `partOfSpeech` is `null` for a word
that is none of the five parts, such as a set phrase, and an item's `level` is any CEFR level, since a
text may hold a word above the level asked for. The text is 40 to 8,000 characters. A suggestion that
`addWord` would refuse, or that repeats an earlier one, is dropped. The credits count under `checks` in
the usage card, where the contract already puts word lists. The call was tested through the fake
`Completer` only; the live smoke on a real key is still to do.

The approved pages draw four things that T-R10.4 and T-R10.5 did not answer. They are in the contract
since Quizzivy/sdk#66:

- `Word` and `WordRow` carry `audio`, the recording as a signed file, for whoever can read the list. It is
  `null` when the file is gone, and the page then reads the word with the browser's voice.
- `sharedWith` is on a list and a course, for "Đã chia sẻ · {n}". It counts direct grants, and is 0 for a
  grantee.
- `WordListStats.hardestWord` is the word most of these students last graded `again`, with how many did.
  The first in the list's order wins a tie, and it is `null` when nobody forgot a word.
- `listWordListStudents` and `listCourseStudents` take `q`, a part of the student's name.

**As built, the screens** (Quizzivy/web#242, Quizzivy/web#245, Quizzivy/web#246).

- A class that has the list is marked "Đã giao" in the assign dialog and cannot be ticked, so giving the
  list to another class never changes the first one's settings.
- With one class, "Lớp và tiến độ" opens on its students, and "Bỏ giao" stands beside "Sửa". The approved
  page had no way to it there.
- What T-R10.13 shares is in `features/learning/components/` and names nothing about vocabulary:
  `AssignDialog`, `ClassSettingsDialog`, `ClassesTable`, `ClassStudents` and `ClassSummary`.
  `DialogForm` is in `components/shared/form`.
- "Make a copy" works on the list's own page. From Shared with me it waits for T-R10.22.
- "Tạo từ văn bản" was tested with stubbed answers only. The live smoke on a real key, above, is still to
  do before v0.17.0.

---

### T-R10.13 — Teacher: Courses and course detail
**Depends on:** T-R10.8a, T-R10.8b, T-R10.9, T-R10.10, D4's T-D4.20 (`StickyAside`)
**Touches:** `web/src/features/courses/` (new: `pages/teacher/{CoursesPage,CourseDetailPage}.tsx`, `components/{CourseCard,UnitAccordion,LessonRow,AddUnitDialog,AddLessonDialog,MoveLessonDialog,PublishCourseDialog,CoursePreviewDialog,ProgressAside,NewCourseDialog}.tsx`, `outline/{useOutlineDnd,OutlineSortable}.tsx`, `api.ts`, `input.ts`, `releaseLabel.ts`), `web/src/app/router.tsx`, `web/src/layouts/teacherNav.ts`, `web/src/features/search/CommandPalette.tsx`, `web/src/lib/i18n/locales/{vi,en}.json`, `web/tests/units/courses/` (new), `web/tests/integration/router-chunks.test.ts`
**Reuses:** `CardGrid`, the tabs, `FormDialog`, `ProgressBar`, `Avatar`, R7's share dialog, `@dnd-kit` (already a dependency)
**Size:** L
**Drawn on:** `R10 Course Detail.dc.html`, `R10 Assign And Follow.dc.html`
**Done when:**
- [x] Routes `/teacher/courses` and `/teacher/courses/:id`, lazy. The Content group gains Courses
      (`book-open`), with `content.tests.write`, and the palette gains "Courses".
- [x] Courses: "Courses" / "Units and lessons your classes work through in order."; tabs "All
      {n} · Published {n} · Drafts {n}"; cards with status, level, title, "{u} units · {l} lessons
      · {classes}" and "Average completion". New course: name (required), Level, Short
      description, "Starts as a draft. Add units and lessons, then assign it.", toast "Course
      created as a draft".
- [x] Course detail header: title, status, level, Preview as student, and Assign to class (while
      draft, Publish takes its place, and rests with "Cần ít nhất một bài học đủ nội dung" when no
      lesson is finished), and "…" (Share, "Sửa thông tin", Delete course; "Tạo bản sao" on a shared
      one). Two tabs: "Chương" and "Lớp và tiến độ", the second as T-R10.12's with a course's
      columns.
- [x] Publish: one dialog for the course and its finished drafts, with a switch that is on from the
      start, and the unfinished lessons listed with what each lacks.
- [x] Units as an accordion:
      - number, title and release label ("Open now", "After Unit {n}", "Opens {date}" formatted
        per locale, DG-94)
      - lesson rows: kind tile (Reading `book-open-text` info, Video `circle-play` danger,
        Listening `headphones` warning, Flashcards `layers` accent, Test `file-text` muted),
        title, meta ("8 min", "18 words", "10 questions"), a Draft chip, and "{done}/{n}"
      - "Add lesson" per unit, "Add unit" at the end
      - a row opens the lesson editor; its "…" has Publish, "Chuyển sang chương khác" and Delete
      - a unit's "…" has "Sửa chương" and "Xoá chương", whose confirmation names the lessons and
        what students lose
- [x] Reorder by drag and by keyboard (DG-94): `@dnd-kit` sortable for units and for lessons
      within and across units, saving through `PUT …/outline`, with a rollback and a toast on
      error. `router-chunks.test.ts` keeps `@dnd-kit` inside the teacher graph: the builder's
      assertion is widened to the course detail and still asserts its absence from the student,
      public and entry graphs.
- [x] Add unit: Unit name; Opens (Open now | After previous unit | On a date, default After
      previous unit), with Date when needed. Add lesson: Type (Reading, Video, Listening,
      Flashcards, Test) and Title; it creates a draft and opens the editor.
- [x] Assign course: "Students see it in Learn. Units open by their rules."; the dialog of
      T-R10.12 with Start date and Pace (Self-paced | One unit a week, with the day the last unit
      opens). Editing one class says that units students have opened stay open.
- [x] Preview as student: a dialog, "Lessons in the order students see them.", with kicker "Unit
      {i} · {unit} · {kind}". Reading, video and listening lessons render as the student sees
      them; a test lesson's "Start test" opens R4's test preview.
- [x] The side column, from a content width of 800 (below, after the units): Progress (Students,
      Average completion, Current unit for most, Last activity) and how many students need a look,
      which opens "Lớp và tiến độ" with the filter on
      - it needs `people.students.read`
      - it sits in D4's `StickyAside` (T-D4.20, `74d` row V-02): sticky at 16px, capped at
        `calc(100vh − 88px)` and scrolling inside itself
- [x] Use and edit grants as in T-R10.12.
- [x] States (DG-83): skeletons; "No courses yet." with New course; an empty course ("Add a unit to
      start."); errors.
- [x] Unit tests: release labels in vi and en, the outline payload after a cross-unit drag, the
      keyboard reorder, the rollback, the Publish/Assign swap, the publish dialog's two lists.
- [x] Compared with the approved page and the deck's Courses and course detail at the five widths, light and dark. Keys
      vi first and listed.

**As built** (Quizzivy/web#250, Quizzivy/web#251).

- A unit is dragged by its number, which is its grip: the approved page draws grips on lessons only.
- The bar of students who finished a lesson needed a contract change (Quizzivy/sdk#67, Quizzivy/api#177).
  Where the content is narrower than 520px it takes a line of its own, as on the approved phone.
- What Vocabulary and Courses share (the level field, the class view, its states and dialogs) is in
  `features/learning`. `PreviewWindow`, the builder's preview frame, also frames a published version's.
- The student's lesson parts read their files through `LessonFilesContext`, so a teacher's preview gives
  them the teacher's addresses.
- "Xem như học viên" is in the "…" menu on a phone, as approved.
- Compared at the five widths, light and dark, against the real API. A video was not seen playing: the
  test browser has no H.264.

---


### T-R10.14 — Teacher: lesson editor
**Depends on:** T-R10.13, T-R10.2
**Touches:** `web/src/features/courses/{pages/teacher/LessonEditorPage.tsx,components/{LessonKindFields,VideoField,LessonPreviewDialog}.tsx}` (new), `web/src/features/media/` (R4's picker gains video), `web/src/app/router.tsx`, `web/src/lib/i18n/locales/{vi,en}.json`, `web/tests/units/courses/lesson-editor.test.tsx` (new), `web/tests/e2e/lesson-video.live.spec.ts` (new)
**Reuses:** `ContentEditor`, R4's media picker and upload, `FormDialog`, `ConfirmDialog`
**Size:** M
**Drawn on:** `R10 Lesson Editor.dc.html`
**Done when:**
- [x] Route `/teacher/courses/:id/lessons/:lessonId`, crumbs "Courses › {course} › {lesson}".  The page
      renders in the workspace's page frame (DG-205), like every teacher page.
- [x] The heading is `PageHead`'s detail form: the way back to the course, the status, and a
      line for the kind and the unit. The title is renamed in place, as the test builder's is
      (press it; Enter or leaving the field keeps it; an empty title falls back to an untitled
      label). It is not a field of the form (owner, 2026-11-14). A renamed title is a change
      like any other, saved with Save.
- [x] Per kind:
      - Reading: the body in `ContentEditor`, and Minutes (the estimate, editable)
      - Video: a video from the library or an upload (MP4, up to 95 MB and 30 minutes, with
        progress; a larger file is refused in the browser before it is sent), a
        `<video controls>` preview, and notes in `ContentEditor`
      - Listening: an audio file in the product's `AudioPlayer`, and notes
      - Flashcards: a word list in a `Combobox` (the owner's lists) with its word count
      - Test: a test in a `Combobox` (the owner's tests with a published default version) with its
        question count
- [x] In the heading's actions, at the top of the page (owner, 2026-11-14; this task first said
      a footer): Save (enabled when dirty), Publish, which saves what is on the screen with it, "Xem
      như học viên", which shows the lesson as it stands on the screen, and a "…" menu with "Dừng
      phát hành" and Delete lesson (confirm; for a test lesson the confirm says its assignment closes and results
      stay). The test builder and the bank's Question editor keep theirs there too. A leave
      guard holds unsaved changes. A `422 LESSON_REFERENCE_NOT_OWNED` shows its message.
- [x] Rich editors stay out of learner graphs (the router-chunks assertion is unchanged).
- [x] `lesson-video.live.spec.ts` (live project): uploads a real short MP4, so the sniff and the
      duration probe run on both halves (AGENTS: the live suite is for claims about the two halves
      meeting), and rejects a WebM.
- [x] Unit tests: fields per kind, the title renamed in place, dirty state and guard, publish
      requires a reference, the preview of unsaved changes. Keys vi first and listed.

**As built** (Quizzivy/web#254).

- Under Can edit the test and the word list are shown and cannot be changed: the server takes only the
  owner's, and the contract lists them for nobody else.
- A picture in a lesson's text needs a description, so one marked decorative is saved as "Hình ảnh".
- The upload knows video: its refusals, its length, and `429 UPLOAD_BUSY`, which can be retried with the
  same file. The library dialog can show one kind alone, and a card says when a file is used in a lesson
  or a word. The Media page itself has no video filter yet, and its own upload does not offer video.
- `EditableTitle` is the builder's title, now shared through `PageHead`'s `heading`.
- A lesson that is gone and one that fails to load each have a page the drawing leaves out.
- Every kind was compared at the five widths, light and dark. A video was not seen playing.

---


### T-R10.22 — Teacher: Shared with me gains word lists and courses
**Depends on:** T-R10.10, T-R10.12, T-R10.13
**Touches:** `web/src/features/sharing/pages/teacher/SharedWithMePage.tsx` (R7), `web/src/features/sharing/components/ShareDialog.tsx` (R7), `web/src/features/notifications/kinds.ts`, `web/src/lib/i18n/locales/{vi,en}.json`, `web/tests/units/sharing/`, `web/tests/units/notifications/`
**Size:** S
**Done when:**
- [x] Tabs gain Word lists and Courses, counted from `counts.wordList` and `counts.course`
      (T-R10.10), and the sub-line becomes the deck's full one, which T-R7.17 held back until
      these kinds shipped.
- [x] Open goes to `/teacher/vocabulary/:id` for a word list and `/teacher/courses/:id` for a
      course, in the use or edit mode of T-R10.12 and T-R10.13.
- [x] Make a copy toasts "Copied to your Vocabulary" or "Copied to your Courses".
- [x] `notifications/kinds.ts` routes `content.shared` for both kinds to the same pages.
- [x] The share dialog's explainer copy covers both kinds.
- [x] Unit tests: the tabs and counts, each Open route, both toasts, the bell route. Compared
      with the deck's Shared with me at the five widths, light and dark (T-R10.21). Keys vi
      first and listed.

**As built** (Quizzivy/web#252).

- The bell leads to Shared with me for both kinds, as for a test and a set: `NotificationTarget` names no
  word list or course.
- The share dialog says what each access means for a course.
- Compared at the five widths, light and dark, against the real API.

---


### T-R10.15 — Student: Learn
**Depends on:** T-R10.5, T-R10.9
**Touches:** `web/src/features/learn/` (new: `pages/LearnPage.tsx`, `components/{CourseCard,TodayCard,WordListRow}.tsx`, `api.ts`), `web/src/app/router.tsx`, `web/src/app/modules.ts`, `web/src/layouts/StudentLayout.tsx`, `web/src/lib/i18n/locales/{vi,en}.json`, `web/tests/units/student/{learn,shell}.test.tsx`
**Size:** M
**Drawn on:** `R10 Student Learn.dc.html`
**Done when:**
- [x] `modules.ts` turns Learn on. The top nav and the bottom tab bar gain Learn (`book-open`)
      after Classes, completing the deck's five tabs.
- [x] Route `/learn` (DG-81), a root destination, max width 960, with no tab and no badge: today's
      words, then the courses, then the word lists.
- [x] Today: "{n} words due", split into review and new, "About {m} minutes", and "Bắt đầu ôn",
      which opens the session. With nothing due, the next day with words and how many.
- [x] Courses: cards with "{class} · {level}", title, "Unit {n} · {unit} · lesson {a} of {b}", a
      progress bar with its percentage, and Continue (to the up-next lesson, else the course).
      Finished courses fold into one row.
- [x] Word lists: a row each with the class, the name, what is due and "{known} of {words} known".
- [x] States (DG-83): skeleton; no courses ("No courses yet. Your teacher adds them to your
      class."); no lists; error with retry. Nothing polls.
- [x] Unit tests: the split of what is due, the next day, Continue's target, the finished courses'
      row, the nav with the module flag.
- [x] Compared with the approved page and the deck's `learn` at the five widths, light and dark. Keys vi first and
      listed.

**As built** (Quizzivy/web#243).

- A part the student has nothing in is not drawn. With neither a course nor a list, one sentence says who
  adds them.
- A list's row starts a session only while some of its words are due; otherwise it is text.
- "Today's words" leaves out a part that is zero, and the card also names the days practised in a row and
  the week.

---

### T-R10.16 — Student: Course and Lesson
**Depends on:** T-R10.15
**Touches:** `web/src/features/learn/{pages/{CoursePage,LessonPage}.tsx,components/{UnitCard,LessonStateRow,LessonBody,MarkDoneBar}.tsx}` (new), `web/src/app/router.tsx`, `web/src/lib/i18n/locales/{vi,en}.json`, `web/tests/units/student/{course,lesson}.test.tsx` (new)
**Reuses:** `ContentView`, the student result score display
**Size:** M
**Drawn on:** `R10 Student Learn.dc.html` (the course), `R10 Student Lesson.dc.html`
**Done when:**
- [x] `/learn/courses/:id` is a detail route (`handle.detail`: "Course", back to
      `/learn`), max width 820. It shows the back link "Learn" from 768, "{class} · {teacher}",
      the title, and "{done} of {total} lessons" with a bar.
- [x] Unit cards: the number badge (success when complete, lime when open, a lock when locked);
      meta "Completed", "{a} of {b} lessons done", "Opens after Unit {n}" or "Opens {date}". Finished and closed units
      are folded, and a closed one unfolds to its lessons, all closed.
- [x] Lesson rows: a state dot (a success check when done; a lime play ring on a lime row with the
      "Up next" pill when current; hollow otherwise), the kind icon and meta. A locked lesson
      gives the toast "Finish the lessons before this one first" (or "Opens {date}"). "Mới" marks a lesson that came after the student had finished its unit.
- [x] `/learn/lessons/:id` is a detail route ("Lesson", back to its course), max width 720.
      It shows one neutral pill "{kind} · {n} min", the h1, "Unit {n} · lesson {a} of {b}", and:
      - reading: `ContentView`, whose pictures open in the product's `MediaViewer`
      - video: `<video controls preload="metadata" playsinline>` from a signed URL, then the
        notes; one line and "Thử lại" when it cannot play
      - listening: the product's `AudioPlayer`, then the notes
      - flashcards: "Practise these {n} words", opening the session with `lessonId`
      - test: the status, the score when released, and "Start test", opening
        `/app/assignments/:assignmentId`, whose intro links back to the lesson
- [x] The sticky "Mark as done" (reading, video, listening) gives the toast "Lesson done · {done}
      of {total}", then turns into "Next: {title}", or "Về khoá học" after the last. A `409
      LESSON_LOCKED` opened by URL shows the reason and a button to the lesson that comes first, or
      to the course.
- [x] States (DG-83): skeletons; errors with retry.
- [x] Unit tests: each unit state and reason, the toasts, mark as done, the next link, locked by
      URL, back targets at `viewport("phone")`.
- [x] Compared with the approved page and the deck's `course` and `lesson` at the five widths, light and dark. Keys vi
      first and listed.

**As built** (Quizzivy/web#247).

- A closed lesson is text: it cannot be pressed and gives no toast. Its unit says what it waits for, and a
  row says so itself when it waits for the lessons before it.
- A lesson or course that is not the student's is the product's 404 page.
- A picture, a video or a recording whose address has run out is renewed once without a word, and a video
  goes on from where it stopped.
- `MediaViewer` takes a file with no sender and no download.
- The pages were looked at from 360 to 1280, and at 1440 with T-R10.21: an 820px column for the course,
  720px for a lesson.

---

### T-R10.17 — Student: Flashcards session
**Depends on:** T-R10.5
**Touches:** `web/src/features/learn/{pages/FlashcardsPage.tsx,components/{Flashcard,GradeButtons,SessionDone}.tsx,useReviewQueue.ts}` (new), `web/src/app/router.tsx`, `web/src/lib/i18n/locales/{vi,en}.json`, `web/tests/units/student/flashcards.test.tsx` (new)
**Size:** M
**Drawn on:** `R10 Student Learn.dc.html`
**Done when:**
- [x] `/learn/flashcards?list=&lesson=` is a detail route ("Flashcards", back to Learn, or to
      the lesson when `lesson` is set), max width 560.
- [x] Progress "{done} done · {left} left".
- [x] Card (radius 18):
      - "Từ mới" on a word the student has never been shown
      - front: part of speech in italics, the term at 34px, "Tap to see the meaning · or press
        Space", and the Listen pill (the word's audio, else speech synthesis, else hidden)
      - back: the meaning, and the example in quotes
- [x] Before the flip, one button stands where the grades will be and turns the card. Grade buttons
      after it, "Quên", "Khó", "Nhớ", "Dễ": Again (danger-soft), Hard, Good, Easy (success-soft), each with
      the server's preview interval ("< 1 min", "1 day", "3 days", "1 week", or the computed
      one). Keys 1–4 after the flip; Space flips.
- [x] Again puts the card back three cards later (or last).
- [x] The last grade can be undone. It waits in the page and is sent, with its client `reviewId`,
      when the next one is given, when the session ends, and when the page is hidden or left (a
      request with `keepalive`). A failure retries in order with backoff and a quiet "Not saved
      yet" line, and the done screen waits for the queue.
- [x] Done: "Done for today", "{n} words reviewed. {m} needed another look. Next review {when}.",
      and "Back to Learn"; with words still due, "Continue" as well.
- [x] Under `prefers-reduced-motion` there is no flip animation. The card is a button with
      `aria-pressed` for the flipped state, and the back is announced politely.
- [x] States: skeleton; "Nothing due" (for a direct URL); error.
- [x] Unit tests: the key map, requeue after Again, a replay after a failed post keeps its
      `reviewId`, undo sends nothing, the held grade sent when the page is hidden, reduced motion, the done summary.
- [x] Compared with the approved page and the deck's `flash` at the five widths, light and dark. Keys vi first and
      listed.

**As built** (Quizzivy/web#244).

- Z takes the last grade back and R reads the word, besides Space and 1 to 4.
- The end lists the words forgotten on the way. After one list's words, it offers the ones still due in the
  others.
- A grade the server refuses, since the word or its lesson is gone, is dropped, so it does not hold back the
  rest. Grades are never sent once another person has signed in on the page.
- A list or lesson no longer open to the student says so and leads back.

---

### T-R10.18 — Student: Home practice card and the reminder switch
**Depends on:** T-R10.5, T-R10.6
**Touches:** `web/src/features/assignments/pages/StudentHomePage.tsx`, `web/src/features/learn/components/PracticeCard.tsx` (new), R3's student Settings page (Notifications), `web/src/lib/i18n/locales/{vi,en}.json`, `web/tests/units/student/home.test.tsx`
**Size:** S
**Drawn on:** `R10 Student Learn.dc.html` (Home's card), `R10 Practice Reminder.dc.html`
**Done when:**
- [x] Home shows the Practice card when the student has any assigned list:
      - the layers tile, "{n} words to review", "{list} · about {m} min" (or "from {k} lists")
      - the Monday-to-Sunday strip: practised days lime, today in the border colour, future days
        muted; tooltips "Practised" and "Today"
      - it opens the session, `/learn/flashcards`
      - on a phone it stands above the recent results
      - with nothing due: "All caught up" and the next review day
- [x] Recent results and Practice sit side by side at a container width of 820 or more (1.4fr /
      1fr), as R3 deferred until Practice exists.
- [x] Student Settings › Notifications gains "Nhắc ôn từ hằng ngày" (R4's switch pattern), whose hint
      says it stays in the app (DG-82).
- [x] Unit tests: the card with and without lists, the strip, the split at 820, the switch.
      Compared with the deck's Home at the five widths, light and dark.

**As built** (Quizzivy/web#248).

- The card is not drawn for a student with no words, nor when the words did not load.
- The line under the student's switches said that every switch that is on also sends an email. It now ends
  "trừ lời nhắc ôn từ", since this one does not.

---

### T-R10.19 — Volume seed and query review for Learn
**Depends on:** T-R10.9, R9 T-R9.10 and T-R9.11
**Touches:** `seed/volume/volume.sql`, `server/tests/perf_flow_test.go`, `docs/perf/explain-<date>.md`, [`docs/plan/50-nfr-registry.md`](Plan-50-NFR-Registry)
**Size:** S
**Done when:**
- [x] The volume seed gains 60 word lists (3,000 words), flashcard assignments, 120,000
      `word_reviews`, 100,000 `practice_days`, 12 courses (60 units, 300 lessons), course
      classes and 50,000 `lesson_progress` rows.
- [x] p95 budgets at volume: `/app/flashcards` < 150 ms, the session < 150 ms, a review < 100 ms,
      `/app/courses/{id}` < 150 ms, `/app/lessons/{id}` < 100 ms, course progress < 300 ms,
      word list stats < 300 ms. Statement counts are fixed. The capture is committed.
- [x] Any index added is in its own `NO TRANSACTION`, `CONCURRENTLY` file.

**As built** (Quizzivy/api#176; no contract change and no migration).

- Eight of the sixty lists are the Admin's and the rest the Teachers'. Eight of the courses are the
  Admin's, shared with every teacher and followed by every class, since 50,000 finished lessons do
  not fit in the classes of twelve separate owners.
- The test lessons bring about 150 assignments and 5,000 papers of their own, on top of the seed's
  900 and 24,000. The seed's checks on those leave a course's out.
- The practice session's statement counted a list's words met today once for each word not met yet,
  and its generic plan read every student's reviews. It now counts once for each list and is
  planned for its student (`db.CustomPlan`). Side by side it went from 71 ms to 7 ms for a student who
  has met few words.
- No index was added.

---

### T-R10.20 — Docs
**Depends on:** the tasks whose behaviour each part describes
**Touches:** [`docs/quizzivy-spec-v0.3.md`](Spec-v0-3) (§7, §8, §9, §11, §13, §15; version bumped per §18), [`AGENTS.md`](Agent-Working-Rules), [`docs/plan/20-data-model.md`](Plan-20-Data-Model), [`docs/plan/30-risks.md`](Plan-30-Risks), [`docs/plan/40-open-items.md`](Plan-40-Open-Items), [`docs/plan/70-redesign-overview.md`](Plan-70-Redesign-Overview), [`docs/setup/dns.md`](Setup-DNS) (the Cloudflare body limit now binds video uploads)
**Size:** S
**Done when:**
- [x] Spec: §7 word lists, courses and lessons; §8 the teacher screens with their rules
      (scheduler, known, release rules, the owner-only reference rule, transitive access); §9 the
      student's Learn, Course, Lesson and Flashcards; §11 video as a media kind with its limits;
      §13 and §15 the tables and operations. The "Availability: R10" lines are flipped.
- [x] AGENTS.md:
      - the repository map gains `modules/{vocabulary,courses}` and `features/{vocabulary,
        courses,learn}`
      - the high-risk paragraph adds that anything inserting a media reference on a word or a
        lesson must call `media.LockForVersionUse` first, naming the two new race tests
      - a note that `StartOrResume` consults the lesson gate only for course-lesson assignments
- [x] [`20-data-model.md`](Plan-20-Data-Model) is complete for R10, with its deviations. [`30-risks.md`](Plan-30-Risks) gains the
      lesson-gate risk and its tests. [`40-open-items.md`](Plan-40-Open-Items) holds this file's open items. The R10 row
      in 70 §2 is marked shipped at release.
- [x] Every PR that changed behaviour earlier in the release already changed its own lines; this
      task checks the set.

**As built** (Quizzivy/docs#77, Quizzivy/api#179, and the Courses rows with T-R10.13, T-R10.14 and
T-R10.22's notes). The R10 row of 70 §2 is marked shipped by the release PR, so its box waits for it.

---

### T-R10.21 — Browser verification against the deck
**Depends on:** T-R10.12 … T-R10.18, T-R10.22
**Touches:** `seed/NN-dev-learn.sql` (new, development only, numbered at merge), `web/tests/e2e/fixtures/` (a short MP4 for development)
**Size:** M
**Done when:**
- [x] The development seed holds the deck's shapes (`seed/16-dev-learn.sql`, Quizzivy/api#178):
      - the five word lists with the travel words and the environment cards
      - the four courses, with "IELTS Reading Foundations" carrying the deck's four units (one
        done, one open, one after Unit 2, one on a date) and a lesson of every kind
      - two classes with the course at different starts
      - students at different points, including one per falling-behind reason
- [x] Every new route is compared with `design-deck` on 5175 at 360, 768, 1024, 1280 and 1440,
      light and dark: `/teacher/vocabulary(/:id)`, `/teacher/courses(/:id)`, the lesson editor,
      `/learn`, `/learn/courses/:id`, `/learn/lessons/:id` (each kind),
      the flashcards session (front, back, done), Home with Practice, and
      `/teacher/shared-with-me` with its Word lists and Courses tabs. The dev server is
      confirmed fresh, and sizes are measured with `getBoundingClientRect`.
- [x] Deviations are fixed in the owning task's branch or filed as issues. Vite and the API are
      stopped afterwards.

**As built** (Quizzivy/web#238, Quizzivy/web#256, Quizzivy/web#257).

- The pass ran the API from `work/redesign-r10` (6eb2d382) on its own database and bucket, every video
  key holding `lesson.mp4`, and a fresh Vite on 5185/5186. The deck was served from the docs
  worktree, not on 5175. Headless Chromium shot each route at the five widths, light and dark, and
  measured `main` and `h1` with `getBoundingClientRect`; no page overflowed sideways.
- One deviation was found: the student's Learn item was not lit on a course, a lesson or the
  flashcards. Fixed in web#256. The Media page held no videos; that was web#255, fixed in web#257.
- Headless Chromium has no H.264, so a video was also played in a real browser: a student's video
  lesson ran at 640×360 from 0:00 to 0:07, and the Media page's video cards played.
- Left as they are, with no issue: the seed's data differs from the deck's example (no "Từ mới"
  chip on a due word, one day in the week row); "hôm qua" is lower case mid-sentence, from the
  product's date helper; the teacher shell keeps its sidebar at 768.

---

## Release checklist

- [x] Every task is ticked on `work/redesign-r10`. `develop` is merged into it, and verification
      is re-run after that merge.

      `develop` held nothing the work branches lacked, so T-R10.21's pass on api 6eb2d382 ran on the
      tree that went into `develop` (api#180, web#258, docs#81).
- [x] Every CI step runs locally, in order, judged by exit code (70 §8.1):
      - `make lint`, `make gen-check`
      - `make test-api` (after `docker compose up -d db minio`), and goose up/down/up
      - `pnpm lint`, `pnpm typecheck`, `pnpm format:check`
      - `pnpm test:unit`, `pnpm test:integration`, `pnpm build`
      - `pnpm e2e`, `pnpm e2e:content`
      - `pnpm e2e:live`, required because media, take-test (the lesson gate) and the leak walk
        changed; it includes `lesson-video.live.spec.ts`
      - `node scripts/check-design-deck.mjs`

      Run on api 6eb2d382 and web c2ae447c, all exit 0 but two known environment gaps: the api
      integration tier's CI-provisioned tests (`TestGradingQueueConcurrentGradeAndFreshRefetch`, the
      `TestText…` imports) and the e2e tier's two fixture-lifecycle tests need CI's third store, and
      pass there (run 50431873125). `pnpm e2e:live` ran on GitHub (run 50432531151: 36 passed, one
      flaky, web#253). The design-deck check left web's CI in web 4be1985f, so it is not run.
- [x] The perf job is green on the release commit, and its capture is committed.

      Run 50774560262 on api `main` a68c1adf ("Query review at volume" green, 2026-12-21). Its
      EXPLAIN capture is kept as that run's artifact, as `perf.yml` does since R9, not committed.
- [x] The five canaries pass, and their files are untouched against `develop`. The two new lock
      race tests pass.
- [x] Security: the isolation suite (with the shared-course paths) passes; E2E 9 passes with its
      key list unchanged; no public operation was added.

      49 operations are new since v0.16.5 and none is public. `payload-leak.live.spec.ts` only gains
      the R10 test; its key list is the same.
- [x] Every migration of the release is rehearsed on a copy of the production database, including the enum
      addition, the maintenance-role grant, the three `CONCURRENTLY` indexes and each
      `VALIDATE`. The timings go in the release PR.

      2026-12-21, on the VPS, in a throwaway `quizzivy-postgres:18` with no network, restored from
      a dump of production (21 MB, at 00182) and migrated as `quizzivy_migrate`: 00183–00205 all
      ran, about 135 ms in all, the slowest 00183 at 13.75 ms. No constraint was left unvalidated
      and no index invalid. The container and the dump were removed.
- [x] The deploy window is outside exam windows (query production assignments). The API and the
      worker run the same binary.

      2026-12-21 15:54 +07: no assignment open, no live attempt, none closing within 7 days. After
      the deploy both containers ran `quizzivy-api:a68c1adf`.
- [x] Deploy and smoke:
      - Thuong's go, then `release/0.17.0` → `main`
      - deploy the API (the release command migrates), then Pages
      - smoke `/healthz`, `/livez`, and sign-in as each role
      - in the owner's test class: create a word list and assign it; create a course with a
        reading, a video (upload a short MP4), a flashcards and a test lesson; assign it; as a
        student, finish it and review the cards
      - upload an MP4 just under 95 MiB through `api.quizzivy.com`, so Cloudflare's body limit
        and the raised deadlines are exercised on the real path, then delete it
      - back-merge to `develop`, and tag `v0.17.0`

      2026-12-21, on Thuong's "Release v0.17.0": sdk#68, api#181, web#259, docs#82, tags and
      back-merges (sdk#69, api#182, web#260, docs#83). Migrations at 00205, `/healthz` and `/livez`
      200, every host on 0.17.0 (build 268f6d2f), SDK `latest` 0.17.0. Smoke in Thuong's own
      signed-in sessions, class "[Thử] Lịch R8 v0.15.0": a word list and a course "[Thử] Smoke
      v0.17.0" with a video lesson (`lesson.mp4` uploaded through the API) and a flashcards lesson,
      published and assigned; the student played the video from R2, finished both lessons and
      reviewed the cards; the teacher saw 2 of 2 lessons and 1 of 3 words known. The reading and
      test lessons were not made in the smoke (both run in the live E2E). The upload near 95 MiB was
      skipped at Thuong's choice: the browser tool takes files up to 10 MB and this machine has no
      ffmpeg.
- [x] Release notes, vi first:
      - Vocabulary and flashcards, with how the review intervals work
      - courses and lessons, and how units open
      - video uploads (MP4, up to 95 MB and 30 minutes, not converted)
      - test lessons appear under Assignments and in Grading, not in the Gradebook
      - sharing word lists and courses, and what a course share lets a colleague do
      - the daily practice reminder, and how to turn it off

      Written vi first, then English, and handed to Thuong on 2026-12-21 (the product keeps no
      release-notes page).
- [x] T-R10.20's docs are in the release.

## Open items

- **DG-94, DG-95.** Closed on 2026-12-18: the seven approved pages draw the lesson editor, publishing,
  a unit's menu, every kind of lesson for a student, and a word's recording.
- **DG-90.** Word lists and courses open the product's share dialog from their "…" menus, as the
  approved pages draw.
- **O-R10.1 — Video limits (Thuong).** 95 MiB, 30 minutes, MP4 only, and one upload at a time are
  this file's defaults. The 95 MiB comes from Cloudflare's 100 MB request-body limit on the Free
  plan in front of `api.quizzivy.com` ([`docs/setup/dns.md`](Setup-DNS)); it holds about 13 minutes of 720p at
  1 Mbit/s. Longer recorded lessons need one of: presigned direct upload to R2 (outside v1,
  [`15-phase-5.md`](Plan-15-Phase-5)), an upload host that Cloudflare does not proxy, or a Cloudflare plan with a
  larger body limit. Each changes the edge, the cost or the security posture, so Thuong chooses.
  Default: 95 MiB through the proxied route, revisited with real usage.
- **O-R10.2 — Course test lessons in the Gradebook.** They are kept out of Insights (O-R9.2).
  Default: out.
- **O-R10.3 — Listening scripts.** A listening lesson has notes but no separate script, so no
  field collides with E2E 9's `transcript` key. If teachers want a revealable script, it needs a
  name, a review rule and a leak-test change. Default: none; the teacher writes it in the notes.
- **O-R10.4 — Levels as ranges.** The deck's fixtures show "B1–B2" on course cards; lists and
  courses store one level, as the dialogs draw. Default: one level.
- **DG-83.** The empty, loading and error states of every new screen ship from deck primitives
  and are listed for sign-off.


---
<sub>Generated from [`docs/plan/80-r10.md`](https://github.com/Quizzivy/docs/blob/develop/docs/plan/80-r10.md) in Quizzivy/docs. Edit that file in its repository; changes made on this page are overwritten.</sub>
<!-- generated by scripts/wiki/build.py; edit the source file in the repository -->
