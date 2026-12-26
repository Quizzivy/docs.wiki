# Quizzivy — Frontend Portal & Data Model Specification

## Sections

- [1. Product context](Spec-01-Product-Context)
- [2. Tech stack](Spec-02-Tech-Stack)
- [3. Repository layout](Spec-03-Repository-Layout)
- [4. Naming and branding](Spec-04-Naming-and-Branding)
- [5. Auth](Spec-05-Auth)
- [6. Class join codes (self-signup)](Spec-06-Class-Join-Codes)
- [7. Domain model (frontend types)](Spec-07-Domain-Model)
- [8. Screens & routes — teacher (`/teacher/*`)](Spec-08-Screens-and-Routes-Teacher)
- [9. Screens & routes — student and public](Spec-09-Screens-and-Routes-Student-and-Public)
- [10. Integrity monitoring (proctoring-lite)](Spec-10-Integrity-Monitoring)
- [11. Audio / listening questions](Spec-11-Audio-Listening-Questions)
- [12. Design guidelines](Spec-12-Design-Guidelines)
- [13. Database design (PostgreSQL 18)](Spec-13-Database-Design)
- [14. Testing & definition of done](Spec-14-Testing-and-Definition-of-Done)
- [15. API surface](Spec-15-API-Surface)
- [16. How it was delivered](Spec-16-How-It-Was-Delivered)
- [17. Decisions taken inside the answers — worth a second look](Spec-17-Decisions-Taken-Inside-the-Answers)
- [18. Working agreement for the AI agent](Spec-18-Working-Agreement-for-the-AI-Agent)

## About this document

**Version:** 1.3 · **Owner:** Thuong · **Audience:** AI coding agent + future contributors
**Scope:** the web app (the teacher's, the Admin's and the student's consoles), the landing site, the rules the Go server enforces for them, and the PostgreSQL data model. The API contract is `api/openapi.yaml`, published from `Quizzivy/sdk`; §15 says what its operations are for, and where the two differ the contract wins and §15 is corrected.

**Changes since v1.2**

v1.2.2, marking beside late answers, and one name for a test.

- Quizzivy/web#313 §5.2 §9 A sign-out removes only that student's unsent answers from the browser. Another student's stay until that student is back; past seven days they go when somebody else signs in or out there.
- Quizzivy/api#209 §9 A mark counts only for the answer it was given to. When a late answer is accepted in its place first, the save is refused and the teacher's page reads the answer again, without the mark. The comment they typed stays, unless the late answer was given one already.
- Quizzivy/sdk#70 §8 The activity log and the data export say "đề thi" for a test, as the rest of the app does.
- Quizzivy/web#287 §8 A question's title in a list, an outline or a search result is plain text, without its Markdown marks.
- Quizzivy/web#329 §8 In the grading queue a notice stays clear of the card's buttons. One of them asks for Save & next and used to lie on it.

**Changes since v1.1**

v1.2.0, telling of what fails in silence ([`docs/plan/82-after-v1.md`](Plan-82-After-V1), *Running the service*).

- T-OPS.3 (Quizzivy/infra#42) §8 §13.8 The Admin Overview says how many addresses email does not reach, names the newest with what its message was for, and opens that account.

**Changes since v1.0**

v1.1.0, the first five tasks for the pilot with one class ([`docs/plan/82-after-v1.md`](Plan-82-After-V1)).

- T-V11.4 (Quizzivy/api#191) §8 §9 §13.3 §15 A teacher who moves, cancels, restores or adds a session, or changes a repeating one, chooses whether to tell the class and may add a short note. The class is told in the app at once and in one email ten minutes after the first change.
- T-V11.5 (Quizzivy/api#192) §8 §9 §13.3 §15 The notices that come with time are written for everyone, not only for the person who opens the app. A test that opens is emailed. Eleven switches instead of eight, and a notice opens the thing it is about. `join_codes.rotated` leaves the contract.
- T-V11.14 (Quizzivy/api#193) §8 §9 §13.3 §15 A student is told when a test's dates move, when it is reopened or deleted, when they missed it, when they get more time, a reset or a voided attempt, when a mark changes, when a class gets a course and when a teacher adds them to a class or removes them. At most three notification emails a day reach a student; the rest come in one the next morning.
- T-V11.8 (Quizzivy/api#187) §8 §11.1 §11.2 §11.3 §11.6 A recording may be 95 MB and 45 minutes. Its link lasts as long as it plays, a link renewed in the middle of a play neither stops it nor spends another, and the assignment wizard says when a test's recordings outlast its time limit.
- T-V11.2 (Quizzivy/web#268) §8 §9 §13.3 §15 An answer typed offline that reaches the server after the paper's time ran out is kept beside the marks instead of being dropped. The student is told which questions it concerns, and a teacher who may grade reads the answer with its times and may let it count, which is audited.

**Changes since v0.129**

R11, v1.0.0 ([`docs/plan/81-r11.md`](Plan-81-R11)): the hardening before 1.0, and this document read against what runs.

- Quizzivy/web#4 §5.2 §5.4 A sign-out signs out the browser's other tabs of that host, once the server has answered it.
- T-R11.2 §5.9 The landing site has a picture for when its link is shared, and the app's two hosts answer `X-Robots-Tag: noindex`.
- T-R11.10 §6.5 §14 Every limit is driven past each of its windows by a test, which found `Retry-After` rounded down; it is rounded up. What each open operation tells a stranger is written down in a file a test compares.
- T-R11.11 §12 §14 Every page is scanned against WCAG 2.2 A and AA in both themes, and an attempt, a flashcards session, the gradebook and the Landing are walked by keyboard alone.
- T-R11.12b §2 §14 Each route has a budget for the JavaScript it downloads.
- T-R11.13 T-R11.15 §8 §9 §12 The Vietnamese strings were read through and corrected, and every route was opened at 360 and 1280 px loaded, loading, failing and empty: a date in another year names its year, a score takes a comma, a course's tests name their course in the assignments list, and every page names the browser's tab.
- T-R11.16 to T-R11.23 §5.4 §6.2 §8 §9 §12 Eight changes from the review of the design before 1.0 (Quizzivy/web#291): a page that did not load says why, a page change shows at once, something removed says so inside the app, a new test opens ready to write in, an answer is graded on one card, Home says what today holds, a class's page leads to its work, and six gaps in signing in and joining are closed.
- T-R11.14 The document read against the code and the contract. Written in: the four addresses (§2, §4), the consultation requests on the Landing, in the Admin console and in the database (§6.5, §8, §9.1, §13.3, §15), the Landing's type scale and breakpoints (§12), the operations of the contract §15 had left out, and the releases as they shipped (§16). Corrected: what the text still called pending, not yet enabled or for a later release and has shipped (§1, §7, §11.5, §12, §16), the repository's layout (§3), and where the nightly sweep runs (§13.3).

**Changes since v0.128**

R10, Learn ([`docs/plan/80-r10.md`](Plan-80-R10)): word lists and flashcards, courses and lessons, and video as a media kind.

- T-R10.1 T-R10.3 T-R10.7 T-R10.8a T-R10.8b T-R10.10 §13.3 The ten Learn tables, `assignments.course_lesson_id`, and the word list and the course as two more kinds of `content_shares` (`00183` to `00205`, [`docs/plan/20-data-model.md`](Plan-20-Data-Model) §62 and §72 to §74).
- T-R10.2 §11.6 Video is a media kind: MP4, at most 95 MiB and 30 minutes, one long upload at a time.
- T-R10.4 T-R10.5 §7 §7.4 §15 Word lists, words, their import, their classes, and the review schedule: when a word is known, how a word is going, the day's new words and the days in a row.
- T-R10.6 §13.3 §15 The daily practice reminder, an eighth switch, in the app only.
- T-R10.8a T-R10.8b T-R10.9 §7 §7.5 §15 Courses, units and lessons of five kinds, the release rules, the lesson gate on `startOrResumeAttempt` (`409 LESSON_LOCKED`), progress, and who needs a look. A test lesson is delivered as an assignment that the course manages and that stays out of Coming up, the calendar and Insights.
- T-R10.10 §8 §15 Word lists and courses are shared and copied as tests and question sets are. A course shared with a teacher lets them read and assign what it uses, never edit it.
- T-R10.13 T-R10.14 T-R10.22 §8 The teacher's Courses, a course's units, classes and progress, the lesson editor, and word lists and courses in Shared with me.
- T-R10.12 §8 §15 The teacher's Vocabulary pages, and "Tạo từ văn bản" (`generateWords`), which asks the AI assistant for words from a text.
- T-R10.15 T-R10.16 T-R10.17 T-R10.18 §9 The student's Learn, Course, Lesson and Flashcards pages, and the Practice card on Home.
- Quizzivy/web#255 §8 The Media library holds videos as it holds audio and images: a Video tab, a video kind in its upload (MP4, at most 95 MiB and 30 minutes, sent again when the server is busy with another video), a video's own limits when it is replaced, its storage beside audio and images, and a card that shows its first frame and plays it. "Choose from Media" filters on Video, and where a question or a word picks a file it offers no video.

**Changes since v0.127**

Attachment previews (Quizzivy/web#222, the approved proposal `Message Attachment Preview.dc.html`, decided by Thuong on 2026-12-17 with every default).

- Quizzivy/web#222 §15 `MessageAttachment.preview` is `{width, height}` (each 1 to 640) or null, always present: the size of a JPEG the server made from a PNG or JPEG, never cropped, at most 640 pixels on its long side, upright and laid on white. `getStaffMessageAttachmentUrl` and `getStudentMessageAttachmentUrl` take `variant=original|preview` (default `original`): `preview` signs that JPEG as `{name}-preview.jpg`, for the same readers, and answers 404 when the file has none; an unknown variant answers 400 (Quizzivy/sdk#51, Quizzivy/api#144).
- Quizzivy/web#222 §13.3 §13.5 `00182` adds `message_attachments.preview_key`, `preview_width`, `preview_height` and `preview_tried`, a check that keeps the three preview columns together and within 640, and grants the app role `UPDATE` on those four columns alone ([`docs/plan/20-data-model.md`](Plan-20-Data-Model) §71, D-88). A picture over the server's decode budget is accepted with no preview; the daily housekeeping's `message_attachment_previews` step tries, once each, the pictures sent before previews existed.
- Quizzivy/web#222 §8 §9 A thread shows a message's file by its kind, for staff and students alike: a picture as its preview in the bubble, at most 280 × 320 (232 × 280 on a phone), its box reserved before it loads; a PDF as its first page above its name; an audio file as an inline player; any other file, and a picture with no preview, as the chip. A picture opens the viewer, near-black in both themes, which zooms, pans, steps through the thread's pictures and offers Download; a PDF opens the in-app PDF viewer. pdf.js is loaded only when a PDF is shown (DG-234).

**Changes since v0.126**

- Quizzivy/web#199 §8 The Gradebook's export toast names the file the browser saved, under the server's name (for example "Đã xuất gradebook-ielts-6-5-evening-term-3.csv"), and "gradebook.csv", ".xlsx" or ".zip" only when the server gives none (decided by Thuong on 2026-12-17).

**Changes since v0.125**

- Quizzivy/web#208 §8 The Gradebook and Reports pick a class the same way, whatever the number of classes: one class is its name with the graduation cap and nothing to press; two or more are one button with the cap and the whole name, whose list searches from eight classes; and an archived class opened by its address is named, marked "Đã lưu trữ" and listed last. The Gradebook's tabs and the select from the sixth class are retired, and Reports' class menu moves below the title (`R9 One Class Picker.dc.html`, approved by Thuong on 2026-12-16).

**Changes since v0.124**

- Quizzivy/api#127 §5.4 §15 In the teacher workspace an Admin's lists and aggregates hold only the classes the Admin teaches, like every teacher's: the classes, students, attempts, the grading queue, the gradebook's tabs, Reports and the export across classes, the calendar, Attendance, the class channels and "Students in my classes". One class, assignment or attempt named by id still opens under `scope.all`, and the centre-wide lists stay in the Admin console (O-R5.5, decided by Thuong on 2026-12-16).

**Changes since v0.123**

R9, insights ([`docs/plan/79-r9.md`](Plan-79-R9)): an assignment's gradebook category and weight, the teacher's Gradebook with its CSV and Excel export, Reports, and the student's Grades. T-R9.12 records the release's tasks below; the release PR numbers the version (§18).

- T-R9.1 §7 §15 An assignment has `gradebook: GradebookSettings {category: test | homework, weight: 0..100}`, always answered on `Assignment` and optional on `AssignmentInput`: a create without it counts as `test` with weight 10, and an update without it keeps the stored values, so a v0.15.x tab cannot reset a weight. It is editable at any time, while the assignment is open or has attempts too: it is not in the "Test & timing" lock (DG-65). Duplicate copies it, and the data export's `assignments.csv` gains `gradebook_category` and `gradebook_weight`. The weight is the source of truth; a category's share of a term is derived, never stored (Quizzivy/sdk#43, Quizzivy/api#113).
- T-R9.1 §13.3 `00181` adds `assignments.gradebook_category` (`test` or `homework`, default `test`) and `assignments.gradebook_weight` (`smallint`, 0 to 100, default 10), each check added `NOT VALID` and validated in the same file ([`docs/plan/20-data-model.md`](Plan-20-Data-Model) §70, D-87). Every assignment made before R9 reads "test, weight 10", so the Final starts as a plain average.
- T-R9.2 §15 `getGradebook` (`GET /teacher/gradebook`, `teaching.grading`): one class's gradebook for one term, a page of students at a time; its counted attempt, Final and term rules are §8's. Another teacher's `classId` answers 404 (Quizzivy/api#114).
- T-R9.2 T-R9.3 T-R9.7 §8 §15 `allTerms=true` on `getGradebook` and `exportGradebook`, added after the plan: every published assignment that targets the class is a column whatever term holds its close, `termId` is ignored, `term` is null, and the Final is renormalised over all of them. The term menu's "Tất cả học kỳ" reads it (Quizzivy/sdk#45, Quizzivy/api#118).
- T-R9.3 §15 `exportGradebook` (`GET /teacher/gradebook/export`, `teaching.grading`): one class as a CSV, every class as a ZIP of CSVs, or an Excel workbook with a sheet per class; formula-like text escaped in both formats; at most 40 classes, 200 columns and 20,000 cells a class, else `422 EXPORT_TOO_LARGE`; 10 files a minute per caller (Quizzivy/api#115).
- T-R9.4 §15 `getReports` (`GET /teacher/reports`, `people.students.read`): four KPIs with their deltas, the weekly average, skills and the watch list over one class or every class, for 4, 8 or 12 weeks or the current term (`422 NO_CURRENT_TERM` without one); the definitions are §8's (Quizzivy/api#117).
- T-R9.5 §9 §15 `getStudentGrades` (`GET /app/grades`, `learning.take_tests`): the student's own results, one item per assignment, newest first, paged by `before`; a score only where the review policy shows it now, and a class the student is not in answers 404 (Quizzivy/api#116).
- T-R9.6 §8 The wizard's Schedule step gains the Gradebook group ("Tính là": Bài kiểm tra or Bài tập; "Trọng số": 0 to 100 in steps of 5), the aside a Gradebook line, and the assignment's Settings tab a Gradebook card, editable while the assignment is live (DG-93, Quizzivy/web#196).
- T-R9.7 §8 The Gradebook (`/teacher/gradebook`) and its Export dialog; the sidebar's Insights group; the palette's Gradebook; Students' "View results" (DG-93, DG-83, Quizzivy/web#197).
- T-R9.8 §8 Reports (`/teacher/reports`) with its class and range menus in the address (DG-70, DG-83, Quizzivy/web#195).
- T-R9.9 §9 Grades (`/grades` on the student host) and its tab in the bar; Home's Recent results show the newest three (DG-81, DG-97, Quizzivy/web#194).

**Changes since v0.122**

F2, messaging to any student and between colleagues ([`docs/plan/77g-f2-messaging.md`](Plan-77g-F2-Messaging)), a release outside the train that the owner asked for: every staff member who opens the teacher workspace may write to any enabled student, a student still writes first only to their own teachers and replies in any thread a staff member started, and two staff members have a direct thread of their own. T-F2.10 records the release's tasks below; the release PR numbers the version (§18).

- T-F2.1 T-F2.3 §8 §15 Staff write to any student. A staff member may read a direct thread with a student they have a thread with, or with any account that passes the student predicate and is not anonymised, never themselves; a post also needs the account enabled. Teaching the student, a tie (`messaging_ties`) and having created the account no longer decide it, and `scope.all` plays no part, so an Admin gains nothing a teacher lacks. A disabled account with no thread, a staff account with no thread, an anonymised account and the caller answer 404; a disabled one with a thread is readable and a post to it answers 409. The thread is always the caller's own: teacher B naming student S reads B's thread with S, never A's, and an Admin reads the Admin's own (D17). `StudentRow.canMessage` and `ClassMember.canMessage` are true for every enabled student.
- T-F2.1 T-F2.3 §15 `StaffThread` and `StaffDirectThreadPeer` carry a required `otherClassNames`: the names of the student's current classes that are not archived and that the caller does not teach, never an id (`[]` on a class row). The list's search lists, after the threads, up to 20 enabled students with no thread whose names, or the names of whose current classes, match.
- T-F2.1 T-F2.3 T-F2.4 §15 `listMessageRecipients` (`GET /teacher/messages/recipients`, `workspace.teacher`), the New message picker. `audience=students` lists every student a post would reach; `audience=colleagues` every enabled account that opens the teacher workspace and is not a student, an anonymised account or the caller. `q` matches the name accent-insensitively. For students one filter at most: `mine=true` (any current class in the caller's class scope), `classId` (one class in the caller's class scope; another answers 404 as a missing one does) or `inNoClass=true`; two filters, a students' filter with `audience=colleagues`, or a cursor the list did not give answer `400 VALIDATION_FAILED`. Rows (`MessageRecipient`: id, name, photo, `classNames` the caller's current classes, `otherClassNames` the rest, `roleName` and `roleBuiltinKey` for a colleague, `threadExists`, `canPost`) are under `recipients`, ordered by name then id and paged by an opaque `nextCursor`; a cursor naming an account the audience does not list ends the list. Never an email, a username, a result or a teacher's name. 60 a minute per user.
- T-F2.1 T-F2.4 §15 Colleague threads under `/teacher/messages/colleagues`, all `workspace.teacher`: `listColleagueThreads` (`{threads}`; with `q`, up to 20 colleagues with no thread as `candidate` rows), `getColleagueThread` (`{colleague, messages, nextBefore, latestId}`, no `contextEvents`, no "Seen by"), `postColleagueMessage` and `markColleagueThreadRead`. `{colleagueId}` is the new `x-resource` kind `messaging-colleague`: a colleague the caller has a thread with, or any enabled account that opens the teacher workspace and is not a student. One thread per pair, made by the first post; readable by its two members only, `scope.all` opening none. A disabled colleague with no thread answers 404; with one, the thread is readable and a post answers `409 MESSAGING_NOT_ALLOWED`, as it does for a colleague who no longer opens the workspace, whose row still reads `disabled: false` with `canPost: false`. Posts are limited to 30 a minute and 500 a day apart from posts to students; the list and the thread to 60 a minute, with a documented 429 (Quizzivy/sdk#40). A colleague's role is shown by `roleName`, or localised from `roleBuiltinKey` for a built-in role; never an email. Not audited.
- T-F2.4 §15 Files in a colleague thread: either side attaches, through R7's upload, types and size. The staff download decides by the thread's kind: a direct thread admits its staff member, a colleague thread its two members, a channel its readers, and the uploader while unsent; anyone else, an Admin included, gets 404, and the student download refuses a colleague thread's file.
- T-F2.4 §15 Counts and notices: `TeacherSummary.unreadMessages` adds the colleague threads past the caller's pointer. A colleague's message rings the other member as `message.received` under R7's key `msg:{conversation}`, its target `{route: messages, colleagueId}` (`NotificationTarget.colleagueId`, never beside `studentId`), with no `className`. Its email is the same switch, wait and dedupe as a student's thread, names the sender and no class, never the body, and links to `/teacher/messages/colleagues/{colleagueId}`.
- T-F2.2 §13.3 `00180` adds `kind = 'colleague'` to `conversations`, with `colleague_low_id` and `colleague_high_id` (the smaller uuid first, `RESTRICT`), the checks that keep each kind's columns apart, one thread per pair by a partial unique index, and `SELECT` on the pair for `quizzivy_maintenance`; its Down refuses while a colleague thread exists ([`docs/plan/20-data-model.md`](Plan-20-Data-Model) §69, D-86). Deleting a user with a colleague thread answers `409 RESOURCE_REFERENCED` with `referencedBy: messages`.
- T-F2.5 §15 The data export's `messages_summary.csv` writes a colleague thread as kind `colleague` with its two members in `colleague_a_id` and `colleague_b_id`, two columns appended at the end of the row so R7's keep their positions, and still no body, file name or attachment; `README.txt` says so in vi and en. D16's anonymisation deletes an account's colleague threads with its direct ones, in one transaction.
- T-F2.6 §8 New message ("Tin nhắn mới") at the head of staff Messages opens a picker of students and colleagues, with a search and, for students, a filter (all, my classes, one class, in no class), paged on scroll. A row shows the name, the photo and the student's current classes, the caller's first, or "Chưa vào lớp nào", and "Đã có cuộc trò chuyện" when a thread exists; a row opens that thread, or the empty one with the composer focused. A student's sub-line is "Học viên cũ", else the caller's classes, else `otherClassNames`, else "Chưa vào lớp nào"; Details for a student the caller does not teach says so in one sentence and links nothing.
- T-F2.7 §8 A fourth tab, Colleagues ("Đồng nghiệp"), and colleague threads in All, merged with the other rows by `lastMessageAt`; `/teacher/messages/colleagues/:colleagueId` opens a thread, which polls, pages, sends, retries and attaches as a student's does, with the colleague's role under the name, no attempt cards and no "Seen by". The composer follows `canPost`: for a colleague who is disabled or no longer opens the workspace it is replaced by R7's sentence. The bell's item opens the colleague thread.
- T-F2.8 §9 A student's direct row and thread header read "Giáo viên của trung tâm" ("Teacher at the centre") for a staff member who does not teach them and never did, an Admin included, with no role shown; "Giáo viên cũ" and "Giáo viên của bạn · {classes}" stay. No `/app/*` field changed.

**Changes since v0.121**

R8, schedule ([`docs/plan/78-r8.md`](Plan-78-R8)): weekly class sessions with per-date changes, the teacher's Calendar, attendance with a "this term" rate, terms kept by admins, and a class's schedule and room derived from its sessions. T-R8.17 records the release's tasks below; the release PR numbers the version (§18).

- T-R8.1 §15 `updateQuestion` requires `expectedUpdatedAt` (R7's contract step): a body without it answers `400 VALIDATION_FAILED` from the contract's validator, and the handler adds no check.
- T-R8.2 §13.3 `00175` to `00178` add `terms`, `class_session_series`, `class_sessions` and `attendance_marks`, each a new empty table ([`docs/plan/20-data-model.md`](Plan-20-Data-Model) §68, D-82 to D-85). A series occurrence has no row until it is changed or marked; a class's series and sessions cascade with it, and a mark restricts it, so deleting a class with attendance, or a user with a mark, answers `409 RESOURCE_REFERENCED` with `referencedBy: attendance`, the enum's new value; a user who created a term, a series or a session answers `owned_content`.
- T-R8.2b §13.3 `00179` drops `00167`'s two deferred fill triggers for `messaging_ties` and their functions, the contract step D-78 promised: every binary since v0.14.0 writes its own ties in the transaction that enrols a student or changes a class's teacher. The table and its rows stay; F2 ([`docs/plan/77g-f2-messaging.md`](Plan-77g-F2-Messaging)) decides what becomes of it. The dev seeds write a member's tie with the membership.
- T-R8.3 §8 §15 Terms (DG-93): `listTerms`, `createTerm`, `updateTerm` and `deleteTerm` under `/admin/settings/terms`, `system.settings.write`. A term is a name and two inclusive dates; terms never overlap, and an overlap answers `409 TERM_OVERLAPS` naming the other term, from the database's exclusion constraint. `state` (current, upcoming, past) is read in the caller's zone. Each write is audited (`term.created`, `term.updated`, `term.deleted`); a write that changes nothing writes no row.
- T-R8.4 §15 Weekly series, one-off sessions and per-date changes under `/teacher/classes/{id}/sessions`, `/teacher/sessions/{sessionId}` and `/teacher/session-series/{seriesId}`, `teaching.classes.write`. A session id is opaque: a one-off's uuid, or `{seriesId}.{yyyymmdd}` for an occurrence. Editing a repeating session splits it from a date on and never rewrites the past; ending one refuses a last date before yesterday or after the current end, removes the series only when it has not begun, and answers `409 SESSION_HAS_ATTENDANCE` when a later occurrence has attendance. A request that changes nothing writes nothing. Audited as `session.*` and `session_series.*`.
- T-R8.4 T-R8.6 §15 A session of an archived class that starts at or after the class's archiving does not exist for any read or write: it is left out of every list and a write to it answers 404. Earlier sessions keep their attendance, and restoring the class brings the later ones back. Only `createClassSession` answers `409 CLASS_ARCHIVED`.
- T-R8.5 §8 §15 `getCalendar` (`GET /teacher/calendar`, `workspace.teacher`): the caller's sessions, cancelled ones included, the opens and closes of the assignments they reach on each assignment's own window, and the terms that end on or after `from`. `to` is exclusive and 1 to 42 days after `from`.
- T-R8.6 §8 §15 Attendance (`teaching.attendance`): the list of started sessions with the count of those not marked, a session's register with each student's rate, and the save. Present, late or absent; unmarked is no row and is left out of the rate, and late counts as attended. The rate is a whole percent rounded half up, over the current term in the teacher's zone or, with no term, every session, and null when nothing is counted. A save is taken from 15 minutes before a session starts, never on a cancelled one, and writes one `attendance.saved` row, none when nothing changed; a note's text never enters the audit log.
- T-R8.7 §6.5 §15 `schedule` (`{slots, label}`) and `room` on `Class`, `ClassListItem`, `AdminClassRow` and `MyClass` are derived: the slots from the series active today or later, one per weekday and start time, at most 14; the room is the class's own, else the one room every active series shares, else none. An archived class's schedule is its label and its own room. `ownRoom` on the teacher's `Class` and `ClassListItem` is the stored room, which Edit class reads. `POST /join/preview` returns exactly five keys, adding `schedule` and `room`, with the leak review in its PR (Quizzivy/api#86).
- T-R8.8 §9 §15 `getStudentWeek` (`GET /app/week`, `learning.take_tests`): the student's ISO week in their zone, with the sessions of the classes they are a member of now, archived classes left out, and the assignments due for them from their open and upcoming lists; a flexible assignment's `durationMinutes` is null. No count, member, attendance or other student.
- T-R8.9 §8 §15 The dashboard's `today` holds the actor's sessions of the day, cancelled ones left out, beside the assignment items, at most 40. The weekly summary email gains a line per class from last week's marked sessions, "{class}: attendance {rate}% across {n} sessions" / "{class}: chuyên cần {rate}% qua {n} buổi", left out when none was marked.
- T-R8.10 T-R8.11 §8 The teacher's Calendar (`/teacher/calendar`): the week grid, the phone agenda, New session, and the session popover with its per-date and repeating-session actions (DG-92).
- T-R8.12 §8 Attendance (`/teacher/attendance`), and a class's Attendance tab with the register (DG-92, DG-198).
- T-R8.13 §8 Admin › System settings › Terms (`/admin/settings/terms`, DG-93).
- T-R8.14 §6.2 §8 Every class surface formats its schedule through `lib/i18n/schedule.ts`: "T2 · T4 · T6, 18:00 · Phòng 2", else the free-text label, else "Chưa có lịch học" / "No schedule yet". Edit class shows a derived schedule read-only with "Đổi trong Lịch", which opens the Calendar at the class's next session, and prefills Room from `ownRoom`. The dashboard's Today lists the day's sessions with their room, a started one linking to its register. The join card on `/join` and in the Join dialog carries the schedule and the room, and never a count (DG-02); the web pins the preview's five keys.
- T-R8.15 §9 The student's This week (`/week` on the student host) and each Classes card's timetable line; Classes gains "Tuần này".

**Changes pending (next release)**

- §10.2 Fullscreen is left on every way out of the paper and entered again on every way in (the owner, 2026-11-17): the × and any navigation away leave it, as a submit of any kind already did; Home's "Tiếp tục làm bài" enters it when the paper asks for it; an intro start the server refuses leaves the fullscreen its click entered (Quizzivy/web#144).

**Changes pending (F1, v0.14.x)**

F1, assignment modes ([`docs/plan/77f-f1-assignment-modes.md`](Plan-77f-F1-Assignment-Modes)), a release outside the train that a teacher asked for: an assignment is strict, as every assignment has been, or flexible, whose deadline is the student's close and where a student may take a break and come back. T-F1.10 records the release's tasks below; the release PR numbers the version (§18).

- T-F1.1 T-F1.3 §7 §15 An assignment has a `mode`, `strict` or `flexible` (`AssignmentMode`). `Assignment.mode` is always answered; `AssignmentInput.mode` is optional: a create without it is strict and an update without it keeps the stored mode. Every assignment made before F1 is strict and behaves as before. Under flexible `durationMinutes`, `maxFocusLoss` and `onLimitExceeded` are still required and stored, and not applied, so a switch back to strict before the open finds them. A duplicate copies the mode. `StudentAssignmentCard`, `StudentAssignmentDetail` and `AttemptSession` carry the mode, the one field F1 adds to a student's payload; `assignmentDefaults.mode` stores the mode a teacher's new assignment starts from.
- T-F1.3 §13.3 §15 Under flexible an attempt's deadline is its student's close, an override's later close included, and no time limit, an override's included, is applied. `schedule.RecomputeDeadlines` uses the same rule, so an extension, a later close, a reopening or an override moves a flexible attempt in progress to its student's new close, and never earlier: closing early never cuts an attempt in progress, which keeps the deadline it has. `extendAttempt` still moves one attempt's deadline, past the close too.
- T-F1.3 §15 The mode locks with the time limit: changing it answers `409 ASSIGNMENT_LOCKED` while the assignment is open or once any attempt exists; before the open, with no attempt, it is accepted.
- T-F1.3 §13.9 A flexible start is refused only while a maintenance window is under way, never because one is scheduled ahead. Scheduling a window moves a strict attempt's deadline by its length, as before; a flexible attempt's deadline becomes the latest of itself, moved by the window's length when it falls inside the window (a teacher's extension past the close included), and its assignment's and its override's closes as the same statement moves them, so it moves by less than the window's length when only the assignment's close falls inside the window and an override's later close was the student's close. It never moves earlier. A window already scheduled moves a flexible attempt the same way when the attempt starts after it was scheduled, or when a writer moves its deadline after that (an extension, an update, a reopening or an override of the assignment, or `extendAttempt`): the rule is applied window by window, the earliest first, so the attempt ends where it would have if it had been running when each window was scheduled, and each move through a window is audited as `attempt.extended` with the reason `maintenance` and the window's id, as the writer. A strict start and a strict writer are unchanged.
- T-F1.4 §10.2 §10.4 Integrity under flexible: every signal is recorded as under strict; the first counted absence (`minAwayMs` or more) flags the attempt, whatever the stored `maxFocusLoss` and `onLimitExceeded`; no absence submits or locks the paper, on a save, an events flush or a submit, and the engine's automatic submission never fires. Strict writes what it wrote before.
- T-F1.4 §15 The teacher's notices under flexible: the first flag writes `attempt.flagged` under `flagged:<attemptId>`, as a strict flag does. Each later counted absence on a flagged flexible paper writes it again with the new `focusLost`, under `flagged:<attemptId>:<bucket>`, the bucket being the quarter of an hour on the clock it falls in, so a teacher holds at most one such notice per attempt for each quarter of an hour, which each later absence in it updates and marks unread again; its email, where the teacher's switch sends one, is keyed the same way and goes at most once per quarter of an hour. Events that arrive by the events flush are counted and announced as a save's are. No notification kind is added.
- T-F1.5 §10.4 §10.6 §15 Time on the paper, in both modes: the engine adds up the time the paper is visible and sends it as `activeMs` with its saves and the pagehide beacon. The server credits a save or an events flush with at most the time since that session's previous report plus 5 seconds, only while the attempt is in progress, before its deadline and from its current session. `MonitorRow.activeSeconds` and the attempt review's `activeSeconds` are it in whole seconds, rounded down, and null for an attempt started before F1; no student payload carries it.
- T-F1.2 §13.3 `00174` adds `app.assignment_mode`, `assignments.mode` (default `strict`), and `attempts.active_ms` and `active_reported_at` (both nullable), and grants `quizzivy_maintenance` `SELECT (mode)` on `assignments`; its Down refuses while a flexible assignment exists ([`docs/plan/20-data-model.md`](Plan-20-Data-Model) §67, D-81).
- T-F1.6 §8 The wizard asks the mode in its Schedule step ("Kiểu làm bài": "Nghiêm ngặt" or "Linh hoạt"). Under flexible it does not ask the time limit, and the Rules step replaces "Rời khỏi bài" and "Khi vượt giới hạn" with one sentence on what is recorded and who is told; fullscreen, copy and paste and the seconds an absence needs stay the teacher's, and the stored time limit and leaving rule are sent unchanged. The Settings tab shows the mode in "Đề và thời gian" and locks it with that group, and once any attempt exists. A flexible assignment carries a "Linh hoạt" chip in the list and on its detail. Settings › Assignment defaults stores the mode.
- T-F1.7 §9 §10.1 §10.2 The student under flexible: the intro's time-limit fact reads "Không tính giờ", its rules say the student may stop and come back, on another device too, before the close, and the start dialog and the line under the button name the close. The engine's timer pill shows when the paper closes until the last hour, then counts down as under strict, and the paper is submitted as `timer_expired` at the close. The header's × is named "Tạm nghỉ" and its dialog is a break; leaving by it records `paper_left`. The strike dialog says the absence is recorded and the teacher told, with no count, and points to the × for a break. Home's resume card counts minutes only in the last hour. The break button is written × (U+00D7), which Be Vietnam Pro draws, and not ✕ (§12); the spec now writes the header's button ×.
- T-F1.8 §8 §10.4 The teacher's roster and attempt sheet show time on the paper and, under it, the time from start to hand-in when that differs; an attempt from before F1 shows the elapsed time as before. The timelines date the first event of each day once an attempt spans more than one, and draw `paper_left` as a break in the neutral weight. Under flexible, Close early says students mid-test carry on until the planned close, and a student's extension says the deadline moves at once and can pass the close.
- T-F1.9 §9 §10.1 §10.4 §10.6 A break returned to in the same tab has its length. The × marks the tab's session as on a break, kept with the event buffer; when the paper is opened again in that session the engine records `paper_returned`, which the teacher's timeline ends the break at and draws no row for. A return in another session writes `resume` on the server as before, and records no `paper_returned`. Web only; the event log is not an enum, so the contract and the server are unchanged.

**Changes pending (R7, v0.14.0)**

R7, collaboration ([`docs/plan/77-r7.md`](Plan-77-R7)): sharing between teachers, Messages and the email channel. T-R7.25 records the release's tasks below; the release PR numbers the version (§18).

- T-R7.1 to T-R7.8 §1 §8 §13 §15 A teacher shares a test or a question set with other teachers, each recipient getting Can use or Can edit (D4). A question set is a named, ordered selection of the owner's standalone bank questions, made from the bank's bulk bar (DG-90, interim): it holds references, at most 500. A grant (`content_shares`) stores no owner, so R5's transfer moves it without a write. Every read model of shared content carries the caller's `access` (`owner`, `edit`, `use`) and the `owner`. Can use reads the draft and every version, previews and assigns; Can edit also changes the draft, publishes, restores a version as the draft and makes one the default; deleting, archiving, duplicating by reference, deleting a version and sharing stay the owner's. Another teacher's content without a grant answers as a missing id. Stop sharing deletes the grant and nothing else: assignments made under it keep working. A disabled owner's grants stay valid.
- T-R7.5 §8 §15 Co-editing: every write of a test or a bank question records who made it (`updated_by`), and a save based on a revision someone else replaced is refused with `409 STALE_WRITE` naming that person and the time. `updateQuestion` takes an optional `expectedUpdatedAt`, which R8 plans to make required (T-R8.1).
- T-R7.4 T-R7.6 T-R7.7 §8 §15 A draft only references its test's owner's questions: a question a co-editor creates, duplicates or copies into a shared test lands in the owner's bank, created by the co-editor. A co-editor's edit of a bank question that anything else uses (another draft, another set) is a copy for this test or set (copy-on-write, `editTestQuestion`, `updateQuestion?setId=`), decided under the question's lock. Make a copy (`copyTest`, `copyQuestionSet`) gives the reader an independent copy. A file is readable through any content the reader can read, and a file another teacher's content uses cannot be deleted (`409 MEDIA_IN_USE_ELSEWHERE {count}`).
- T-R7.9 to T-R7.12 §9 §13 §15 Messages (D17): one announcement channel per class and direct threads between a staff member and a student, addressed by the counterpart. A direct thread is readable by its two participants only; `scope.all` does not open it. Messages are append-only, and posts, reads and uploads are not audited. Staff attach a PDF, Word, PNG, JPEG, MP3 or M4A file up to 20 MiB, sniffed by content; students attach nothing. Unread counts and read pointers, "Seen by" on announcements, and in-app items per thread. D16's anonymisation deletes an account's direct conversations; the data export gains `messages_summary.csv`, with counts and never a message.
- T-R7.13 T-R7.14 T-R7.23 §8 §9 §13 The notification switches' email column now sends email, and students start receiving email for tests due soon, released results and teacher messages (DG-82: one switch for both channels). New emails: a flagged attempt, an announced extension, an immediate result, a share, a change of teacher, a 15-minute submissions digest, a new message (after ten minutes, if still unread), due-soon reminders, closing warnings, after-close results, the weekly summary and the AI assistant's three notices. An email never carries a message body. One scheduler in the API process sends the timed ones. `NOTIFY_EMAIL_EVENTS` turns any event's email off without a code change.
- T-R7.15 §5 §13 §15 `POST /public/email-events` is Resend's signed webhook, the thirteenth open operation (§5's list, which also gains R11's `POST /public/leads`): a hard bounce or a complaint for an address Quizzivy holds adds it to `email_suppressions`, and no further mail goes to it (O-R5.2).
- T-R7.23 §5.6 §13 The maintenance console's `ai-credits approve` and `decline` with `-apply` email the teacher, as the Admin operation does (the owner's decision of 2026-11-16, O-R7.19). `00173` lets `quizzivy_maintenance` queue that one email and nothing else (data model §66, D-80), and the console honours `NOTIFY_EMAIL_EVENTS` as the API does. The email dispatcher now runs a pass at least once a minute, so a row another process queued goes within about a minute; R5's rule that an empty outbox never wakes the database is dropped, as it served the previous database's scale-to-zero, retired on 2026-11-16.
- T-R7.16 to T-R7.23 §5.6 §8 §9 The screens: the share dialog, Shared with me, the builder and test detail in each access mode, the bank's sets and the set page, teacher and student Messages, the entry points (nav, Students, class detail, the student's Classes card), Admin › Data & privacy's messages row and Settings › Notifications with the Email column.

**Changes pending (R6, v0.13.x)**

- T-R11.3 §5.9 (new) §9 `quizzivy.com` is the landing site (owner, 2026-11-14: it opens before v1.0, built from the design proposals web#66 and web#77). It serves the Landing at `/`, the privacy notice at `/privacy`, the status page at `/status` and a not-found page, and nothing of the app: no sign-in page, no session, no cookie read, so a signed-in visitor sees it like anyone. Opening the Landing asks the API for nothing; its two calls are the consultation form and the status page, each sent without credentials. Every link into the app carries its host: "Đăng nhập" offers the student host and the staff host, and a class code opens `/join/<code>` on the student host. Class links and QR codes are unchanged.
- T-R11.3 §5.9 §2 The landing site is a build output and a Pages project of its own (owner, 2026-11-15: "Project riêng"), not the app's build at one more origin as R11's plan had it. Built into the app's bundle, opening the Landing downloaded 326 KiB of JavaScript, gzip, because every page of that build loads the app's entry first (275 KiB), against the plan's cap of 200 KB; on its own it downloads 146 KiB. `web/dist-landing` (`pnpm build:landing`) shares the app's sources, tokens and public files and none of its entry, and one run of the deploy workflow ships both from one commit, the app first.
- T-R11.2 §5.9 §15 The API's optional `LANDING_URL` names the landing site's origin: `https://quizzivy.com` in production, and a list separated by commas so that a second origin (the Pages project's `pages.dev` host) can be admitted for a test and taken out again. A request from a listed origin is answered CORS for exactly `POST /public/leads` and `GET /public/status`, preflight included, with `Access-Control-Allow-Origin`, no `Access-Control-Allow-Credentials` and `Retry-After` exposed; any other path answers that origin no CORS header. Such an origin is never one of `CORS_ALLOWED_ORIGINS`, and the server refuses to start when it is, or when it equals a web host.
- T-R11.2 §5.9 The landing site has one address. Its Pages project also answers on its `pages.dev` host and on a host per deployment, with the same pages; both send `X-Robots-Tag: noindex`. The Landing and the notice name `https://quizzivy.com` as their own address (a canonical link and `og:url`, from the build value `VITE_LANDING_URL`), and the site's `robots.txt` and `sitemap.xml`, which lists `/` and `/privacy`, name it too.
- T-R11.6 §6.5 §15 `POST /public/leads` (`submitLead`) is the twelfth open operation: 3 a minute and 10 an hour per address, a 4 KiB body. It answers `202 {received: true}` to every request that passes validation and echoes nothing. A request that fills the field no person sees (`website`), or whose phone number already has two stored requests from the last 24 hours, is answered the same and not stored. The body carries the consent: `consent` is `true` or the request is refused, and `privacyNoticeVersion` is one of the notice's versions, `2026-11` the first.
- T-R11.6 §13 §15 `leads` holds a consultation request: the name, the phone number as digits, the interests, who the course is for, when to call, the page's language, the notice's version and the time of consent, and how the centre handled it (`status` new, contacted or closed, a note, who and when). No IP address and nothing about the device. Each new request queues one `lead_received` email per address in the settings' `leadRecipients` (at most five), in the same transaction: it names the given name only, never the phone number or the full name, and links to the request on the staff host. The nightly retention sweep deletes requests 12 months after they were sent (D18; `retention.leads_removed`), and an Admin deletes one on request.
- T-R11.6 §15 The Admin console reads and handles requests under the hidden key `system.leads`: `GET /admin/leads`, `GET`, `PATCH` and `DELETE /admin/leads/{id}`. `PATCH` and `DELETE` are audited (`lead.updated`, `lead.deleted`) without the note, the name or the phone number. The settings document gains `leadRecipients`, optional in a save as `limits` is, and the admin summary gains `newLeads`, `null` without the key. The data export includes the requests.
- T-R11.8 §9 The privacy notice (`/privacy`) says what the consultation form receives, what for, how long it is kept and what the person can ask for, shows its version and the day it took effect, and prints as the notice alone. It names consent under Law No. 91/2025/QH15 and where requests are kept since 2026-11-12 (Quizzivy's server in Ho Chi Minh City, encrypted backups with Cloudflare, email through Resend). It covers the site and the form, not accounts, and has had no legal review. The status page (`/status`) reads `GET /public/status` once when it opens and again only on "Kiểm tra lại", and says one of: all normal, an update is planned, being updated (the app's maintenance page, with a way home), or that it could not check.
- T-R11.9 §8 The Admin console's People group gains "Consultation requests" (`/admin/leads`, `system.leads`), with a count of new requests in the sidebar: tabs New, Contacted, Closed and All, a search, and a sheet per request with its consent, a status, a note and a delete. Organization settings gain "New consultation requests go to".

- T-R11.12a §2 The app's strings are split by surface (Quizzivy/docs#2 F-41): `common`, which the entry chunk and every screen may show, is the only file bundled; the sign-in and password screens fetch `auth`, the join page, the student's pages and the take-test screen `student`, `/teacher` `teacher`, and `/admin` `teacher` and `admin`, before they render. A student no longer downloads the teacher's and the Admin's strings: what every page downloads first is 70 KB gzip smaller. Keys are unchanged.

- web#51 §5.8 (new) §5.2 §5.4 §9 The web is two hosts from one build (owner, 2026-11-13): `my.quizzivy.com` for students, with their pages at its root (`/`, `/classes`, `/assignments/:id`, `/settings/:section?`, `/attempts/:id`, `/attempts/:id/result`) and `/join`, and `portal.quizzivy.com` for teachers and admins, with `/teacher/*` and `/admin/*`. `app.quizzivy.com` is gone, with no redirect; the `/app` prefix is gone from the web's addresses and stays in the API's paths. Any other origin serves every page from one host, as before (local development, a preview).
- web#51 §5.8 §5.2 §15 A session belongs to the host it was opened at. The API reads the request's `Origin` against `STUDENT_APP_URL` and `STAFF_APP_URL`, keeps one refresh cookie per host on its own host (`quizzivy_refresh_student`, `quizzivy_refresh_staff`; `quizzivy_refresh` for any other origin), records the session's audience (`refresh_tokens.audience`, migration 00155) and names it in the access token. A student session is refused under `/teacher` and `/admin` and a staff session under `/app`. One browser holds both, and signing out of one leaves the other.
- web#51 §5.8 An account is admitted only at the host it belongs at: the staff host takes an account with the teacher workspace or the Admin console, the student host one with the student app or with no staff workspace; an account with both signs in at each separately. A sign-in at the other host answers `403 FORBIDDEN` naming the right one (after the password or the Google identity is verified; before a set-password link sets anything), and a session whose account stops belonging ends at its next refresh. The web shows the message with a link to the other host's sign-in page.
- web#51 §5.8 §6.4 A class's join link and QR name the student host whatever page the teacher has open, and an email's link points into its recipient's host: the staff host for a role that opens the teacher workspace or the Admin console and for the data-export message, the student host otherwise. `APP_URL` is replaced by the two host settings.
- web#51 §5.2 §5.4 A signed-out visitor at the bare root is sent to `/login` with no `next`.

- DG-231 §8 §15 "Suggest wrong options" is on a gap's card in the builder's pane for a passage, a cloze or a recording (owner, 2026-11-12; question Q7 of the design proposal). `suggestAiGapDistractors` (`POST /teacher/ai/gaps/distractors`, `ai.use`) takes the gap as the pane holds it, saved or not: `{before, after, answers, options?}`, the gap's sentence on either side of the gap, the answers it accepts with the word it replaced first, and the wrong options it already has. It reads nothing stored, sends only those texts to the provider and answers what `suggestAiDistractors` does, up to four suggestions that are none of the answers or options; `422` when the first answer holds no word. It is metered and limited with the other suggestions (ten a minute and a hundred an hour for each user). An additive contract change; no migration.
- DG-231 §8 The builder's route row says what v0.13.4 built: a passage, a cloze or a recording opens one pane, its material on the left and its questions as cards on the right, and the Shared content dialog is gone with the group row's shared-content line and menu item (owner, 2026-11-12; question Q3 of the design proposal, web#21). The row said "Right: question editor". Text only: nothing in the product changes.
- DG-231 §7.3 A material's gap that is bound to a blank prints its question's number when it is the only gap of the group that question answers, in the student's test, the preview, the result and the teacher's reviews of an attempt; it printed its stored label, which the builder's pane no longer shows and which followed the order the gaps were made in (owner, 2026-11-12). Gaps answered by several blanks of one question keep their labels. Web only; the contract, the server and the schema are unchanged.

- web#5 §5.2 A 408 answered to the refresh call is not a lost session (owner, 2026-11-14). The API or a proxy before it answers 408 when a request was too slow to arrive, which says nothing about who asked: the session stays, as after a network failure or a 5xx.

**Changes since v0.120**

Patch v0.13.2: N-04, the AI assistant on every question type (#822). Server, web and an additive contract change; no migration.

- N-04 §8 §15 The AI assistant works on every question type (owner, 2026-10-27; D-079 lifts D-070 (iii)). "Generate" offers matching and essay beside the other six chips, from a passage and standalone: `AiQuestionType` gains `matching` and `essay`, a request names up to eight types, and `AiGeneratedQuestion` gains `matchItems` (`{text, answer}`, 2 to 8, each answer one of `options`, which takes up to 12 for matching). A matching draft is kept only as written (D-079): 2 to 12 distinct choices, 2 to 8 distinct items, each answer exactly one choice's text, nothing repaired; every other type keeps at most 8 options. It lands with its choices unmarked and each item keyed to its choice, and lets a choice answer two items only when two items share it; an essay draft's one-line brief is its sample answer, with no rubric and 9 points. "Write with AI" reads a True / False / Not given key, a matching question's key by its D-063 labels ("A: ii"), and an essay's sample answer; an essay with none is refused ("The essay has no sample answer yet."), and the editor's guard asks for it first ("Write a sample answer first"), as it asks a matching question for every item's choice. "AI check" and "Make a variant" read a matching question's items and key, a "Choose N" count and an essay's rubric criteria. Explain results reads a True / False / Not given key and answers in words and a matching key and answers by D-063 labels ("A: iii; B: i", "–" for an item left blank, a partly answered paper included; a colon rather than an arrow, so the model echoes a glyph Be Vietnam Pro has), and an insight's practice-set `types` take every type (up to eight).

**Changes since v0.119**

Patch v0.13.1: R6-21, the authoring follow-ups from the R6-05 QC (#811). Web only; the contract, the server and the schema are unchanged.

- §7 The question editor compares rubric criterion labels as the server does (per character, Go's lowercase), so two labels the server would refuse as the same ("İdea" and "idea") clash in the form, and the error of a save the server refuses lists the server's field reasons after its message.
- §7, §12 Matching's two columns follow the editor's content width rather than the viewport; a True / False / Not given card whose label wraps takes the whole row; a paused row's icons fade further than a live row's.
- §7 The builder's autosave sends back the ids the server gave the rows it created, so a later save updates those rows instead of replacing them. Add question waits for the selected draft to save and adds nothing while that save is refused, and a group member's outline row warns "No correct answer set" while its draft has no key, as a standalone question's row does.

**Changes since v0.118**

R6, v0.13.0: question types and scoring (the release PR numbers the bullets below, which each task added under "Changes pending" by D-022.4).

- R6-00 §12 O-R5.7 The paused-control sweep, screens: `Button` (every variant) and `Switch` draw a paused control's look themselves, so the screens that faded a paused button, switch, select, menu item, theme card or member row by its opacity now fade its colours and keep their focus ring whole. A paused primary fill is 55% (its label 3.3:1 in light, 5.3:1 in dark), a paused danger fill keeps its tone at half strength with a `--danger-ink` label, and a paused outline or ghost label is the text colour at half strength; each is 3:1 or more on its fill in both themes. Under forced colours a paused control takes the system's `GrayText` for its text and border, so it no longer looks enabled. `paused-opacity.test.ts` reads class strings, not comments, lets `opacity-100` and an opacity on the control's children through, sees a quoted attribute value, a props object or spread that carries `aria-disabled`, a quoted or shorthand `opacity` style key, and a class or style held in a constant in scope (one hop, only the paused branch of a ternary on the same condition), and now holds only the audio player. A caller that draws its own paused look, as the student intro's "Opens …" box does (DG-105), sets it under `aria-disabled:` so the primitive's fill does not replace it; a paused danger action keeps its hue at 60%.
- R6-00 §11.1 §12 O-R5.7 The paused-control sweep, engine: the audio player's button, inert while a recording that cannot be paused plays, fades its fill to 55% instead of the element (icon 3.3:1 light, 5.3:1 dark), so its focus ring stays whole; the navigator and the answer fields pause with the native `disabled` and take no focus, so they keep their look. `paused-opacity.test.ts`'s baseline is empty: no paused control in `src/` dims its element. The scan also sees a breakpoint or theme variant on the opacity, `aria-disabled` from a spread and a shorthand class in a props object, and no longer counts `aria-disabled={undefined}`, a negated or ternary pause's unpaused branch, `!paused &&` or a constant a parameter shadows.
- N-01 §5 Authentication and permission are decided before the path and query parameters are bound: an anonymous caller gets `401 UNAUTHORIZED` and a caller without the operation's permission `403 FORBIDDEN` where a malformed or missing parameter answered `400 VALIDATION_FAILED` first (QC-W-7, D-047).
- #371 §15 Every operation with a path or query parameter the server can refuse (a typed, formatted, patterned, enumerated or length-bounded parameter, or a required query parameter) declares `400 VALIDATION_FAILED`: 56 operations that take no JSON body and already answered it now say so in the contract.
- T-R6.2 §7 The contract gains the types `tfng` (true / false / not given: three fixed options, answered as `choice`), `matching` and `essay`; `multiple_choice` takes `selectCount` ("choose exactly N") and `short_answer` takes `maxWords` (advice, never truncation); matching items and an essay's rubric criteria are teacher shapes, a student sees only an item's id, key and text, and `matching` is answered with `pairs`. Keys are labels the server derives from the stored ordinal (choices i to xii, items A to T; D-063). A grade item takes points, or for an essay a band (3 to 9 in half steps) or its criteria; until essays are stored the server refuses a band or criteria with `GRADE_BAND_NOT_ALLOWED` and a missing score with `GRADE_NEEDS_POINTS`.
- T-R6.14 §14 The dev seed gains `seed/10-dev-question-types.sql`, a published paper in two parts with one question of every type, a reading-passage group, an essay with four criteria and images in a prompt and an explanation; `99-assert.sql` refuses a frozen row that breaks a publish rule of the new types. E2E 1 authors every type through the editor, E2E 9 runs against that paper and the result-only keys, and the new E2E 11 takes it from start to result (§14 also lists the Word import's E2E 10). E2E 11 found that the student's result showed a True / False / Not given answer by its stored English text; it now names it in the reader's language, as the engine and the teacher's review do.
- T-R6.15 §7 defines each type with its answer, its marking rule and the band rule; §13.3 lists R6's tables and columns (`00145` to `00154`); §15 summarises the R6 contract; the "stored once T-R6.1a and T-R6.3 land" marker goes.
- T-R6.7 §13.4 Every manual grade is audited (D-069): a grade that changes a mark writes one `attempt.graded` row for its attempt, in the grade's transaction, whose diff holds per changed question the `manualScore`, `band` and `criteria` that changed as `{old, new}`; the comment is never in it, and a grade that changes no mark writes no row. An essay is marked on a band (or its rubric criteria's bands), converted to `manual_score = round(band × points ÷ 9, 2)`, and a mark that does not fit its question's type answers 422 once the attempt is found.

**Changes since v0.117**

v0.12.2 is a patch release after the owner's request (2026-10-21, change request CR-002, D-060): Settings → Plan & usage only displayed figures the Overview already showed, its limits could not be set, and they did not start from the hosting plans in use.

- §5.6 Plan & usage is the centre's usage limits, edited in the settings form beside the other three sections (one save bar, one revision, one `organization.updated` row). Four cards: People (accounts, teachers), File storage (total, media library per teacher, import documents for the centre and per teacher), Email (per day, per month) and Database and warnings (the database size, warn at). Each row says what the limit bounds, what is in use now, and the default an empty field takes with where it comes from ("Default: 10 GB · Cloudflare R2 free tier"), with Use default once a value is typed. Sizes are typed in MB or GB, rounded to whole megabytes. A limit below what is in use saves, says what it will refuse, and disables nothing. The month's AI credits are a line with a link to the AI credits page. No meters and no plan name: the Overview draws the meters.
- §13.5, §15 `OrganizationSettings` gains `limits` (each `null` for the default) and `limitDefaults` (`{value, source}` each, `source` one of `none`, `app`, `deploy`, `r2_free`, `resend_free` and the database warning line's own source, `vps_disk` since 0.14.0); `PUT /admin/settings` takes `limits` and, when it is left out, keeps what is stored. A stored limit wins, then the deploy's variable (`MEDIA_OWNER_QUOTA_MIB`, `IMPORT_GLOBAL_MIB`, `IMPORT_ACTOR_MIB`, `EMAIL_DAILY_LIMIT`), then the hosting plan's figure read on 2026-10-21: 10 GB of files (R2 free), 100 emails a day and 3,000 a month (Resend free), 10 GB of database as a warning line (the previous database's plan, which had no cap), and the app's own 5 GB media library, 1 GB and 256 MB of import documents and warn at 80%. Seats and teachers default to no limit. `00142_add_organization_limits.sql` adds the ten nullable columns. The audit row records each changed limit's before and after value.
- §5.7, §15 Seats (accounts not disabled) and teachers (enabled accounts whose role opens the teacher workspace) are enforced under a transaction-scoped advisory lock when a limit is set: creating a user, a teacher adding a student, re-enabling, and a role change to a teacher role answer `409 SEAT_LIMIT` or `409 TEACHER_LIMIT`; a join-code enrolment that would create an account answers `403 SEAT_LIMIT` with a message that names no number. A user import row past a limit is a row issue (`OVER_SEAT_LIMIT`, `OVER_TEACHER_LIMIT`) in the preview and, when the job runs, is settled as `skipped_limit` and counted in the job's `overLimit` (`00144_add_user_import_over_limit.sql`).
- §11.2 The total file storage bounds every object whose size the database records (media, import documents and their read pages, exports ready to download): a media upload past it is refused with `409 STORAGE_LIMIT` and an import with the existing `IMPORT_QUOTA_EXCEEDED`, beside the per-teacher and per-centre quotas.
- §13.3 The outbox holds mail past the monthly cap until the 1st of the next local month, as it holds mail past the daily cap until the next day. A message whose link expires (an invite, a sign-in invite, a password reset, an export ready) stores `expires_at` (`00143_add_email_outbox_expires_at.sql`), and dispatch fails it with code `expired` and its sealed secret erased rather than send a dead link.
- §13.8, §15 `Usage` drops `plan` and gains `storage`, `media.largestLibrary` and `perTeacherLimit`, `imports.openBytes` and `perTeacherLimit`, `email` (today, this month, held, both caps), `database` (`pg_database_size`, approximate) and `warnAtPercent`. The Overview's Storage card draws file storage, the largest media library, open import documents, seats and the database against their limits, and its storage attention row quotes each of seats, teachers, file storage, the largest library, open imports and the database at or over the warning line (`AdminAttentionDetail` gains `seatsPercent` and `teachersPercent`). A new `email_held` row says how many messages a cap holds and when the next one goes. `PLAN_NAME`, `PLAN_RENEWS_ON` and the four `PLAN_*` limits are retired; DG-55 is superseded.
- §5.7 The built-in Admin role opens the teacher workspace by being the wildcard, so an Admin takes a teacher place: creating an Admin or changing a role to Admin at the teacher limit answers `409 TEACHER_LIMIT`. Editing the role matrix is the one change that can take the centre past the teacher limit without a refusal, as a limit set below use can; the Overview's attention row then shows it.
- §13.3 Mail a cap held is released as soon as budget remains (D-061): the cap that defers a message marks it in `email_outbox.held_by` (`day` or `month`, added by `00143`), and while both budgets have room dispatch clears the mark and sends the held mail first, ahead of newer mail, so raising either cap in Plan & usage sends it without waiting for the day or month to turn: a save that changes the limits wakes the saving server's dispatcher, and a dispatcher otherwise asleep wakes no later than the earliest pending link's expiry. A message enqueued for later is not held. A held message whose link expired while it waited is still failed `expired` and keeps its mark, and the Overview's `email_expired` attention row counts this month's such messages, whose links were never sent and need sending again. The `email_held` row promises no date, and the storage row reads "At or near a limit", since a reading can pass 100%. The user import preview's `emailBudget` counts held mail as waiting and names the cap that binds as its `limit`.

**Changes since v0.116**

Hotfix v0.12.1: the Admin console renders in the page frame of DG-205, as the teacher workspace does.

- §8, §12 Every route of `AdminLayout` renders in the one page frame: the full content width up to `--page-max` (1600px), centred beyond it, inside the same gutters. The Admin routes no longer declare 1320px or 1080px (the R5 deck's per-screen widths), a handle's `width` takes only `"full"`, and the splash's hand-off skeleton of an Admin destination draws the same frame. Fields stay at most 480px and prose at most 72ch; the reflows inside a page already follow the content width, so a wide screen gains columns where a page has them.

**Changes since v0.115**

R5, v0.12.0: the Admin console and email (T-R5.34 numbers the bullets below, which each task added under "Changes pending" by D-022.4).

- T-R5.30 §12 The deck's geometry is the primitives' only geometry: every `in-data-[scale=deck]:` class is a plain class, `data-scale="deck"` and `DeckScale` are gone, `--radius` is 8px at `:root`, and the aliases `destructive-ink`, `destructive-foreground`, `success-foreground` and `warning-foreground` are removed (`--success-solid-fg` is the text on a solid success fill). `DateTimeField` is the deck's one-trigger picker everywhere. A caller class the deck used to override is deleted rather than allowed to win (D-059), so no screen moves.
- T-R5.1 §6.1, §6.5, §13.3 A join code is found only by its keyed hash: the legacy SHA-256 lookup is gone from the preview, the join and the Google join, so a revoked or expired code issued before v0.8.0 answers `JOIN_CODE_INVALID`, as an unknown code does. The start-up rotation that replaced the live ones in v0.10.0 is removed with it. `00141_require_encrypted_join_codes.sql` adds `class_join_codes_live_encrypted`: a code that is not revoked has a ciphertext.
- T-R5.1 §15 `getDashboard` no longer returns `openAssignments`, `activeStudents`, `totalStudents` or `recentAttempts`, which the dashboard stopped reading in R4 (T-R4.23).
- T-R5.21 §12 The Admin Overview (`/admin`) draws `GET /admin/overview` as cards fed by one read, each drawing its own skeleton and error, whose Retry reads the whole page again: four KPI tiles (four columns from a content width of 900, else two), the daily-active stacked bars, Needs attention, Recent changes and Storage. A section the caller's keys do not open arrives as null and is left out; with none the page holds the header and Needs attention. `BarChart` gains a stacked mode (`series`, each datum's `parts`): the first series sits on the baseline, parts are 2 px apart with a 4 px rounded top on the last, the legend names the series and the table gains a column for each. The sidebar's Users badge is `GET /admin/summary`'s `mustChangePassword`, read every 60 seconds while the user is there, in the warning tone and hidden at 0.
- T-R5.15 §15 Three operations under `/admin/data-exports`, all `system.data_export` (Admin only): `requestDataExport` (`POST`, `{includeAnswers}` → `202 DataExport`; `409 EXPORT_IN_PROGRESS` while any export is queued or running; `429 RATE_LIMITED` with `Retry-After` while the caller has an export from the last hour that has not failed), `getDataExport` (`GET /:id`, the requester's own export, another's is `404`) and `downloadDataExport` (`POST /:id/download` → `{url, expiresInSeconds: 60}`, a presigned attachment named `quizzivy-export-YYYYMMDD.zip`; `404` for another admin's export, `410 EXPORT_UNAVAILABLE` unless the export is ready, unexpired and signed fewer than three times). A download is a signing and not a transfer, because the browser reads the object from storage and the server never learns whether it finished, so a ready export can be signed up to three times in its 24 hours (D-024): each signing is a fresh 60-second URL with its own `data_export.downloaded` audit row, `DataExport.downloadedAt` keeps the first and `DataExport.downloads` (0 to 3) counts them. Three new error codes, `EXPORT_IN_PROGRESS`, `EXPORT_UNAVAILABLE` and `EXPORT_OFF`. The hour belongs to the export and not to the transport (D-021): a failed export, a request refused with `409` and a request refused with `429` do not count, and the check runs in the transaction that inserts. Rate limits per actor in front of that: 10 requests a minute, 60 reads a minute (600 an hour), 10 downloads an hour. Without import storage and the worker the three answer `501 EXPORT_OFF`, as the AI operations answer `AI_OFF`.
- T-R5.15 §13 `app.data_exports` (`00134_create_data_exports.sql`): one row for each request. A partial unique index allows one export queued or running in the whole centre, so two Admins asking at once cannot both build a ZIP of everyone's data. The ZIP stays in the private import bucket at `exports/{id}.zip` for 24 hours and is fetched at most three times, by its requester, from the app page the email links to; nothing in the email or the table is a credential.
- T-R5.15 §15 The worker builds the ZIP from one `REPEATABLE READ`, read-only snapshot, so every file describes the same moment: `users.csv` (no hashes or tokens), `roles.csv`, `classes.csv` (no join codes), `class_members.csv`, `tests.csv`, `test_versions.csv`, `assignments.csv`, `attempts.csv` (no session or beacon secrets), `answers.csv` when asked, and a `README.txt` in Vietnamese then English that describes every column. Every CSV streams through `platform/tabular` (byte-order mark, CRLF, a cell that begins `=`, `+`, `-` or `@` is prefixed with `'`), so memory stays bounded: 50,000 attempts and 50,000 answers grew the live heap by 8 MiB. A claim lasts 30 minutes, a build is cut off after 25, and an export interrupted three times is failed with `WORKER_INTERRUPTED`. A failure records a code, never a message, and sends nothing. An archive a killed worker left in the work directory is removed the next time the worker finds nothing to claim.
- T-R5.15 §15 The audit log gains `data_export.requested` and `data_export.downloaded` (entity `data_export`, listed under All only), with their `vi` and `en` sentences.
- T-R5.16 §13 A daily housekeeping runs in the API at start-up and then on the 24-hour tick of the refresh-token prune, so it adds no wake of its own. Each step removes at most 500 rows or objects a batch, repeats while a batch comes back full (20 rounds and a minute a step), logs counts and, for a failure, its class and never the error's text, and a step that fails or runs out of time does not stop the others; the next run picks up where it stopped. It deletes `user_activity_days` rows older than 400 days (counted from the start of the local day in `APP_TIMEZONE`), outbox rows sent or failed more than 30 days ago (a pending row never), set-password links used, revoked or expired more than 30 days ago (a link that still works never), user imports finished more than 30 days ago with their rows (one still waiting or running never), and the `branding/` logo objects that neither the light nor the dark logo names and that were written more than 24 hours ago.
- T-R5.16 §15 An export past its 24 hours is expired in the table and not only on read: the housekeeping deletes its object from the imports bucket, then sets the row `expired` with no `storage_key`. The row stays, with its size, its time and its download count. A missing object is not an error, so a run that stopped between the two steps finishes on the next.
- T-R5.16 §13 The daily housekeeping deletes the profile photo objects of anonymised accounts: everything under `avatars/{userId}/` of an account with the reserved address, disabled and with no photo key, once per account. `app.avatar_sweeps` (`00140_create_avatar_sweeps.sql`) records the accounts swept, written only once the prefix is empty, and the app role may read and add rows only. The step runs only where media storage is configured, and marks nothing elsewhere (D-050).
- T-R5.17a §13.3 A nightly retention sweep applies the centre's three choices (`00139_grant_maintenance_role.sql`, no new table; [`docs/plan/20-data-model.md`](Plan-20-Data-Model) §55), and replaces the manual retention of O-23. With `keep_answers_months` set, an attempt that has ended (submitted, timed out, graded or voided) and whose assignment has closed for that student before the cutoff (the later of the assignment's close and the student's own extension), one voided before it was submitted having ended at its deadline, has each answer's `payload` replaced by `{"removed": true}`; scores, comments and the grader stay, an attempt still in progress is never touched however overdue (the sweep's report counts it as `overdueInProgress`), and each batch writes `retention.answers_removed`. `keep_focus_events_months` (default 13) is the integrity events' retention, deleted when both their receipt and the close of their assignment for that student (the same close as the answers rule, a later per-student close included) are older. With `anonymise_disabled_after_months` set, an account disabled before the cutoff is anonymised whatever its role, unless it owns a class or content or has an attempt in progress; notifications that carry its name are deleted first, its unused set-password links are revoked, and each account writes `user.anonymized`. Every comparison is a strict `<` on a UTC cutoff, every entry has no actor and carries the database role, and the defaults (answers kept for ever, accounts never anonymised) touch nothing.
- T-R5.17a §13.5 `cmd/maintenance` runs as a third database role, `quizzivy_maintenance` (`LOGIN`, `CONNECTION LIMIT 2`, owns nothing, no `CREATE`), created by `scripts/provision-db.sh` and given, column by column, only what the commands read and write: `INSERT` alone on `audit_log`, `DELETE` and a three-column `SELECT` on `attempt_events`, `UPDATE (payload)` on `attempt_answers`, and nothing on `ai_usage_ledger`. `privileges_test.go` pins the list in both directions. `.github/workflows/retention-sweep.yml` runs the sweep at 03:00 in Ho Chi Minh City from the GitHub environment `production-maintenance`, applying only when the repository variable `RETENTION_SWEEP_ENABLED` is `true`. A trigger on `users` refuses any update this role makes that does not leave the account anonymised, so a leaked credential can set no email or password hash and re-enable no account; which accounts may be anonymised stays the commands' rule, so it can still anonymise any account but the last active Admin. The credential is never set on the API or on the previous host.
- T-R5.17a §12 `maintenance anonymize-student` is `anonymize-user` (the old name stays as an alias), takes an account of any role, and still refuses an owner of content, an attempt in progress and the last active Admin; "Strict student targets" no longer applies to it, and it chooses the placeholder name by whether the role is student-like. The audit action `student.anonymized` is retired for `user.anonymized`.
- T-R5.17b §15 An answer the retention sweep removed (its payload is `{"removed": true}`) reads as removed everywhere a response is shown: `ResultQuestion`, `getAttemptForReview`'s answers and `QuestionAnswerRow` carry `answerRemoved: true` and no `answer`, and its scores stand. Grading one answers `409 ANSWER_REMOVED` with `details.questionIds` naming the removed items, and nothing in the grade is saved. A removed answer that never had a manual mark no longer waits for one: it leaves the grading queue, the pending counts on the dashboard, the nav badge, the monitor, the class scores, the student's own statistics and the due-time notifications (`answered.AwaitsGrade`), so none of them stays above zero for an answer nobody can mark. New error code `ANSWER_REMOVED`.
- T-R5.17b §15 `POST /admin/settings/retention-impact` (`getRetentionImpact`, `system.settings.write`) takes `{retention}`, a proposed `RetentionPolicy`, and answers what the nightly sweep would do today under it: `{answers {attempts, answers} | null, focusEvents, accounts {anonymise, skippedOwners} | null}`, `null` where the policy keeps answers for ever or never anonymises. It is read under the app role in one read-only transaction with the sweep's own count queries (`shared/retention`: the cutoff, `CountAnswers`, `CountEvents`, `CountAccounts` and the predicates of an owner, an attempt in progress and an anonymised account), which the dry run of `retention-sweep` now runs too, so the two cannot drift. Nothing is stored.
- T-R5.5 to T-R5.7: §5.6 (new) The centre's one settings document: profile, two logos, sign-in policy and retention choices, saved under a revision and audited as `organization.updated`; the logo rules; what each sign-in switch does; the lockout judgement; the 30-second propagation.
- T-R5.5 to T-R5.7: §15 `GET`/`PUT /admin/settings`, `POST /admin/settings/sign-in-impact` and `POST /admin/settings/logo` (`system.settings.write`), and the two open reads `GET /public/organization` and `GET /public/organization/logo`. That makes nine open operations, not seven. New error codes `SIGN_IN_POLICY_LOCKOUT`, `PASSWORD_SIGN_IN_DISABLED`, `GOOGLE_SIGN_IN_DISABLED` and `GOOGLE_DOMAIN_NOT_ALLOWED`.
- T-R5.5 to T-R5.7: §13.5 `app.organization_settings`, one row (`00130_create_organization_settings.sql`): the app role may read and update it and cannot insert or delete it.
- T-R5.5 to T-R5.7: §5.6 A name holds no line break, control or invisible character; a website is a domain or an `https` address without credentials; a contact email is an address with a domain; a save that changes nothing writes nothing and keeps its revision.
- T-R5.5 §5.6 The centre name and short name are stored in Unicode NFC, so the composed and decomposed forms of one name are one value and the second save is a no-op, and a name that holds only blank-looking characters (a Hangul or Braille filler, a variation selector, a lone combining accent) is refused like one with a control character (QC-S-5, QC-S-6). The contract bounds the text as sent at four times the limits (480 and 160), and the 120 and 40 count the composed form. The checks are the shared text helpers of `internal/shared/validation`.
- T-R5.5 to T-R5.7: §5.6, §12 The organization logo is stored and served as a PNG only (D-019). The server answers an SVG with `415 MEDIA_TYPE_UNSUPPORTED`; the settings page draws an SVG the Admin picks to a 1024 x 1024 canvas in the browser and uploads that PNG. The `svg` logo type, `branding/{sha256}.svg` and the sandbox header for SVG are gone.
- T-R5.7 §6.4 While the centre has turned joining by code off, the join-code card and the Classes list disable (not hide) the "Students can join" switch and New code or Create code with the centre's sentence as the reason, mark an existing code inactive, and stop promoting the code in the list's page lead; the callout is a row of its own above the cards and links a `system.settings.write` holder to the sign-in settings, and says to ask the admin otherwise (D-023).
- T-R5.7 §6.4 D-028: the rule reaches everything that hands a code on or invites its use. While joining by code is off, Copy code, Copy link, Download QR, the QR and the card's and menu's Copy link and Show QR are disabled with the same reason; New class creates the class without a code and its toast says why; the New class hint, the empty Classes list and a class's empty Members text stop pointing to a code; an expired or used-up code reads "Inactive" with the reason beside it. The query that tells a teacher's screen whether joining is off asks the browser to revalidate and is stale after 30 seconds, so the setting an Admin just changed reaches an open page in a moment, not minutes, and it follows the setting again when the tab is focused after 30 seconds (D-030). The replaced-codes notice and a code that cannot be read stop telling the teacher to send or make a new code while joining is off, and the card's Copy link and Show QR icons carry the reason as their title. A paused control draws its colours at half strength, not the element, so its focus ring stays whole.
- T-R5.7 §12 D-029: a control paused with `aria-disabled` fades its colours, not the element, so its focus ring keeps `--focus` at full strength; `FormDialog`'s submit, `BulkActions` and `DirtyBar` follow it, and a ratchet test (`paused-opacity.test.ts`) holds the other sites at an exact count per file, whichever way the opacity is written on an element that declares `aria-disabled`, until the sweep after R5 removes them; the submit buttons of Change password, Set password and Add member fade their colours now, and so do the pager's arrows and the segmented control (QC-U-31).
- T-R5.7 §6.4 QC-U-30: with joining by code off, the new-code note beside the paused button is hidden, and the archived-class advice, the member-remove confirm and the Students remove-all confirm no longer send a teacher to make, share or rejoin with a code.
- T-R5.12 §13.4 `GET /admin/audit-log` and `GET /admin/audit-log/export` (`system.audit.read`) read `audit_log` through `modules/audit`, newest first over `audit_log_recent_idx`, with the tab counts, the ranges in the viewer's stored zone and a CSV or JSON export of at most 100,000 entries that is itself audited before its first byte.
- T-R5.12 §13.4 A key whose name, compared without case or punctuation, contains `password`, `passcode`, `token`, `secret`, `authorization`, `credential`, `cookie`, `ciphertext`, `apikey`, `privatekey`, `accesskey` or `signingkey`, or is exactly `otp` or `pin`, is dropped from an audit entry's details and from exports, at any depth.
- T-R5.12 §13.4 Migration `00133` builds `audit_log_recent_idx` after dropping any invalid index of that name, so a rerun after an interrupted build repairs it.
- T-R5.18 §15 Three read-only Admin operations, no migration: `getAdminOverview` and `getAdminSummary` (`workspace.admin`) and `getUsage` (`system.settings.write`). A section the caller's keys do not open is `null` and costs no query: `people` and `dailyActive` need `people.users.manage`, `classes` `scope.all`, `recentChanges` `system.audit.read`, `storage` `system.settings.write` and the credit-request row `ai.credits.manage`.
- T-R5.18 §13.8 The Admin's readings count the whole centre under no scope. A day is a local date in `APP_TIMEZONE`: the chart is today and the thirteen days before it, and `activeThisWeek` the seven days ending today, both counting an account that was active on the day even if it has been disabled since. A teacher is an enabled account that is not a student target of `app.student_like_roles`, an Admin and a custom role included; `teachersDisabled` is the same over disabled accounts and a seat is an account that is not disabled. The storage row appears when a meter with a limit reads 80% or more, rounded half up as `attention[].detail` quotes it. The plan is six optional `PLAN_*` variables, validated at start-up (the numbers are plain digits) and never enforced (DG-55).
- T-R5.19 §15 `downloadOpenApi` serves `api/openapi.yaml` converted to JSON unchanged; `getApiReferenceSummary` reports the embedded contract's versions, operation count and count under each tag.
- T-R5.20 §2, §3, §5.4 The Admin console's shell and route tree (its screens are later R5 tasks; each route renders a placeholder until its task lands). Four route trees: public, `/teacher/*`, `/admin/*` and `/app/*`. `AdminWorkspace` holds `/admin` for the `admin` workspace, `RequirePermission` reads the `permission` of the leaf route's handle and answers the 403 page when the user lacks it (a custom role holding only `system.audit.read` gets 403 at `/admin/users`), and `AdminLayout` is the shell. A `/admin/*` address that is not a console route still redirects to the same path under `/teacher`; a console address answers the 403 page to a user without the `admin` workspace, except `/admin` and `/admin/classes`, whose `/teacher` twins are real pages and keep redirecting.
- T-R5.20 §5.4 `homePathFor` sends a built-in Admin (the holder of `scope.all`) to the console in `preferences.workspace` and to `/admin` the first time, any other holder of the `teacher` workspace to `/teacher`, a user with only the `admin` workspace to `/admin`, and anyone else to `/app`.
- T-R5.20 §7, §15 `UserPreferences.workspace` (`teacher` or `admin`), written by `PATCH /me/preferences` when the user switches console; any other value answers `400 VALIDATION_FAILED`. No new operation and no migration: the preferences are one JSON document.
- T-R5.20 §8 The consoles share one shell. The workspace switcher and the account menu gain the Admin console for a holder of both; the Admin menu has System settings, API reference, Teacher workspace, the theme and Sign out, and for a user without the `teacher` workspace also Change password (when the account has one) and Language. `/change-password` asks for the current password when the change is not forced, is titled "Change password" then, names the current-password field when it is empty, confirms the change with a toast, and goes back to the page the account menu was opened from (`?next=`).
- T-R5.20 (D-022.3) §7, §15 `CurrentUser.role` returns, as a different thing from the v0.9.x `role` string that stays refused: an optional `CurrentUserRole` (`id`, `builtinKey`, `name`) read with the user from `app.roles`, on the caller's own document only (every operation that answers `CurrentUser`: sign-in, Google sign-in, setting a password from a link, `GET`/`PATCH /auth/me`, linking Google and the avatar writes; `POST /auth/refresh` answers a token and no user); `User`, and so any payload about someone else, carries no role. No migration, no new operation and no new permission; the access module and the principal cache are untouched.
- T-R5.20 (D-022.3) §8 The sidebar footer's second line is the user's role name, as the deck draws it under the name. A built-in role reads from `role.builtin.<key>` (`vi` and `en`) while its stored name is still the seeded Vietnamese one, and as stored once an Admin renamed it; a custom role reads as stored. English therefore reads "Admin" for the built-in administrator, the Roles screen's word, not the deck's "Administrator". A response without a role draws the name alone. The line is read when the user's document is, so a rename of the user's own role shows after the next reload or `PATCH /auth/me`, not live. `lib/roleName.ts` is the one place that rule lives; the Roles screen (T-R5.24) reuses it.
- T-R5.28a §5.6 System settings is built at `/admin/settings/:section` with Organization and Sign-in: one form and one unsaved-changes bar over the whole document, the sections kept mounted, a save at the revision the form was last reset from (`STALE_WRITE` offers Reload), a server-refused field shown on its field with its section opened, a save tried even when the browser reports no connection (it fails with a message and does not wait), and a read of `GET /public/organization` past the browser's cache after every save, and whatever was typed while a save was in flight kept as an unsaved change. Data & privacy and Plan & usage are T-R5.28b. No operation, schema or migration changes.
- T-R5.28a §5.6 The Sign-in section: four switches, the Google domains as chips (Enter, comma or space adds; lower-cased, `@` stripped, deduplicated; at most 253 characters each; Backspace removes the last), the debounced sign-in impact as a warning, and a lockout (no method, or the server's count) that pauses Save changes with its reason; a `422 SIGN_IN_POLICY_LOCKOUT` from a save does the same until the policy changes.
- T-R5.28a §5.6, §12 The logo dialog refuses on its field a file that is not a PNG or an SVG, a PNG over 1 MiB and an SVG that does not draw or is not square, before anything is sent; an SVG is drawn to a 1024 x 1024 canvas and uploaded as a PNG (D-019); the server's refusal of a file shows its message on that field. The page has no control that removes a logo (DG-41).
- T-R5.28a §12 `uploadFile` takes `fields`, sent before the file in the same multipart form (the logo's `variant`). `DirtyBar` takes `blocked`, a reason that pauses Save changes alone and reads in the sentence's place, and `errorAction`, a button beside Discard while the error shows. `SettingsLayout` takes `footer`, which follows the sections in their column. `ChipInput` takes `spaceAdds`, `resolve` and `id`. `FormDialog` reveals field errors after any submit, valid or not, so a rule the caller finds while handling a submit shows on its field.
- T-R5.28b §5.6 System settings gains Data & privacy and Plan & usage (`SYSTEM_SECTIONS`, `/admin/settings/data` and `/plan`). Data & privacy holds the three retention selects (answers 1 year, 2 years or forever; focus-loss events 6 months, 1 year, 13 months or 2 years; disabled accounts anonymised never, after 1 year or after 2), which join the page's one form and unsaved-changes bar. Saving a retention that keeps anything for less time first asks the server what tonight's sweep would delete (`POST /admin/settings/retention-impact`) and lists it in a confirmation; Cancel leaves the form as it was, and a retention that keeps everything as long or longer saves without asking.
- T-R5.28b §5.6, §15 Export all data is a danger-bordered card beside the form, not part of it. Its dialog shows the requester's own address read-only and an off-by-default "Include attempt answers" switch; a request toasts where the link goes, and `EXPORT_IN_PROGRESS`, the hourly limit (with the minutes to wait from `Retry-After`) and `EXPORT_OFF` are each explained in the dialog.
- T-R5.28b §5.6 Plan & usage is read-only: the plan and its renewal date when `PLAN_NAME` is set, a meter for seats, media storage, import document storage (with the number of imports) and teachers, each showing only its figure when no limit is configured, and the AI credits row ("{used} of {pool} this month") only while `Usage.aiCredits` is not null. It reads `GET /admin/usage` itself and shows its own loading, failure and Retry.
- T-R5.28b §15 `/admin/exports/:id` is the page the export email lands on after sign-in (`next=`): a queued or running export is read again every five seconds while someone is there; a ready one shows its size and expiry and offers Download until it has been signed three times (D-024), with "Downloaded {time} · n/3 times" once it has, and says the downloads are used after the third; failed, expired and not-found (another user's, answered 404) each say so. No operation, schema or migration changes.
- T-R5.29 §12 The front door reads `GET /public/organization` through `useOrganization()`: a five-minute stale time, never blocking a render and never throwing, each line the centre's own value, else its `VITE_ORG_*` build value, else hidden, and every way in on when there is no answer. The answer is read member by member, so a wrong shape counts as no answer. The brand panel and the system pages' caption print the centre's name and logo, light or dark by theme (a logo made for the other theme sits on a tile of the opposite ground, and one that will not load is left out), and the name the settings row is born with, `Quizzivy`, counts as unset.
- T-R5.29 §12 Sign-in hides the password form when password sign-in is off and the Google button when Google is off or not configured, says no way in is available when none is left, and links "Have a class code?" and names a remembered class only while joining with a code is on. Forgot password shows the front desk's phone and hours, shows Continue with Google only where sign-in offers it, and sends a visitor to sign-in when password sign-in is off. The join page says joining with a code is off in place of the form and forgets the remembered class (DG-40, DG-41).
- T-R5.3 §5.4 An account sets or resets its password from an emailed link: a 256-bit token in the URL fragment, of which the database keeps the SHA-256, valid 24 hours and once. An unknown, used, expired or revoked link, and the link of a disabled account, all answer one `410 SET_PASSWORD_LINK_INVALID`. Using a link sets the password, clears `mustChangePassword`, ends the account's other links and sessions and signs the account in. Disabling an account revokes its unused links with its sessions, and enabling it again restores none; an Admin sends a new link through Reset. A Google-only account asks for its own link from Settings and keeps its session and its Google link. `/set-password` joins the public tree.
- T-R5.3 §5.4 The set-password page waits up to three seconds for the centre's public answer before it shows the form, shows the passwords-off state when that answer says so, and keeps a form it has shown; Settings withdraws the set-password control once the answer says off. The answer is revalidated and kept for thirty seconds, so a switch an Admin just changed reaches a person holding a link in a moment. The page's heading takes focus in every state.
- T-R5.3 §6.5 `checkSetPasswordLink` and `setPasswordWithLink` are open and limited per address and per token; `requestSetPasswordLink` is limited per signed-in user. The set of operations that need no bearer token is now eleven, and the bodies keyed on a field are six.
- T-R5.3 §13.3 `app.set_password_tokens` (`00135_create_set_password_tokens.sql`, [`docs/plan/20-data-model.md`](Plan-20-Data-Model) D-55, §53).
- T-R5.3 §15 Three operations: `POST /auth/set-password/check`, `POST /auth/set-password` and `POST /auth/set-password/request`, and the error code `SET_PASSWORD_LINK_INVALID`. Two audit actions: `user.password_set` and `user.password_link_requested`.
- T-R5.9a §15 `createUser` (`POST /admin/users`, `people.users.manage`) adds an account of any role the caller may give: `{fullName, email, roleId, classId?, delivery}` answers `201 {user, temporaryPassword?}` with `Cache-Control: no-store`. The role must be one the caller may give (the Assistant `422 ROLE_NOT_ASSIGNABLE`, a role beyond the caller's own permissions `403 TARGET_ROLE_NOT_ALLOWED`, an unknown one `404`); `classId` only for a student-target role and only with `scope.all`, and never an archived class (`400`/`404`); an email in use in any letter case `409 EMAIL_TAKEN`. `email_link` creates the account with no password and queues the invite in the same transaction, so an invite that cannot be queued takes the account back with it; `temporary_password` shows the password once, marks it for change unless the centre allows keeping it, and answers `422 PASSWORD_SIGN_IN_DISABLED` while password sign-in is off. `created_by` is the actor.
- T-R5.9a §15 `createUser` and a user import read a name the same way (QC-N-3, QC-I-3): composed to NFC, trimmed, each run of white space one space; a name that is then empty, over 200 characters, holds a control, format, bidirectional or filler character or an unassigned code point, or holds no letter, digit, punctuation mark or symbol, is `400 VALIDATION_FAILED` on `fullName` (a file's row is `INVALID` or `REQUIRED`). The role is held against edits from the check to the commit and checked again, up to three times, when it changed in between (`409 STALE_WRITE`) (QC-N-2).
- T-R5.9a §5.4 `createUser` joins the operations that hand out a credential: 30 a minute and 300 an hour per signed-in user, after the permission check.
- T-R5.9a §15 The audit action `user.created {role, roleId, delivery}`, in both languages.
- T-R5.9a §15 `listUsers` (`GET /admin/users`, `people.users.manage`) is the Users table: every account whatever its role, newest first, ten, twenty or fifty to a page (`limit`, twenty by default). The Admins tab is the built-in Admin role, Students the strict student targets of §5, Teachers everyone else, and a disabled account stays in its role's tab; `facets` count all five tabs under the same `q`, `email` and `status`, whichever tab is shown. `q` matches the name and the email together ignoring case and accents, `email` is an exact match in any letter case, and `status` (`must_change_password`, `never_signed_in`) never reaches a disabled account. A row carries the role with its icon and colour, whether the account signs in with a password and with Google, its class count with the first class's name (a student's classes are the ones it has joined, anyone else's the ones it teaches, archived classes never), when it was last active, and its status.
- T-R5.9a §15 `getUser` (`GET /admin/users/:id`, `people.users.manage`) answers any account whatever its role, with who created it, up to 20 of its classes, what it owns (`ownedContent`: every class it teaches, archived ones too, and the tests, questions, media and assignments not deleted), the tests it is taking, up to 8 recent events (the last sign-in and its method, its own audit entries, a student's submissions and class joins) and `can {changeRole, resetPassword, disable, enable, signOut, transfer}` (`enable` joined with T-R5.9b). `can` is the guards' answer for this caller and this account: the subset rule for the first five; additionally never on oneself (`signOut` and `enable` apart) and, for `changeRole` and `disable`, never on the last active Admin; `changeRole` also needs `people.roles.manage`; `disable` is false for an account already disabled, `enable` true only for one; `resetPassword` is false for a disabled account; `transfer` needs `scope.all` and a disabled account.
- T-R5.9b §15 Seven operations act on one account or a batch, all `people.users.manage` but the first: `changeUserRole` (`PUT /admin/users/:id/role`, `people.roles.manage`, `{roleId}`), `disableUser` and `disableUsers` (`POST /admin/users/:id/disable`, `POST /admin/users/disable`, 1 to 100 ids), `enableUser` (`POST /admin/users/:id/enable`), `signOutUser` (`POST /admin/users/:id/sign-out`, `204`), `resetUserPassword` and `resetUsersPasswords` (`POST /admin/users/:id/reset-password`, `POST /admin/users/reset-passwords`, `{delivery: email_link | temporary_password}`, `no-store`; 1 to 100 ids for a link, 1 to 40 for temporary passwords). Each applies the guards in this order: the account exists (`404`), the subset rule (`403 TARGET_ROLE_NOT_ALLOWED`), not oneself for a role change, a disable and a reset (`422 CANNOT_ACT_ON_SELF`; one's own password changes through Change password, one's own sign-out is allowed), and the last active Admin (`409 LAST_ADMIN`). A reset of a disabled account is `409 ACCOUNT_DISABLED` and, while password sign-in is off, `422 PASSWORD_SIGN_IN_DISABLED`. A role change moves the account only to a role the caller may give (the Assistant `422 ROLE_NOT_ASSIGNABLE`), and a move of an account that owns classes, tests, questions, media or assignments to a role that opens no teacher workspace is `409 USER_OWNS_CONTENT` with the five counts in `details`. A role edited between the guard and the write is read again up to three times, then `409 STALE_WRITE`. Three new error codes: `LAST_ADMIN`, `USER_OWNS_CONTENT` and `PASSWORD_CHANGE_REQUIRED`.
- T-R5.9b §5 Every write that ends someone's access (a role change, a disable, a sign-out and each kind of reset) revokes the account's refresh families and moves its `session_epoch` in the transaction of the change, and forgets its cached principal after it, so the account's next request is refused (or authorised by the new role) at once on this machine and within ten seconds on another. A disable also revokes the account's unused set-password links and ends the messages still queued for it (`failed`, code `cancelled`, the sealed link erased); enabling it again restores none of them. A reset either sets a temporary password, marked for change unless the centre allows keeping it, or clears the password and queues a `reset` link, and ends the account's sessions and its older links. The last active Admin is protected twice, by the command, which locks every active Admin in id order first, so two Admins ending each other's access at once leave one, and by the `users_last_admin` trigger.
- T-R5.9b §15 `enableUser` and `signOutUser` answer `409 STALE_WRITE` as the other single writes do: when the account's role changed while it was being written, or when the database ended the write over a lock another write held, three times in a row. Nothing is written either way.
- T-R5.9b §15 The bulk forms never fail once an account is done: each account is its own transaction, and the answer is `{disabled, failed}` or `{items, failed}` with a row `{userId, code}` for each account that was refused, `code` being `NOT_FOUND`, `TARGET_ROLE_NOT_ALLOWED`, `CANNOT_ACT_ON_SELF`, `LAST_ADMIN`, `ACCOUNT_DISABLED`, `STALE_WRITE` (the account's role, or another write to it, kept changing while it was written; nothing was written to it) or `INTERNAL`. The audit rows of one call share one `batchId`.
- T-R5.9b §5 An account marked `must_change_password` can do two things until it has changed the password: read itself (`getCurrentUser`) and change the password (`changePassword`). Every other operation that needs a bearer token answers `403 PASSWORD_CHANGE_REQUIRED`, in both languages, after the disabled and session checks and before the permission check, whatever the console. The two operations declare `x-allows-temporary-password: true` in the contract, which only an operation open to `self` may; sign-in, refresh and logout are open and unaffected. The flag is carried with the cached principal, and `changePassword` forgets it on commit. The web sends a caller who gets this code to Change password; until it does, an old tab holding a temporary password sees the code on every call.
- T-R5.9b §5.4 Per signed-in user, after the permission check: `resetUserPassword` 5 a minute and 30 an hour, `resetUsersPasswords` 2 a minute and 10 an hour, `changeUserRole` and `disableUser` 30 a minute, `disableUsers` 10 a minute. `enableUser` and `signOutUser` hand out no credential and take none.
- T-R5.9b §15 Five audit actions, in both languages: `user.role_changed {role: {old, new}}`, `user.disabled`, `user.enabled`, `user.signed_out_everywhere` and `user.password_reset {delivery}`. A write that changes nothing writes no row.
- T-R5.10 §15 `transferUserContent` (`POST /admin/users/:id/transfer-content`, `scope.all`, `{toUserId, notify}`) gives everything a disabled account owns to another teacher in one transaction: every class it teaches and every test, question, question group, media asset and assignment it owns, deleted and archived ones too, so a reader sees all of it with one owner or all of it with the other. Who made a row stays. The answer is `{moved {classes, tests, questions, questionGroups, media, assignments}, leftBehind {imports, students}}`, counted as `ownedContent` counts, with the Word imports not finished, which stay with their creator, and the students the account created whom the recipient does not reach after the move, who stay too (an Admin adds them to a class). The guards run in order: the account exists (`404`), the subset rule (`403 TARGET_ROLE_NOT_ALLOWED`), the account is disabled (`409 USER_NOT_DISABLED`), and the recipient is another account, active and holding `workspace.teacher` (`422 INVALID_RECIPIENT`); a race lost three times is `409 STALE_WRITE`. Two new error codes, `USER_NOT_DISABLED` and `INVALID_RECIPIENT`; 10 a minute per signed-in user.
- T-R5.10 §15 The audit log gains `user.content_transferred` (the owner change as both account ids, never a name, and the counts), in both languages, and the teacher's bell a thirteenth kind, `content.transferred {teacherName, count}`, which has no switch, opens Classes and is sent only with `notify` and when something moved.
- T-R5.11 §15 Three operations for the Admin console's Classes, all `scope.all`. `listAllClasses` (`GET /admin/classes`, `?tab=active|archived`, `q`, `teacher=disabled`, `page`, `limit` 10, 20 or 50, default 20) lists every teacher's classes newest first as `{id, name, scheduleLabel, room, teacher {id, name, avatarUrl, disabled} | null, studentCount, joinCode {code, expiresAt, maxUses, usesCount} | null, createdAt}`, with `facets {active, archived}` for the search and filter and `disabledTeacherClasses`, the centre's live classes whose teacher is disabled. `q` matches the class's name or its teacher's, without case or accents; `joinCode` is `null` when the class has none or it cannot be read back. It shows full codes, so it is never cached and is limited per signed-in user to 60 a minute and 600 an hour. `createClassForTeacher` (`POST /admin/classes`, `{name, teacherId, scheduleLabel?, room?}`) answers `201 Class` with self-join on and, while the centre lets students join with a code, a new code issued with `rotateJoinCode`'s defaults in the same transaction (none while joining is off). `changeClassTeacher` (`PUT /admin/classes/:id/teacher`, `{teacherId, notify}`) answers `Class`; the class keeps its members, code and assignments, the new teacher reaches them through the class and the previous one no longer does. On both writes the teacher must exist, be active and hold `workspace.teacher` (`422 INVALID_RECIPIENT`); naming the class's current teacher changes nothing. Editing, rotating, archiving, restoring and adding members stay the teacher workspace's operations, which `scope.all` opens on any class.
- T-R5.11 §15 `class.created` gains `onBehalfOf` (the teacher's id) when an Admin creates the class, and the audit log gains `class.teacher_changed {teacher {old, new}}`, in both languages. The teacher's bell gains a fourteenth kind, `class.teacher_changed`, with no switch, opening Classes and sent only with `notify`: the new teacher's item carries `className`, the previous teacher's `className` and `teacherName` (who teaches it now), and a disabled previous teacher is not told.
- T-R5.11 §5.4 `GET` and `POST /admin/classes` leave the v0.7.0 alias (D-053): they reach the new operations, so a teacher's token gets `403` there instead of its own list. Every other alias path still rewrites until T-R5.36.
- T-R5.36 §5.4 The v0.7.0 alias is gone (T-R3.3): a former teaching path under `/admin/` answers the same `404 NOT_FOUND` as any path the contract does not declare, and the server no longer logs `legacy_admin_path`. Production logged no such line in the seven days before the change.
- T-R5.14 §15 Three operations import accounts from a CSV or XLSX file, all `people.users.manage`, the first two `multipart/form-data` (5 MiB): `previewUserImport` (`POST /admin/user-imports/preview`, `{file, defaultRole: student | teacher, delivery: email_link | sheet}`) answers the counts and writes nothing, `createUserImport` (`POST /admin/user-imports`, the same plus the caller's `requestId`) re-reads and re-judges the file and stores the job with its accepted rows in one transaction, `202 UserImportJob`, and `getUserImport` (`GET /admin/user-imports/:id`) reports the caller's own job; another user's is `404`. The same `requestId` of the same caller returns the first job and creates no second. The columns are `full_name`, `email`, `role` and `class`; a cell is refused with `REQUIRED`, `TOO_LONG`, `INVALID`, `DUPLICATE_IN_FILE`, `FORMULA_LIKE` (an address a spreadsheet would run as a formula, such as one starting with `+` or `=`, which the hand-out sheet could not carry as the address that signs in), `UNKNOWN_ROLE`, `AMBIGUOUS_ROLE`, `ROLE_NOT_ALLOWED` (beyond the importer's permissions), `ROLE_NOT_GIVABLE` (the Assistant), `UNKNOWN_CLASS`, `AMBIGUOUS_CLASS` or `CLASS_NOT_ALLOWED`, an address that already has an account is skipped and never changed, and the file's text is not stored. Eleven error codes: `USER_IMPORT_FILE_TOO_LARGE` (`413`), `USER_IMPORT_FILE_UNREADABLE`, `USER_IMPORT_FILE_EMPTY`, `USER_IMPORT_TOO_MANY_ROWS`, `USER_IMPORT_COLUMNS`, `USER_IMPORT_NOTHING_TO_CREATE`, `CSV_NOT_UTF8`, `XLSX_MACROS` and `XLSX_ENCRYPTED` (`422`), each worded in both languages with the way out, and none carries text of the file. Without the import worker or `SECRETS_KEY` the three answer `501`. Limits per signed-in user: 10 previews a minute and 5 imports an hour.
- T-R5.14 §13.3 `app.user_import_jobs` (`00136_create_user_import_jobs.sql`) and `app.user_import_rows` (`00137_create_user_import_rows.sql`), [`docs/plan/20-data-model.md`](Plan-20-Data-Model) D-56, D-57, §54.
- T-R5.14 §15 The audit action `user_import.requested {format, delivery, defaultRoleId, rows, existing, invalid}`, in both languages, under Imports (the audit log's Imports tab holds Word and user imports; the accounts a job creates are written as `user.created` under Accounts).
- T-R5.14 §15 The import worker creates the accounts. It takes the oldest queued job (or one still running 30 minutes after its claim) and settles its rows 25 to a transaction; each account is created by the importer, enrolled in its class when the row names one, given an invite when the job is delivered by email link or a temporary password when it is delivered by sheet, and audited as `user.created {via: import, jobId}`. An address that came to belong to an account after the file was read is skipped. The importer's rights are read again at the start of every batch, from the database and not from the API's cache: a disabled account, a lost `people.users.manage`, a role the importer may no longer give or a class without `scope.all` fails the job `IMPORTER_NOT_ALLOWED`, and password sign-in turned off before a sheet job finishes fails it `DELIVERY_UNAVAILABLE`. A job claimed three times without finishing is `WORKER_INTERRUPTED`. The accounts made before a failure stay, `UserImportJob.errorCode` names the reason and carries no text of the file.
- T-R5.14 §15 `downloadUserImportSheet` (`POST /admin/user-imports/{id}/sheet`, `people.users.manage`, the importer only) gives the temporary passwords of a sheet job once: a UTF-8 CSV with a byte-order mark, `no-store`, one line for each account the job created (`full_name`, `email`, `role`, `class`, `temporary_password`), a cell that a spreadsheet would run as a formula starting with `'` (an address of that kind was refused when the file was read, so the email and password cells reach the reader as they sign in), the content type `text/csv; charset=utf-8` and the file's name readable by a page on another origin. A student the worker could not place in the class (it was archived after the file was read) has the class cell blank. The same transaction erases the passwords, so a second request, a job that is not done, was sent by email, created no account or finished more than 24 hours ago answers `410 SHEET_UNAVAILABLE` (new error code), and another user's job is `404`. Audited as `user_import.sheet_downloaded {rows}` without a password. Limited to 5 a minute per signed-in user; `501` without the import worker or `SECRETS_KEY`. The passwords of a failed job are erased, so its accounts need a password reset.
- T-R5.14 §15 The audit action `user_import.sheet_downloaded` is added under Imports, in both languages.
- T-R5.14 §15 The sealed passwords of a sheet nobody downloaded are erased when its 24 hours end, by the daily housekeeping (`import_sheets`), which leaves the job and its rows as they are; the daily housekeeping (`import_jobs`) removes a job and its rows 30 days after it finished.
- T-R5.14 §15 Add user, Add student, Edit student and the user import refuse an address that holds a space, a control, a format or an invisible filler character, by one rule (`domain.HiddenInEmail`); the import reads `Name <a@b>`, `<a@b>` and `a@b (comment)` as Add user does and stores the bare address, and the student forms refuse the names Add user refuses. Sign-in and `validation.ParseEmail` are unchanged.
- T-R5.14 §15 The address rule also refuses the combining marks that draw nothing (the combining grapheme joiner, the variation selectors) and keeps accents; Edit student judges an address only when it differs from the stored one, so a student made before the rule can still be renamed; the address refusal is worded in both languages (QC-AD-1 to AD-3).
- T-R5.14 §15 The address rule also refuses U+17B4 and U+17B5; the Edit student form no longer refuses a student's stored address before the server sees it; the full-name refusals of the three account writers are worded in both languages (QC-AD-9 to AD-12).
- T-R5.9a §13 `users_search_trgm_idx` (`00138_index_users_search.sql`, [`docs/plan/20-data-model.md`](Plan-20-Data-Model) D-58): a gin trigram index on `app.immutable_unaccent(lower(full_name || ' ' || email))`, the expression the Users search compares with. It serves a search of three characters or more; a shorter one still reads the table. The migration ends with `ANALYZE app.users`, so the planner has statistics for the expression from the first request. No contract change.
- T-R5.24 §12 The Roles & permissions screen (`/admin/roles`, `people.roles.manage`) is a carousel with a card for each role (the Assistant's included), the permission matrix and an unsaved-changes bar. The matrix is an ARIA grid with one tab stop: the arrows move between cells, Home and End to the ends of a row, with Control to the ends of the table. A role header, or "Sửa quyền" on a card, frames that role's column (`?role=<id>`). The bar counts the cells that differ from what the server holds, so a cell turned back is not counted, and says how many test attempts are in progress right now when a role loses Take tests; Save sends one `setRolePermissions` with the revisions read, and a stale save reloads the roles and keeps the unsaved cells marked.
- T-R5.24 §12 A cell the caller cannot change stays focusable and answers `aria-disabled`, with its reason as title and description and its colours, never the element, at half strength. The reasons follow the server's order: the Admin's cells but Take tests, the Student's Take tests, the caller's own role (the Admin's Take tests apart), then the subset rule. The Student's and the caller's own are the two the deck does not draw; a cell the Admin has turned is marked with a ring.
- T-R5.24 §12 New role starts with the permissions of the role chosen under "Sao chép quyền từ", none by default: the Teacher, the Student or a custom role the caller may act on, never the Admin or the Assistant (segments up to four choices, else a list). A name another role goes by, stored or shown, in any letter case, is refused before the request and again when the server answers `ROLE_NAME_TAKEN`. Edit role sends only the fields changed against the card, with the latest revision, so a built-in role's name is stored only when the Admin renames it, and a save that changes nothing sends nothing. A role the subset rule keeps from the caller has its pencil `aria-disabled`. Neither dialog nor card offers Delete (DG-52). `FormDialog` gains the field kinds `icons` and `colors`.
- T-R5.8 §15 (third QC follow-up on the roles API, QC-X-15) A role's description is stored with CR LF and a lone CR as LF, so a client that sends Windows line endings is not refused for them; a tab is still refused, and the contract says so. The name and description rules (NFC, hidden and blank characters, the glyph rule) moved to `server/internal/shared/validation` (`Tidy`, `FirstHidden`, `HasGlyph`, `HiddenMessage`) so another module's names can use them.
- T-R5.22a §12 The Admin console's Users list (`/admin/users`, `people.users.manage`) is the first half of the screen: a segmented control (All · Teachers · Students · Admins · Disabled, each with the count `facets` gives under the same search), a search box and the table, with the Overview's `status` as one removable chip. Tab, `q`, `status`, page and size live in the URL (`?tab=&q=&status=&page=&size=`); a change of tab, search, state or size returns to page 1, and Clear filters keeps the size. Rows per page are 10, 20 or 50 (10 by default). The list is read with `placeholderData: keepPreviousData`, so the table stays on the screen while the next page loads. Bulk actions, the row menu, opening a user, Add user and Import users arrive with T-R5.22b, T-R5.23 and the second half of this task, and draw no control until then.
- T-R5.22a §12 A search of fewer than three characters (counted in NFC code points, after trimming) is not sent and the list shows its last answer with a line saying so (QC-N-15), because the server's trigram index serves three characters or more; the typed text stays in the box and the URL holds only what was sent, after a 300 ms pause. The box keeps its own text while the Admin types, so a navigation never takes a keystroke back; a change of the URL the page did not make (Clear filters, Back, a link) replaces the text. What is sent and written is the text in NFC, trimmed, cut to the contract's 200 characters, which the box also takes at most; one or two characters write nothing, so the page stays where it was.
- T-R5.22a §12 The page asked for is held to the contract's 1,000,000. A page past the end of the list goes to the last page behind the skeleton, never the empty state, and a page of an empty list stays the empty state. After Clear filters or removing the state chip, focus returns to the search box, and a visually hidden `role="status"` line, mounted before the first answer, says how many people the list holds ("Tìm thấy 7 người dùng.", "7 users found.") each time the answer changes. The role badge is in the foreground colour, and the remove button of a `ChipBox` chip has a hit area of at least 24px (24px on the small chip, 30px on the medium one).
- T-R5.22a §12 The table folds by the width of `<main>`'s content, not the window: the status column appears at 560, the role at 640, last active at 820, classes at 960 and sign-in at 1080; a column that is not shown folds into the user's sub-line (email · role · last active), and the status pill shortens ("Đổi mật khẩu") when last active is folded. Below 560 each user is a card in one joined frame. `DataTable` gains `cards`, which overrides the window-width choice between table and cards when a page decides by its own width; a table without a `card` stays a table.
- T-R5.22a §12 A status is drawn as the server decides it (DG-54): disabled, then on a temporary password, then never signed in, then active; a value this build does not know draws as active, or never signed in when the account has no last activity. Last active is a short relative time (D-017, `formatRelativeShort`: "vừa xong", "5 phút trước", "3 ngày trước", "2 tuần trước", then the date after four weeks; "now", "5m ago", "3d ago", "2w ago" in English) whose `<time>` carries the exact moment as its title. A user's initials follow DG-22; the Google mark in Sign-in is the one data indicator AGENTS.md allows.
- T-R5.22a §12 The Users list's rows carry checkboxes, and the selection holds across pages until the tab, the search or the state changes. The bulk bar offers Reset password and Disable, each one call for at most 100 accounts. Reset confirms with the delivery choice (a link by default) and refuses more than 40 temporary passwords before it calls; the passwords are shown once, with Copy all and Print, and every account a call did not reach is named with its reason and stays selected. Disable is a danger confirmation ("Vô hiệu hoá {n} tài khoản?"). With `scope.all` and `teaching.classes.write`, Add to class ("Thêm {n} người vào một lớp") picks one class from a search of the centre's active classes by class or teacher name (`GET /admin/classes`) and adds each account with `addClassMember`; one already in the class stays as it is, and one that is not an active student is named with "Chỉ thêm được học viên đang hoạt động." and stays selected. The rows have no menu, as the deck draws none. The search box shows at most 200 characters, counted in code points, whatever a link carries.
- T-R5.22a §12 Below 560px each user card carries its own checkbox under a "Chọn trang" row (`DataTable`'s `selectCards`), so the bulk bar is reachable at every width. A bulk call that reaches some accounts and not all says how many it reached above the list of the rest; Add to class counts its progress ("Đang thêm {done}/{total} người…") and cannot be cancelled while it runs, and a 429 or a 403 on one account reads as the product's sentence. The class picker, in Add to class and in Add user, has a loading line, an error with Retry and the three-character rule of the list's search (DG-221).
- T-R5.22b §12 A row of the Admin's Users list opens the user sheet at `?user=<id>` (440px, the whole width on a phone; Esc and close clear the address): the avatar, name and email; the role, shown only with `people.roles.manage`, as the deck's segments while every assignable role is built in and a select once a custom role exists, changed through a confirmation ("Chuyển {name} thành quản trị viên?", with the Admin's own body); the facts Status, Sign-in, Classes, Last active and Created; the actions `getUser`'s `can` allows, each hidden otherwise (Reset password with the delivery choice, Sign out everywhere with no confirmation, Disable with a danger confirmation that adds the classes the account teaches and a test in progress, Enable); and the recent activity. A temporary password is shown once, in a dialog outside the sheet, so Back cannot lose it; while it is shown the app refuses to leave the page and the browser asks before a reload or a closed tab. Each of the sheet's dialogs gives focus back to the control that opened it.
- T-R5.22b §12 Transfer content is offered for a disabled account that owns something (DG-56): a picker of the active teachers and Admins searched by name or email, the counts that will move, "Báo cho giáo viên nhận" on by default, and a warning naming the kinds the chosen recipient's role cannot edit (D-052), read from `GET /admin/roles` for a caller with `people.roles.manage`. The result lists what moved, the unfinished Word imports left with the account and the students the recipient still does not reach (D-051).
- T-R5.22b §12 "Thêm người dùng" (480px) takes Full name, Email, Role (Student by default) and the delivery. Email says "Nhập đầy đủ địa chỉ email" for a partial address once the field is left, and "Email này đã có người dùng" after a 300 ms pause when `GET /admin/users?email=` finds an account, or when the server answers `EMAIL_TAKEN`. Create is `aria-disabled` until the form is valid; an emailed link then opens the new account at once, a temporary password after its one showing. For a student role and a caller with `scope.all`, "Thêm vào lớp (không bắt buộc)" picks a class from the same search as Add to class, "Chưa vào lớp nào" by default; a class archived meanwhile says so and clears the choice.
- T-R5.22a (F-39) §12 The teacher cells follow the same rule: the question bank's and the question groups' Updated, the student list's Last active and the test card's "Edited …" use `formatRelativeShort`, and a cell's `<time>` carries the exact moment as its title. Sentences keep `formatRelative`, and the rule is in §12 as "Relative times, two forms".
- T-R5.20 §5 (D-022.2) `ai.credits.manage` opens the Admin console: a role holding it alone has the `admin` workspace, so it signs in to `/admin` (Overview and AI credits) instead of a 403 at `/app`. `workspace.admin` is now met by `people.users.manage`, `people.roles.manage`, `system.audit.read`, `system.settings.write`, `ai.credits.manage` or `scope.all`. No operation, permission or contract change; the web already reads `workspaces` from the server.
- T-R5.23 §12 The Users page's "Nhập CSV" opens the Import users dialog (520px): a CSV or XLSX file of at most 5 MB, the role for rows that name none and the email-or-sheet switch (DG-05). Each change reads `previewUserImport` again: new accounts, skipped addresses with up to five of them, the classes, and the refused rows under a disclosure of row, column and reason, every row code with a `vi` and `en` reason (D-039); a budget line when links outrun today's sending. "Nhập {n} người" stays paused with nothing to create, and its `requestId` is kept while the file is the same. The job is read every two seconds while the Admin is there, also with the dialog closed; when it settles the Users list is read again. The sheet's button stands under a warning that it downloads once and when it is erased; the dialog says it was downloaded only once the file has arrived, and a download lost after the server erased the sheet, a sheet taken elsewhere, a `410` and a failed sheet job each say to reset those accounts' passwords. While a sheet job runs or its sheet waits, the dialog asks the Admin to stay on the page and the tab asks before it closes. A file over 5 MB is refused before it is sent, with the CSV UTF-8 way out (D-013). §15 `previewUserImport`'s `classes` names only the classes a new account joins.
- T-R5.26 §12 The Admin console's audit log is at `/admin/audit` (`system.audit.read`), ten entries a page, newest first, with its category, search, date range (a preset or two custom days) and page in the address. The categories are the segmented control with the count each holds from `facets`, grouped for the language and shown at zero, which follow the search and the range and not the category. A row shows When (without its year, in the viewer's zone), Who (the system for an entry with no actor), Action (the `audit.action` sentence, humanised when the client has none) with a dot for its category, Entity, IP and a chevron, folding When, Entity and IP into the first two columns as the content narrows (700, 860 and 1040 px); it opens to show what it changed, as the old value struck through and the new one, any other detail the entry recorded, and the device. "Reset" clears the search and the range and keeps the category. An entry about a role, a question, a data export or an import reads as its type alone, because the server names only the rows of the kinds `AuditEntity.label` lists, and "deleted" is said only of those. A search is at most 200 characters, and a page past the last is replaced by the last.
- T-R5.26 §12 Export opens a dialog: a period (7 days, 30 days, this year, each ending today, opened on the shortest that reaches back to the first day of the range in force, or on this year, with a line saying the file leaves older entries out when the period chosen does not reach that day), a format (CSV or JSON) and, while a category or a search is set, "current filters only" (on at first), which narrows the file by those two. The range of the list is not sent; the period is the export's own. A period of more than 100,000 entries asks for a shorter one. One export runs at a time; while it runs the submit says so, and closing the dialog by any means cancels it. `DataTable` gains an `expansion` (a row opens a panel under itself) and a `hideHeader` column, `Segmented` groups the thousands of a count for the language, `Pager` draws no size control for one size, and the dropdown menu gains a radio item.
- T-R5.27 §12 The Admin console's API reference is at `/admin/api` (`system.api_reference`): the contract's OpenAPI and `info.version` and its endpoint count from `getApiReferenceSummary`, a card for each tag of the contract with its name and blurb in both languages (a tag the client has no words for is drawn by its name, and `api-groups.test.ts` fails when the contract has one), the base URL with Copy, the contract as `openapi.json` (the document the API serves, not the deck's `openapi.yaml`) and a button that makes the docs session and opens `/docs` in a new tab, opened in the click and cut off from the page. A group's card opens the reference at `#tag/{tag}`. The note says what is true: the session reads the documentation and does not call the API for the person (DG-10).
- T-R5.27 §12 R4's Settings no longer lists API reference. `/teacher/settings/api` goes to `/admin/api` for who holds `system.api_reference` and to Profile for anyone else.
- T-R5.24 §12 (QC-RP-3, -4, -6, -7, -8) The matrix's label column stays in view wherever the matrix scrolls sideways, which is from 8 roles at 1440 and 6 at 1024, and at any number at 360: 15rem wide, 10rem below a content width of 768px, with the group headings' text pinned beside it, so a cell is never toggled with its permission scrolled out of sight, and a focused cell scrolls clear of the column. A role description wraps at any character, so a long address stays inside its card. The carousel's dots wrap to a second row where one row would leave the screen. When the role chosen under "Sao chép quyền từ" is no longer offered after a refused New role, the dialog says so and holds Create until another choice is made, so what is drawn is what is sent. On the Admin card, whose surface inverts, the focus ring takes the card's foreground colour, which holds 3:1 in both themes.
- T-R5.25 §12 The Admin Classes screen (`/admin/classes`, `scope.all`) lists every teacher's classes from `listAllClasses`: Active and Archived with their counts, a search of the class's or the teacher's name, and `?teacher=disabled` as a removable chip. Class and Students always show; Teacher joins from a content width of 600, the join code from 760 and Created ("Th6 2026") from 900, and a folded teacher joins the sub-line. Rows open nothing. A code reads in full with Copy and Rotate beside it, Create code on a class without one; an archived class's code is not rotated (the server refuses it, `ErrClassArchived`), and an archived class admits no student, so the Archived tab draws its code as "—" with nothing to copy and its menu is Edit, Change teacher and Restore (DG-220). While joining by code is off, Copy, Rotate and Create stay, paused with the centre's sentence (D-028). New class picks the teacher from every active account of the Users table's Teachers and Admins tabs, a shared name followed by the email, the server's `INVALID_RECIPIENT` deciding; Edit class shows the teacher read-only with Change teacher beside it, and Change teacher tells both teachers unless switched off. Edit, rotate, archive and restore are the teacher workspace's operations.
- T-R5.25 §12 Every select's list is at most the viewport less 2rem wide, and an option or a chosen value too long for it is cut with an ellipsis; the full text stays the option's accessible name (D-056).
- T-R5.35 §8 The Admin's AI credits page is built at `/admin/ai` (`ai.credits.manage`, lazy): the month's pool (the figure at 28px; a 10px bar that turns warning from 75% and danger from 90%; a projection tick at the server's `onPace`, never one computed in the browser), the requests waiting, the teachers by the share of their allowance used, and the rules, docked through `StickyAside` from a content width of 900. One query, `["admin","ai-credits"]`, feeds the page and the sidebar's count of requests, so a request decided elsewhere leaves both on the next read. A `501 AI_OFF` reads as one sentence, draws no card and is not retried.
- T-R5.35 §8 A rule saves as it is chosen, one request at a time: the chosen option shows at once, a refusal puts the one in force back, and a figure the maintenance command set that the buttons do not offer is shown as an option too. The allowance dialog sends only what the Admin changed (a custom figure of 1,000 to 10,000,000 sends `custom: true` with `credits`, the default sends `custom: false`, the switch alone sends `paused`), a dialog closed without a change sends nothing, and a figure below what the teacher has used is the server's refusal, shown in the dialog. A custom teacher opens on their own figure, their allowance less what approved requests added.
- T-R5.35 §12 Where the page departs from the deck: "Add credits" is the deck's outline button, not the primary one the plan named; the pace reads "~156,100" because Be Vietnam Pro has no "≈" (`font-coverage.test.ts`); the Vietnamese "Near limit" is "Gần hạn mức" so the status column stays 124px beside "Chạm hạn mức"; a teacher's status pill and pencil wrap together, so the pencil is never alone on a line as the deck's own row leaves it between 560 and 640px; and `SettingsCard` takes `headerClassName` for the 14px 16px header the deck gives these two cards.
- D-055 §12 Assignment detail › Questions is the item analysis and its AI insights alone, as on main since v0.11.9 (#727). Settings › Test & timing's Test row links the test once its versions are read and, under the version's facts, says that students get the pinned version, or took it once the assignment is closed.
- T-R5.32 §5, §6, §8, §9, §13, §15, §16 The sections caught up with what R5 merged: eleven open operations and `PASSWORD_CHANGE_REQUIRED` (§5); the R5 guards and the new §5.7, Admin user management, with activity and statuses; Data & privacy and Plan & usage in §5.6; joining by code switched off in §6.2 and the per-user limits of the Admin's credential operations in §6.5; the Admin console and `/admin/exports/:id` in §8, without the "Availability: R5" line; the front door's policy in §9; the R5 tables, columns, the retention sweep, the maintenance role and its grants in §13; the Admin's classes, audit log, transfer, retention impact and API reference operations, the error codes and the removed answer in §15; and in §16 what R5 has built and what is still open. A second pass covers T-R5.1, T-R5.21, T-R5.30 and T-R5.36: the web's redirect of an old `/admin/*` bookmark stays with no release planned to remove it, independent of the server alias v0.12.0 removes (§5.4); no lookup of a pre-v0.8.0 code (§6.5, §13.3, with `class_join_codes_live_encrypted` in the table sketch); `join_codes.rotated` kept and no longer written (§15); the Overview and the working Users badge (§8); every console, the Admin's included, on the deck's geometry and the theme (§12); `getJoinCode`'s `legacy` always false and `getDashboard`'s dropped fields (§15); and §16 with only T-R5.34 open once T-R5.33 merged.
- H-04b §9 A tab that learns its session was taken over (a 409 on a save or a play, or a read that answers `superseded`) sends the events it holds once, under that session, and records nothing until it holds a session again. "Tiếp tục làm bài" keeps the tab's held session until the resume succeeds. §10.6 The pagehide beacon carries at most about 60 kB and leaves what it could not take buffered; submitting sends every waiting event; a reload is not an away episode.
- H-05 §7 An option or a blank keeps its id when its question is saved. In a write, one sent with an id the question holds is updated in place (ordinal, text, correctness and formatting, or a blank's accepted answers replaced under the same id); one sent without an id, or with an id the question does not hold, is created with a new one; one not sent is deleted. A held AI check finding therefore still names the same option or blank after the teacher saves the question, and the check's "Apply fix" no longer refuses for that reason alone.
- H-05 §15 `POST` and `PATCH /teacher/questions`, and the group member writes, follow the same rule for `options[].id` and `blanks[].id`. A create ignores every id it is sent. An id sent twice in one write updates once and creates the second. No migration, no new operation, no new permission, and no change to the contract's shape.
- T-R5.8 §15 Five operations under `/admin/roles`: `listRoles` and `createRole`, `updateRole` (`PATCH /admin/roles/:id`), `setRolePermissions` (`PUT /admin/roles/permissions`), all `people.roles.manage`, and `listAssignableRoles` (`people.users.manage`). A role is never deleted (DG-52). Seven new error codes: `ROLE_NAME_TAKEN`, `ROLE_NOT_ASSIGNABLE`, `ROLE_LOCKED`, `STUDENT_NEEDS_TAKE_TESTS`, `KEY_NOT_GRANTABLE`, `CANNOT_ACT_ON_SELF` and `TARGET_ROLE_NOT_ALLOWED`.
- T-R5.8 §5 Every role write is held to the subset rule (`access.CanActOn`): a caller acts only on a role whose permissions, `learning.take_tests` apart, are their own, grants or revokes only keys they hold, and never changes their own role's permissions, except the Admin role's `learning.take_tests` cell. A matrix save is one transaction and refused whole. It and `updateRole` make every cached principal on the machine that served them be read again on its next request.
- T-R5.8 §13.5 The app role may now insert roles, update the columns a role command changes and add and remove grants (`00129_grant_role_writes.sql`). It still cannot delete a role or write `app.permissions`.
- T-R5.8 §15 `createRole` and `updateRole` store a name and a description in Unicode NFC, so the composed and decomposed forms of one name are one name, and refuse a name that holds a line break or a control, format, line- or paragraph-separator character. At most 200 roles exist, the built-in four included; `createRole` past that answers `422 ROLE_LIMIT_REACHED`. `AssignableRole.studentTarget` says a custom role with no permission is a student target. The role operations promise propagation to another machine "within about ten seconds".
- T-R5.8 §13 Advisory lock `(73819, 44)` serialises role creation against the limit ([`docs/plan/20-data-model.md`](Plan-20-Data-Model) §28).
- T-R5.8 §15 `createRole` and `updateRole` refuse a name that has no letter, digit, punctuation mark or symbol (a lone combining accent, a variation selector), and, in a name or a description, any character that is not graphic: a control, format, line- or paragraph-separator, private-use or unassigned code point, and the blank fillers the Hangul filler, its two jamo forms, the halfwidth filler and the Braille blank. A description may still hold line breaks, as the Edit role dialog's text area sends them. The refusal names the first offending code point in `details`.
- T-R5.8 §15 The 60 characters of a name and the 300 of a description count the text after NFC. The schema's own bound on the text as sent is four times that (240 and 1200), so a name typed decomposed is no longer refused before it is composed.

**Changes since v0.114**

v0.11.11 is a patch release that finishes the owner's change request CR-001 (2026-10-19) to the design team's answer (`docs/design/deck/page-width-proposal/AI Generate Sections.dc.html`). No schema, no new operation, no new permission; `count` on `AiGenerateRequest` becomes any whole number from 1 to 8.

- §8 Generate in the builder has a **scope**: *Một phần* / *One section* (the form of v0.11.10, redrawn) or *Cả đề* / *Whole test*. The question style is two radio cards, each with a line under it, and starts from a passage only when the open section holds one. A standalone run names the section new questions join on a card with "Đổi" / "Change" and the switch "Hợp với phần này" / "Fit this section"; with the switch off the section is not read, the questions still land there and the topic is required. The count is a stepper from 1 to 8 (5). The footer names the ceiling: "Tối đa 200 tín dụng · còn {left} trong tháng này"; with less left than the ceiling it says so and the run does not start.
- §8 *Whole test* is a plan, one row per saved section in the builder's order: a count from 0 to 8, and for a section with passages "Theo từng bài đọc" / "Per passage" (the count per passage, into each passage's group) or standalone; its types (preset from the section's own) and its level (the section's commonest, or the shared level). A section with no title, instructions or questions cannot be planned. The plan is at most 40 questions and 5 calls. Each section, or each passage of a per-passage section, is **its own call** reserving its own ceiling, so the run states "Tối đa {200 × calls}"; the calls run together, the panel shows each section writing, done or failed, and a failed section is tried again alone, for its own ceiling, while the others stay. Results are grouped by section, with select-all per section; "Thêm {n} câu vào {k} phần" saves each section's picks in order, and when one save is refused the earlier ones stand, those picks leave the list and the panel names the section that failed.
- §8 A section removed while its questions wait is named, and the panel asks for another section instead of failing the save (DG-223).

**Changes since v0.113**

v0.11.10 is a patch release after the owner's request (2026-10-19, change request CR-001): "Generate questions" wrote only from a shared text, so a section of standalone grammar or vocabulary questions could not be filled from it. A topic was refused as too short, a pasted text gave questions that said "according to the passage" and landed without it, and nothing of the section reached the provider. No schema, no new operation, no new permission; the request gains two optional fields.

- §8 Generate has a **Question style**: *Standalone* ("Câu độc lập") or *From a passage* ("Theo bài đọc"). It starts from a passage where the page offers one (the builder with a shared-context group, "Explain results with AI") and is standalone otherwise (the bank, a test with no group). From a passage is unchanged. Standalone takes a **Topic or notes** of 3 characters or more, and every question carries what it needs to be answered and names no passage, recording or other question. In the builder, "Fit {section}" (on by default) sends a section: the one new questions join, or another saved section of the test chosen under it, an empty one included. It sends the section's title, its instructions and the type and prompt of every question in it, group members included, never a key; the topic is then optional, unless the section has no title, instructions or questions. The kept questions land in the section that was read; if that section was removed meanwhile, the panel says so and adds nothing (DG-222).
- §15 `AiGenerateRequest` gains `standalone` and `sectionId` (with `testId`, resolved only inside that test; another teacher's test or a section the test does not hold is `404`). `source` is 3 characters or more in the schema; a source read from a passage still needs 40. One call, the same ceiling and limits. A draft whose prompt repeats, word for word, a question of the section or an earlier draft of the same answer is dropped, and so is a standalone draft that points at material it does not have ("according to the passage", "in the recording", "the conversation").

**Changes since v0.112**

v0.11.9 is a patch release of two hotfixes after the owner's report (2026-10-19). The first: "Make a variant" did not work on a real test. The owner's test had all its questions inside shared-context groups, and a variant read only the standalone questions, so it answered "There is nothing for the assistant to read yet." (`422`), the limit v0.11.4 stated. A long test of standalone questions failed another way: one call for the whole draft, with room for 6,000 tokens of answer, could not come back inside the 60 seconds a call has, the proxy's idle timeout, so the teacher saw `503 AI_UNAVAILABLE`. No schema, no new operation, no new permission and no change to a request or a response.

- §8, §15 "Make a variant" covers the members of a test's groups as well as its standalone questions, in the builder's order and numbering, each with its group's passage. A member's changes are written to the copy's own group (a copied test's groups are its own), a standalone question's to a duplicate of it, as before. A member whose group fixes the order of its options is not reordered, and a member that answers a gap of its group's passage is not reworded. The v0.11.4 limit below is lifted.
- §15 One `makeTestVariant` request is a bounded pass, like the bank clean-up: it reserves its 300 credits once, asks about 8 questions per call, at most five calls at the same time inside 45 seconds, and ends with one settlement of what the calls were billed. The changes of every call that answered usably come back in paper order; a call that failed or ran out of time leaves its questions out of the answer, so the variant copies them as they are. Only a pass in which no call gave a usable change is `503 AI_UNAVAILABLE`.

The second (#727, web only): the Questions tab of Assignment detail drew more than the deck.

- §12 Assignment detail > Questions is the item analysis and its AI insights alone, as the deck draws it; the version card and the read-only paper below it are gone, and the version's facts stay in Settings > Test & timing.

**Changes since v0.111**

v0.11.8, the other two hotfixes, from the email round-trip review (D-032, D-034): a quoted address could be stored and then not printed back, and one account's login budget could be sidestepped by spelling its address differently on each try. No schema, no new operation, no new permission and no change to a response. The AI panel hotfix of the same release is in the entry below.

- §15 Every contract `email` field (login, `createStudent`, `updateStudent` and any other `format: email` parameter) admits a value only if the bare address it yields parses again to the same address. `"qc tp"@example.com` is refused with `400 VALIDATION_FAILED` naming `email`, and no row is written; `Name <addr>` and a quoted atom that needs no quotes (`"a"@x.co`, stored as `a@x.co`) are unchanged. Rows already stored are not repaired; [`docs/setup/operations.md`](Setup-Operations), "Stored emails the API cannot print", has the read-only query to run before and after the release.
- §6.5 `POST /auth/login` counts one account once, however its address is written: the 10-a-minute per-address-and-email and the 20-an-hour per-email budgets key on the lower-cased bare address, the one the sign-in looks up, so `N <a@x.co>`, `"a"@x.co`, `a@x.co (note)`, `A@X.CO` and ` a@x.co ` spend one budget. The limits do not change. A value that does not parse keeps its own key and is refused `400` as before.

**Changes since v0.110**

v0.11.8 is a patch release of three hotfixes. This entry is the first, after a teacher's report (2026-10-14): closing an AI panel threw its results away, and getting them back meant running the assistant, and paying for it, again. The other two, from the email round-trip review, are in the entry above.

- §8 An AI panel keeps its session while the page that opened it stays open. Closing the drawer by Esc, the backdrop, Close, Cancel or "Open question" does not end it: the setup fields, a run still in flight and the suggestions a run answered are there when the entry point is pressed again, and a run that finishes while the drawer is closed is waiting in it, and says so in a toast ("Finished. Open it to see the results.", or "It didn’t finish. Open it to see why.") whose Open reopens that drawer; a run the teacher stopped, or whose page was left, says nothing, and the toast goes once the drawer is open again, and when the page is left. While another drawer is showing it waits for that one to close. Done, a primary's successful write and Start over end it, and so does leaving the page or opening another test, which also aborts a run that has not answered. The bank's "Open" on a near-duplicate still leaves the page and so ends the clean-up.
- §8 A check's finding whose question is no longer in the test is left out of the list and its count. Generate's "Add {n} to {section}" names, and writes to, the section the builder is on when the questions are kept, not the one it was on when they were made; a group the passage came from stays the destination.
- §8 A check's one-click fix names an option or a blank by id, and the server gives a question's options new ids whenever it is saved, so a finding held across a save can no longer be applied. "Apply fix" then fails in the panel with a sentence ("This fix no longer matches the question ..."), writes nothing, keeps the finding and does not report success; "Open question" and "Dismiss" are still there. The bank clean-up's "Tags added to {n} questions" counts the questions the write changed, and says so when it changed none.

**Changes since v0.109**

A clarification, no behaviour change (ledger F-33).

- §7 The `true_false` answer form is legacy input. The engine writes `choice` for a true/false question, and the server grades both.

**Changes since v0.108**

v0.11.7, a hotfix after the owner's report (2026-10-14): dragging a question into a group and out again left a second bank question each time ([`docs/plan/74e-e1-group-move.md`](Plan-74e-E1-Group-Move), "After release").

- §7.3 A member copy remembers the bank question it was made from. Dragged out of its group with its content as it was copied, it goes back as that original: the copy is removed, the original takes its place in the section at the drop position, and no bank question is added. A copy that was edited since stays a new bank question, as before, and the builder says it was saved as a new question because it had been edited. A copy whose original is deleted, is another teacher's or is already in the test leaves as a bank question without a word. A move between groups or within one keeps the memory.
- §15 `POST /teacher/tests/:id/questions/move` answers `restored` and `editedCopy` beside `copied`. No new operation or permission. One nullable column, `questions.copied_from_id`, and its index ([`docs/plan/20-data-model.md`](Plan-20-Data-Model) D-50, §48).

**Changes since v0.107**

E1: v0.11.6, after a teacher's escalation the owner decided on 2026-10-14 that a question can be dragged into a shared-context group in the builder and out of one ([`docs/plan/74e-e1-group-move.md`](Plan-74e-E1-Group-Move)). It reverses D4's default, which kept a bank question out of a shared group ([`docs/plan/74d-d4-deck-update.md`](Plan-74d-D4-Deck-Update) Q8, DG-186).

- §7.3 A standalone question dragged into a section's group becomes a member copy and the bank question stays. A member dragged out keeps its id and becomes a bank question and a unit of its section. A member moves between a test's groups, or within its own, in place. A member that a material gap is bound to does not leave its group. The test revision and the revision of each touched group guard the move. The next publish freezes the new structure, and a version diff against the draft reads a copy into a group as one question removed and one added.
- §8 The builder's outline: a grip on each member row, the group's header as a drop target, and a menu and a keyboard path for every move.
- §15 `POST /teacher/tests/:id/questions/move`, the only operation added. No migration, no new permission, and no change to a published version, a deal or an attempt.

**Changes since v0.106**

v0.11.4, a hotfix after the owner's report (2026-10-14).

- §8, §15 "AI check" reads the members of a test's shared-context groups as well as its standalone questions, in the builder's order and each with its group's passage; a question's number is the builder's, one per question counting across the sections. It answered "There is nothing for the assistant to read yet." for a test whose questions were all members of a group, because it read only the standalone questions of a section.
- §8, §15 "Make a variant" still covers standalone questions only. A variant duplicates bank questions and writes each change to the duplicate, and a group's members cannot be duplicated that way: the members are copied as they are, and a test whose questions are all members answers the same message.

**Changes since v0.105**

v0.11.3, a hotfix after a teacher's report (2026-10-14).

- §12 The builder's Generate adds its questions where their source belongs: from a passage a shared-context group holds, to that group as new members; from pasted text, a topic or nothing, to the section, as before. The builder used to append every generated question to the section, so questions written from a group's passage landed outside the group that shows it.

**Changes since v0.104**

D4, T-D4.18: the release review of listening (#602).

- §11.3 Leaving the test page forgets every remembered place, as a reload does, so coming back to the same attempt or starting another spends a play. The text said "cleared with the attempt"; the player restored a place after the page had cleared it, and a new attempt in the same tab could resume one for free.

**Changes since v0.103**

D4, T-D4.12: the engine and the teacher's AI surfaces described as D4 built them. No behaviour changed in this version; the text caught up with T-D4.4 to T-D4.10a, T-D4.22 and T-D4.36 to T-D4.38.

- §9 The engine shows one question at a time, except a run of a cloze's gaps, which is one screen with its own line, chips and gap card, stepped over as a whole; every gap keeps its number, square, flag and points (T-D4.10a). A section's title and instructions stand above each of its questions, not only the first (T-D4.5). The stimulus pane's kicker and heading and the question pane's surface and widths are stated. "Navigation" replaces "Footer": the sections rail from 900px, or 1180px beside shared content, with the key hint in the footer; the grid button and the question sheet everywhere else, a bottom sheet below 768 and a 560px card from it; three square states; no strip (T-D4.4). The arrows move by screen, and Esc also closes the drawer.
- §12 "One breakpoint, 768px" is the shell's and the engine's chrome; a new bullet records the engine's other thresholds (420, 900, 1180, the drawer's 88% up to 420px, and the 1024px sizes) and their one width source. The touch-target bullet names the rail's 34px squares, the drawer's handle and close button and the sheet's 44px and 42px squares in place of the strip; the engine's question column is 720px alone. The recording card's lime track is the audio player rule's one exception.
- §10.4 The assignment's Flagged count leaves out voided attempts, as T-D4.22 built it.
- §8 The grading card and Assignment detail › Questions draw a line, not nothing, while "Let AI read student answers" is off; Settings › AI assistant says the date the allowance resets and shows a waiting request. No "Availability: D4" marker is left in §8 or §12.

**Changes since v0.102**

D4, T-D4.21b: Grading when nothing is left to mark, and papers ready to finish.

- §8 The grading page's empty states and its "Sẵn sàng hoàn tất" list: "Đã chấm xong tất cả" only after a complete check of the papers, each paper's check read fresh before Finish, the next paper's check after a Finish, and the list folded below the panes while answers wait. Finish stays explicit.

**Changes since v0.101**

D4, T-D4.16: the teacher's three previews draw the take-test engine in their frames.

- §7.3 and §12 The builder's preview, Test detail and the import's "Preview and create" hold the take-test engine, answerable, with what is chosen kept only while the preview is open and nothing saved, recorded for integrity or counted as a play. The header has the "Student view" chip in Submit's place and no leave button; the timer's place holds a pill reading "––:––", named "The time limit is set when the test is assigned"; the save line reads "Answers here are not saved."; Finish says "This is a preview. Students submit here." (DG-188).
- §12 The engine's 1024px sizes and its 44px floor follow a preview frame's width, so the phone frame on a wide window draws a phone's controls.

**Changes since v0.100**

The bank clean-up is a bounded pass, not one call (T-D4.32 follow-up 1).

- §15 One `cleanUpQuestionBank` request reserves its 200 credits once, makes at most five calls to the provider at the same time inside 45 seconds, and ends with one settlement of what the calls were billed. Tags are suggested for the first 200 questions without any, 50 to a call; duplicates are looked for by comparing every pair of the questions read by their words, and one call judges the closest pairs, cut to the best that fit 100,000 bytes, at most 20 returned. The 300,000-character cap and the first-60 cap are gone; `truncated` also covers a part of the pass that failed or ran out of time, a duplicates call cut to fit its size, and a search for look-alikes that stopped at its work limit. The shapes of the request and the response did not change.

**Changes since v0.99**

D4 follow-ups: the grading leave guard counts a filled score, and the phone's shared content is described as T-D4.7 built it.

- §12 On the grading card, leaving the page with a score filled from the suggestion and not yet saved asks first ("Rời trang khi điểm chưa lưu?"), as a typed comment already did.
- §7.3, §9 and §12 Below 768px a group's shared content is a drawer from the left over the question, opened from a handle at the screen's edge or by a swipe, not the "Ngữ liệu | Câu n" switcher T-D4.7 removed. The Panes bullet says how it opens, closes, nudges the first time and keeps its place; nothing it describes changed in the product.

**Changes since v0.98**

D4, T-D4.40: the AI assistant (D19 to D22, decided by Thuong on 2026-10-10). The server side is built (T-D4.30 to T-D4.33); the web surfaces are T-D4.34 to T-D4.39, and all have shipped: T-D4.34, the panel and the builder, bank and Test detail entry points; T-D4.35, the question editor's "Write with AI" and "Suggest wrong options"; T-D4.36, the grading card's "Suggest a score"; T-D4.37, Explain results; T-D4.38, Settings › AI assistant; and T-D4.39, the import card.

- §1.3 The assistant suggests and never decides, and its credits are a budget, not a payment.
- §2 The provider is Anthropic's API, called through `platform/anthropic` behind the ai module's `Completer` port. Two tiers, their models and their prices are configuration, and no model identifier is committed. With `ANTHROPIC_API_KEY` unset the assistant is off.
- §8 The teacher's AI surfaces, Settings › AI assistant, and the Admin "AI credits" page (Availability: R5; until then `cmd/maintenance ai-credits`).
- §12 The panels' rules: the acceptance rule, the disabled-with-reason rule, the credit note and the failure states.
- §13.10 The six AI tables, the two constraints that make the pool a hard stop, and the append-only `ai_usage_ledger`.
- §15 Sixteen operations under `/teacher/ai/*` and `/admin/ai/*`, `PublicStatus.ai`, `UserPreferences.ai`, `readWithAi` on the import, three notification kinds (twelve in all), the AI error codes and the rate limits.
- §16 "Read with AI": a scanned PDF is read by the assistant when the teacher's import asks for it, and is refused as before when it does not. The "no OCR" and "text layer only" sentences say so.
- §17 Decision 4: cloud AI processing is on for the assistant's features (D19), with per-feature minimisation (D20) and a pool-constrained budget (D21).
- "Changes since v0.7" and "Changes since v0.41": the sentences that kept cloud processing a candidate and ruled out OCR are marked superseded for these features.

**Changes since v0.97**

D4, T-D4.9: a recording that cannot be paused (DG-183).

- §11.3 With `allowPause` false the card's button is inert while the recording plays (`aria-disabled`, 45% opacity) and the status says the recording can't be paused, before the first play and while it plays. A pause from elsewhere (a headset button, another recording, leaving the question or the group, a lock) still happens, reads "Paused", and Resume continues it for no play; nothing new is recorded.

**Changes since v0.96**

D4, T-D4.8: the recording card in the stimulus pane, and what spends a play (DG-193).

- §9 A shared recording's card stands at its audio node in the stimulus pane, the drawer below 768px, and no longer in the question pane; with several recordings each card is headed by its node's label.
- §11.3 The engine's player is the deck's recording card: a 52px button (Play, Pause, Resume, Play again), the track, the time and a play counter, and a status line. A play in progress keeps its place for the tab's life when its question or group is left, and starting one player pauses the others.
- §11.4 A play is spent when playback starts with no play in progress; a resume spends none and sends no `audio_play`. A place that cannot be put back counts as a play.

**Changes since v0.95**

The import workspace of the approved page-width design (DG-207, Decided).

- §8 Upload and setup and Processing are one page per import: the Sources pane beside the status pane, stacked below 960px of content. `/teacher/imports/new` is the draft and starting it replaces the address with `/teacher/imports/:id`, which stays the same through every state; a committing or committed import redirects to its confirm page. Pasted text is read as it is typed in the status pane, listing only what needs checking.

**Changes since v0.94**

The page frame's follow-up (DG-205): the lists' columns follow the approved sketch, and Settings caps its columns.

- §12 The lists follow the design's sketch: Assignments shows Assigned to from 1240px of content, Submitted from 760 and a To grade column from 900; the Imports history adds Source from 1240. Settings' fields take at most three columns.

**Changes since v0.93**

R4, F-68 web part: the media library says what becomes of a replaced or deleted file, before and after.

- §11.2 The Replace and Delete dialogs say, before the action, that the old file is kept for the published tests that use it (each test counted once) and deleted seven days after none does, or, when none does, deleted for good seven days later and not restorable, and offer the file's download. The toast after it names the date from `previous.deleteAt` or `deleteAt`, or that the file is kept for the tests that hold it. The Storage card counts `heldBytes` in what is used and lists the held and the pending files with the earliest date. A replacement refused for room while published tests hold the file says the library needs room for both files, and a 429 says how long to wait. No bell, no restore (DG-206).

**Changes since v0.92**

R4, F-68 hardening: the sweep can be switched off, and its last step survives the end of its time.

- §11.2 `MEDIA_RETENTION_SWEEP` (`on`, the default, or `off`) stops the media sweep on the machines that read it. Once the sweep has deleted an object it finishes the mark, the audit row and the commit under their own time, and logs the file at ERROR if it still cannot. A bank question's write that names a removed file in that instant answers as a missing file, not a 500.

**Changes since v0.91**

The design team's page-width design, approved by the owner on 2026-10-12 (DG-205, Decided). Numbered v0.92 to stay clear of v0.90, the deck update on `work/deck-d4`.

- §8, §12 Every route in `TeacherLayout` renders in one page frame: the full content width up to `--page-max` (1600px), centred beyond it at every width, 2560 included, inside gutters of 14, 28 and 40px. A route's handle no longer declares a width (it was 1320 by default, 1080, 860, 720 or full); the import review alone keeps `width: "full"`. Containers fill the frame; a field is at most 480px wide and prose at most 72ch. The student app's columns are unchanged.

**Changes since v0.90**

R4, F-68 (v0.90 is the deck update on `work/deck-d4`): a replaced or deleted media file is kept for the tests that use it, then removed.

- §11.1 The quota counts the library and the replaced or deleted files that something still uses, so a replacement that published versions hold needs room for both files. `replaceMedia` answers `previous` (the old file, the versions that hold it, a URL to download it, and when its object goes), declares its 429, and `deleteMedia` answers 200 with the same shape where it answered 204. `usage` gains `heldBytes`, `pendingBytes` and `pendingDeleteAt`.
- §11.2 A file that left the library stays in storage until seven days after nothing names it, then the API's sweep deletes its object and marks the row; nothing restores it and nothing notifies the teacher.
- §13.3 `media_assets` gains `unreferenced_at` and `purged_at`; a trigger on the six tables that name a file refuses a purged one and stops the wait of a retired one (migrations 00111 to 00113, [`docs/plan/20-data-model.md`](Plan-20-Data-Model) §45).
- §15 The media lines.

**Changes since v0.89**

D4, T-D4.13 (DG-183): a teacher can stop students pausing a recording.

- §7 `AudioPolicy` gains `allowPause: boolean`, default true. A student receives `StudentAudioPolicy`, the same four fields all present, for a question's audio and for a group's recording.
- §11.1 The audio controls are four: `maxPlays`, `allowSeek`, `showTranscriptAfterSubmit` and `allowPause` ("Students can pause", default **true**), on a question's audio and on a group's recording. A create that leaves it out stores true. An update that leaves it out keeps the stored value, of the same question by its id, of a group's member question by its id in the bundle and of a recording by its id, so a tab loaded before the release or a recovery draft from the device cannot switch pausing back on; an audio policy or a recording that is new in the request is a create. Publish, restore as a draft, duplicate and group copy carry the value, and a version freezes it.
- §13 `questions.audio_allow_pause` and `test_version_questions.audio_allow_pause` are nullable and read as true when NULL; `group_recordings.allow_pause` and `test_version_group_recordings.allow_pause` are `boolean NOT NULL DEFAULT true` (migrations 00114 to 00117).
- §15 `createQuestion`, `updateQuestion`, `createQuestionGroup` and `updateQuestionGroup` accept `allowPause` and answer with it; the student's paper, the preview and the result send `StudentAudioPolicy`.

**Changes since v0.88**

R4, M1 of the v0.10.0 release review: a device's choices from v0.9.0 move to the account once.

- §5.4 After sign-in or a session restore, a theme, language or "Larger text in tests" the account does not hold, and that this browser stores as a choice made there (`quizzivy.theme`, `quizzivy.locale`, `quizzivy.testText`), is applied and saved to the account once, through the same writes Settings uses. A value the account holds always wins; nothing is written when no valid choice is stored, nor for a value the app copied there from an account; a failed save keeps the device's choice on screen, says nothing, and is tried again at the next sign-in.

**Changes since v0.87**

R4, F-67: a replaced legacy join code keeps its use count.

- §6.1 The sealed code `jobs.RotateLegacyJoinCodes` issues keeps the old code's use count with its expiry, use cap and creator, and no longer starts at 0 uses. A class whose legacy code had reached its cap gets a code that is used up (`JOIN_CODE_EXHAUSTED` on the next join), not one that admits `max_uses` more students; its teacher issues a new code when they want to admit more. A code below its cap keeps what was left of it, and a stored NULL cap stays NULL with its count carried.

**Changes since v0.86**

R4, F-66: a sign-out finishes when the client has gone.

- §5.4 `POST /auth/logout` revokes the refresh family under its own ten-second budget, which the end of the request does not cancel, so a tab closed during sign-out still ends the session. A refresh keeps running on the request's own context; the window it leaves (a rotation committed whose answer never arrives) is recorded under R-06 in [`docs/plan/30-risks.md`](Plan-30-Risks).

**Changes since v0.85**

R4, the sections brought level with the release (T-R4.50, the Tech Lead's half). No behaviour changes: each line below is a body section that still described the console before R4.

- §2, §3, §5.4 The teacher's tree is `/teacher/*` in `TeacherLayout`; `TeacherWorkspace` holds it, `StudentArea` and `homePathFor` send staff to `/teacher`, and a `/admin/*` address redirects to the same path under `/teacher` until R5 builds the Admin console at `/admin`. `AdminLayout` is gone.
- §7.1 Prompts and explanations are written in the rich editor for every teacher; the opt-in `VITE_RICH_QUESTION_EDITOR` is gone. Options stay plain inputs unless `VITE_RICH_OPTION_EDITOR` is on.
- §8 The teacher's routes and screens as R4 built them, with the shell: the sidebar, its stored state, the 768px drawer and the content-width thresholds.
- §9, §12 The teacher console follows the theme; nothing forces light any more.
- §10.4 The teacher's integrity view (D8): the roster's focus-loss count and flagged rows, the attempt sheet's compact timeline, the attempt page's Integrity tab, one danger tone for "Flagged".

**Changes since v0.84**

R4, the sections brought level with the release (T-R4.50, server half). No behaviour changes: each line below is a body section that still described an earlier state or never described an R4 change.

- §6.1, §6.4, §6.5, §13.3, §13.5 The legacy rotation is done, not planned. The text now says what `jobs.RotateLegacyJoinCodes` does at start-up (per-class transaction under advisory lock `(73819, 41)`, the two-minute budget, what the new code keeps, the audit, the teacher's notice) and what stays until R5 (the scheme-1 lookup for a revoked or expired row). The class screen shows a code in full, at `/teacher/classes/:id`.
- §11.1 A question's media is one audio file or one image; an image carries `mediaAlt` (1 to 1000 characters), which belongs to the question, is frozen at publish, reaches students beside `media`, and is refused for any other media. Replacing a file with one of the other kind is `415 MEDIA_KIND_MISMATCH`.
- §13.3 The media library's columns and the size limit by kind (D-29), the question and frozen level and skill (D-31), `test_versions.change_note` (D-32), the assignment's review options and note (D-34, D-35), the rule that an attempt in progress follows its window and an attempt starts under the window as it stands when it commits, the notification tables (D-28) and the import draft counters and text source columns (D-40, D-41). §13.7 records a data-only migration with a Down that does nothing (00103, D-38).
- §15 The test versions' operations and fields (`changeNote`, `testUpdatedAt`, `assignmentCount`, the diff), `MonitorRow.extendedTo`, the Word import operations including `pasteImportSource`, and the notifications' kinds, switches and producers. The teacher's lists are offset-paginated by `page` and `limit`; the `cursor` parameter the tests, questions and media lines named does not exist, and only `GET /me/notifications` is keyset.
- §16 The pasted-text source as built: the paste mode of the upload page, plain text only with `TEXT_MARKS_UNAVAILABLE`, the 100,000 code-point and 20,000-line bounds, the conventions `rules-v3` reads for text sources, and the one-line answer key read in Word and PDF files too (#233). Recognition is `rules-v3`, no longer `rules-v2`.

**Changes since v0.83**

R4, an archived class takes no new join code (F-64):

- §6.4, §15 `rotateJoinCode` (`POST /teacher/classes/:id/join-code`) on an archived class is
  `409 CLASS_ARCHIVED`, a new `ErrorCode`, and writes nothing: the class's current code, if it has
  one, stays as it was. Nobody can join an archived class (its code answers as an unknown code, in
  the preview and in both joins), so a code issued for one was a dead secret that read as live. The
  class is found for the caller first and checked for archiving after, inside the transaction that
  holds the class row, so another teacher's archived class still answers `404` as a missing class
  does, and an archive racing a rotation is ordered with it by the row lock: one that committed
  first is seen and refused, one that arrives later waits for the rotation. An Admin with
  `scope.all` reaches the class and is refused with `409`. `revokeJoinCode` stays allowed on an
  archived class, and restoring the class (`archived: false`) lets it rotate again. The web app
  already hid the action (PR #509); the server now refuses it too.

**Changes since v0.82**

R4, a NUL character in a request (F-24):

- §15 The character U+0000 is refused with `400 VALIDATION_FAILED`, wherever the request carries
  text: a string or an object member name anywhere in a JSON body (the JSON a `text/plain`
  beacon carries too), a query parameter's name or value, and a decoded path segment. PostgreSQL
  stores it in no `text` or `jsonb` value, so every free-text field, every free-form `meta` and every
  `q` or `tag` search answered `500` before. The refusal names the field by its dotted path
  (`options.1.text`, `tags.0`; for a member name, the object that holds it) or the parameter, in
  the message, as the validator's other refusals do, and in `details` as `{ field: message }`. It is decided in the one
  place the contract is enforced: it covers the nine open operations too, after the rate limiter
  has counted the request. A backslash followed by the characters `u0000` (JSON `\\u0000`) is ordinary
  text and is not refused. The file name of a media upload or replacement is refused the same way
  when it holds U+0000 (`400 VALIDATION_FAILED` naming `filename`; an RFC 2231 `filename*` could
  carry one past the multipart parser, and `POST /teacher/media` answered `500`). A Word import's
  file name with any control character was already `415 IMPORT_SOURCE_UNSUPPORTED`.

**Changes since v0.81**

R4, `closeNow` before the window has opened (F-63):

- §15 `closeNow` closes an assignment now, so it needs a window that has opened. A request with
  `closeNow` and `window.opensAt` still ahead of now is `400 VALIDATION_FAILED` naming `closeNow`,
  whatever the assignment's status: a scheduled assignment closed now, an open one given an
  opening ahead, a closed one given an opening ahead. All three answered `500` before, because the
  schema requires `closed_at >= opens_at`. On a closed assignment this takes the case "closed now
  beside a window that opens later" away from `409 ASSIGNMENT_CLOSED` (v0.81); a window that opens
  after an early close the assignment already keeps, with no `closeNow`, stays `409`.
- §15 `closeNow` is a field of a PATCH. A `POST /teacher/assignments` ignores it, as the contract
  said ("PATCH only"): a new assignment is never closed, and a create with `closeNow` and an
  opening ahead answered `500` before.

**Changes since v0.80**

R4, a closed assignment is opened again only by `reopenAssignment` (DG-160):

- §15 `PATCH /teacher/assignments/:id` no longer reopens a closed assignment. Judged at the request's
  clock, an assignment that is closed, by its window or by an early close, stays closed: a window
  that would make it `scheduled` or `open` again, or start after the early close it keeps, answers
  `409 ASSIGNMENT_CLOSED`, the code `extendAssignment` and the student overrides already answer
  for a closed assignment. Reopening it goes through `POST /teacher/assignments/:id/reopen`, which
  requires a reason and writes `assignment.reopened` to the audit log; a save that moved the close
  made it open again through `assignment.updated`, with neither. Nothing else about a closed
  assignment changes: the stored window, an earlier close, `closeNow` and every other field are
  saved as before, and so is a later close on an assignment closed early, which stays closed
  because a save never lifts an early close.

**Changes since v0.79**

R4, a bell counts, lists and clears only its own console's notifications (DG-170):

- §15 `getTeacherSummary` (`GET /teacher/summary`), `getMySummary` (`GET /me/summary`) and
  `listNotifications` take an optional `audience` query parameter, and `markNotificationsRead`
  an optional `audience` in its body, each `teacher` or `student`. With one, the unread count,
  the page and the marking cover only the kinds that console shows. The teacher's are
  `attempt.submitted`, `attempt.flagged`, `assignment.closing`, `class.joined` and
  `join_codes.rotated`; the student's are `assignment.opened`, `assignment.due_soon`,
  `assignment.extended` and `result.ready`. Every kind belongs to one of the two. The audience
  narrows a marking by ids as it narrows "mark all": an id of the other console's kind is
  skipped, as another user's id is, and answers 204 all the same. Without an audience every
  kind is covered, as before. Any other value is 400 `VALIDATION_FAILED`.
- §15 An account that holds both consoles (an Admin with "Take tests") has two bells that neither
  light nor clear each other. Both bells passing `audience` is the web's part of DG-170.

**Changes since v0.78**

R4, ownership is validated (T-R4.49, T-R3.2):

- §13.3 Migration 00106 validated the `NOT NULL` of `classes.teacher_id` and of `owner_id` on
  `tests`, `questions`, `question_groups` and `media_assets`, and dropped the triggers and
  functions that filled an owner for the v0.7.0 binary's inserts. An insert that omits an owner now
  fails with `23502`. The previous binary (v0.9.0) names the owner in every insert.

**Changes since v0.77**

R4, the legacy role goes (T-R4.49, T-R3.1):

- §5.2 An access token carries the user, its times and the session epoch, and no role. A token
  minted before this release still names one, and it is ignored.
- §7 `Role`, `User.role` and `CurrentUser.role` are gone. A caller's authority was already
  its permissions; a client that wants to know whether the signed-in user only learns reads
  `workspaces`.
- §13.2, §13.3 `app.user_role`, `users.role`, its index and the trigger `users_sync_legacy_role`
  are dropped by 00105; `users.role_id` is `NOT NULL`, validated. The previous binary (v0.9.0)
  never names the column.

**Changes since v0.76**

R4, the bulk password reset and the student filters (T-R4.20):

- §5.4 and §15 `POST /teacher/students/reset-passwords` (`people.students.reset_password`)
  takes `studentIds` (1 to 40, no repeat) and answers `200` with `items` (`studentId`,
  `fullName`, `email`, `temporaryPassword`) for the students it reset and `failed` (`studentId`,
  `code`) for the others, each list in the order asked, with `Cache-Control: no-store`. A
  failure is `NOT_FOUND` (another teacher's student, an account that is not a student, a
  disabled student and a missing id are one answer), `FORBIDDEN` (the subset rule),
  `STUDENT_SHARED` (someone else also reaches the student; a holder of `people.users.manage`
  resets them) or `INTERNAL` (a fault, logged with the student's id and the cause, never the
  password). The call answers `200` even when every student failed, and never fails once a
  student is reset, because its answer is the only place the passwords exist; a lost answer
  is recovered by listing `mustChangePassword=true` and resetting again.
- §5.4 Each student is reset by the single reset's own write, after the same guards in the same
  order, in a transaction of its own: the hash, `must_change_password`, the session epoch, every
  refresh family and the audit row `student.password_reset` change together, and the student's
  cached principal is forgotten after the commit. Two students are worked on at a time, inside
  `MAX_CONCURRENT_PASSWORD_HASHES`. A cancelled request starts no further student and keeps
  those already reset.
- §5.4 A temporary password, from `createStudent`, `resetStudentPassword` and
  `resetStudentsPasswords` alike, is three words and a two-digit number, `word-word-word-NN`,
  about 24.4 bits (it was `word-word-NN`, 18.45), so that guessing it at §6.5's sign-in limit
  (20 an hour per email) takes about 560,000 hours on average, where it took about 8,900. Nothing
  else about it changes.
- §6.5 `resetStudentsPasswords` 2/min and 10/h per signed-in user.
- §15 `GET /teacher/students` takes `classId` more than once (a student in any of those
  classes, counted once; a single value works as before) and `mustChangePassword`; its facets
  count the same students as its list.

**Changes since v0.75**

R4, the class schedule and room, the end-of-day expiry, class averages and the codes in the class
list (T-R4.18):

- §6.1 A code issued with `expiresInDays` n works through 23:59:59 on the day n days after today
  in the issuer's calendar zone: the profile preference, or `Asia/Ho_Chi_Minh` when there is none
  or it cannot be read. The day is counted on the wall clock of that zone, so a daylight-saving
  change cannot move it, and a code made at any hour of a day expires at the end of the same day.
  An Admin who rotates a teacher's class is the issuer, and the Admin's zone counts.
- §6.4, §15 `listClasses` rows are `ClassListItem`s, which repeat `Class` with `joinCode` read in
  full. `withCodes=true` opens each row's code, and only for a holder of `teaching.classes.write`;
  a code opens in the list exactly when `getJoinCode` would open it for the same caller and class
  (through the same read, so a legacy code, or one sealed under a key the server no longer holds,
  shows `null`, and a code that does not authenticate shows `null` and is logged by class without
  the code). A caller without the permission who asks gets `null` codes and no error. Every
  `listClasses` answer is `Cache-Control: no-store`, and the operation is limited to 60 a minute
  and 600 an hour per user, as `getJoinCode` is. Pickers do not ask for codes.
- §7, §15 `Class` gains `scheduleLabel` (1 to 120 characters) and `room` (1 to 60), both nullable,
  and on teacher responses `averageScore`, an `AttemptScore`: the sum of earned over the sum of
  total points of the best graded attempt (the highest share, the later attempt on a tie) of each
  live member on each assignment that targets the class, with the unmarked manual answers of those
  attempts as `pendingManual`. A student who left, a disabled student, a voided attempt and an
  attempt not yet graded count for nothing; `null` when nothing is graded. `createClass` and
  `updateClass` take `scheduleLabel` and `room`: trimmed, blank is none, and on update an omitted
  field keeps the value while `null` or blank clears it.
- §9, §15 A student's class (`GET /app/classes`) gains `scheduleLabel`, `room` and
  `teacherAvatarUrl`, each `null` when there is nothing to show, and still no count, member list,
  code or average. The class a student joins carries the schedule and room but never an average
  or a code.
- §13.3 `classes.schedule_label` and `classes.room`, nullable, migration 00104.

**Changes since v0.74**

Composed text on the server (F-37, FONT-1):

- §12 Typography: the server stores the text a person types composed to NFC, so "stored as
  typed" (v0.67) no longer holds for it. A write composes the plain fields (titles,
  descriptions, names, notes, reasons, tags, accepted answers, transcripts, alt text, file
  names), the `text`, `label` and `alt` of a prose document and the Markdown of a legacy one,
  and the text a student types in a text or fill-in answer when it is saved. A document and
  the plain text kept beside it are composed together, so the text still equals the
  document's projection. Emails, passwords, tokens, join codes, ids, links and the published
  versions are never composed. NFC shortens Vietnamese, but a few scripts grow when composed:
  a value that composing leaves over its limit is answered as any other invalid value, 400
  `VALIDATION_FAILED` naming the field (an import commit answers a refused question the same
  way; a group answers 422 `group_content`), never as a server error. A name or a file name
  that comes from a provider or a file is kept as it came, and a student's save is never
  refused over it.
- §13 Migration 00103 composes the rows written before, in the same plain fields, without moving
  `updated_at`. It leaves the published versions, a student's saved answers and every prose
  document, with the plain text beside it, as they are: those are composed when next saved.
  A view still composes what it draws, because those rows can stay decomposed.

**Changes since v0.73**

R4, the starter questions (T-R4.31b, T-R4.34):

- §7.1 The builder's and the group composer's starter prompt is created as rich text, so a new
  question in either opens in Rich text; while its text is still the starter it opens empty
  under the placeholder, and the starter stays stored until the first edit.

**Changes since v0.72**

R4, the next version number (F-46):

- §7 and §15 `Test` gains a required `nextVersion`: the number the next publish takes, one more
  than the highest version ever published, deleted or not (`tests.last_published_version + 1`),
  so it is 1 for a test never published. Deleting the newest version, which is allowed while
  it is not the default, does not lower it. The publish command and every read of a `Test`
  (`getTest`, `listTests`, the answer of a write) take it from the same function, so they
  cannot disagree. The test detail's draft banner and publish dialog name it in place of the
  highest listed version + 1, which named 3 where the server assigned 4 (VER-30).

**Changes since v0.71**

R4, profile photo (T-R4.8):

- §15 `PUT /me/avatar` (`self`, multipart, a file of at most 2 MiB in a request of at most
  2 MiB + 16 KiB) stores the caller's photo as a 256×256 PNG made from the centred square of a
  PNG or JPEG whose sides are each 200 to 2048 pixels, EXIF orientation applied and every
  other metadatum dropped, and answers `CurrentUser`; `DELETE /me/avatar` clears it and
  answers the same. `CurrentUser.avatarUrl` is a presigned GET valid 24 hours. A new
  `ErrorCode`, `IMAGE_DIMENSIONS` (415), answers sides out of range, an image that would need
  more memory to decode than the server allows (48 MiB) and a JPEG of more than 32 scans;
  `MEDIA_TOO_LARGE`, `MEDIA_TYPE_UNSUPPORTED` and `MEDIA_UNREADABLE` keep their meaning.
  `PUT` is limited to 10 an hour per user. `User` (someone else) carries no photo yet.

**Changes since v0.70**

R4, signed-in devices (T-R4.9):

- §5.2 Signed-in devices. `GET /auth/sessions` lists the caller's live sessions, and `DELETE
  /auth/sessions/{familyId}` and `POST /auth/sessions/revoke-others` end one or all but the
  caller's. The location shown is where the device last signed in or last refreshed, not where
  it first signed in. Both writes move the caller's session epoch, so the caller's own next
  request answers 401 and recovers through the single-flight refresh. A request whose refresh
  cookie names no live session of the caller is answered 401 by both writes; the client's normal
  refresh then fails and the sign-in overlay shows.
- §6.5 `DELETE /auth/sessions/{familyId}` 10/min and 60/h and `POST /auth/sessions/revoke-others`
  5/min and 30/h, per signed-in user.
- §13.5 `refresh_tokens.geo_label` (1 to 80 characters, nullable), migration 00102.
- §15 The three operations, `Session`, and the error code `SESSION_IS_CURRENT`.

**Changes since v0.69**

R4, the skills of a published version (F-43):

- §15 `TestVersion` (`publishTest`, `listTestVersions`) gains a required `skills`: the sorted
  distinct skills of the questions the version froze, a group's members included, from the same
  six values as `Test.skills`. A version whose questions carry none, which is every version
  published before T-R4.15, answers `[]`. It is read from the version's own rows, so editing the
  draft or the bank after the publish does not change it.

**Changes since v0.68**

R4, notification producers and due-time items (T-R4.10b):

- §15 Who is told, and when. A notification is written after the change that caused it has
  committed, under a budget of its own that the end of the request does not cancel; a
  failure is logged and never fails the request. The teachers are the assignment's creator
  and the teachers of a target class the student belongs to (`visibility.PaperReaders`, the
  rule that lets a teacher see a paper, read the other way), each once, so a teacher of
  another class is told nothing about this student. `attempt.submitted` merges the papers
  handed in on one assignment into one notification per fifteen minutes, a timed-out paper
  being a hand-in; `attempt.flagged` is written once, when the integrity policy flags a
  paper, and never for a teacher's own flag or under `warn`; `class.joined`, which has no
  switch, on a join by code. The student is told `assignment.extended` when `notify` is
  true on an extension (everyone whose close it moved) or on an override that moves a
  close (those it gave time past the assignment's own close), and `result.ready` when a
  teacher finishes grading and the review policy shows the score at that moment. A
  `result.ready` notification carries the title and the attempt, never a score.
- §15 Due-time items. `GET /me/summary` and `GET /me/notifications` first write what the
  passing of time has earned the caller, at most once in five minutes per caller in the
  serving process; there is no timer and no job. A moment older than seven days is not made
  up, a row the caller already holds is left as it is, read or not, and a switch that is
  off writes nothing. For a student: `assignment.opened` (when the assignment opened or was
  published, whichever is later), `assignment.due_soon` a day and an hour before the
  student's own close, override and early close included, while they have handed nothing in
  and have an attempt left and the test was available at that moment, the day's only while
  the hour's is not yet due (a student who first reads inside the last hour gets the
  hour's alone), and `result.ready`
  at the close of an `after_close` release for a paper with nothing waiting for a mark. For
  a teacher: `assignment.closing` an hour before the assignment's close, with the number of
  students they reach who have not handed in and whose own close is the assignment's. A
  close that moves earns its reminders again.
- §9 The Test intro says "We will notify you when it opens." under a test that has not
  opened for a student whose "Test due soon" switch is on, and "You can start once it
  opens." otherwise.

**Changes since v0.67**

R4, duplicate, item analysis and the results export (T-R4.13):

- §15 `POST /teacher/assignments/:id/duplicate` (`teaching.assignments.write`) takes
  `{classIds}` and creates a draft that pins the same version and keeps the original's
  time limit, attempts, shuffle flags, review options, integrity policy and note to
  students. Its window opens now and lasts as long as the original's; it is assigned to
  the classes named and to no student by name, and is owned by the caller. An original the
  caller does not reach answers `404`, one whose version the caller may not assign answers
  `409 TEST_NOT_PUBLISHED`, and a class the caller does not teach answers `400` on
  `classIds`.
- §15 `GET /teacher/assignments/:id/item-analysis` (`teaching.grading`) answers
  `{handedIn, items}`: for each question of the pinned version, hardest first, how many
  papers answered it and the share that earned its full points. The papers are, for each
  student the caller reaches, the latest attempt that is handed in and not voided. A
  question left unanswered counts against it, a manually marked answer not yet marked
  counts for neither side, and a question no paper has a mark for has a null rate and
  comes last.
- §15 `GET /teacher/assignments/results.csv?ids=` (`teaching.grading`, 1 to 50 unique ids)
  downloads a UTF-8 CSV with a byte-order mark: a row for every student of each assignment
  whom the caller reaches, a student who has not started included, with the attempt the
  monitor shows for them. Its times are in the caller's own time zone, and its headers and
  status words follow `Accept-Language`. A cell a spreadsheet would run as a formula is
  written with a leading `'`. An assignment the caller does not reach answers `404` for the
  whole request, and more than 20000 rows answer `422 VALIDATION_FAILED`. A caller may
  download 10 files a minute and 60 an hour.
- §15 `GET /teacher/assignments` takes `q` (the test's title or the name of a target class
  the caller reaches, ignoring accents) and `classId` more than once (any of the classes),
  and its facets follow both. Every assignment carries `questionCount`.

**Changes since v0.66**

Characters the brand font draws (FONT-1, DG-141):

- §12 Typography: the italic faces are loaded for every upright weight. Every character
  the UI draws is in the loaded font faces; a symbol the font lacks (arrows, ⌘, ⏎, ⇧, ≤,
  ≥) is an icon, or a character it has, such as the en dash for a range.
  `font-coverage.test.ts` holds the source and the locales to it.
- §12 Typography: content is shown in NFC. Be Vietnam Pro's subsets lack the combining
  circumflex, breve and horn, so decomposed Vietnamese would draw in a fallback font. The
  rich content editor composes what it writes; a plain field, the Markdown source and a
  student's answer are stored as typed and composed where they are drawn (F-37 proposes
  composing stored text on the server).

**Changes since v0.65**

R4, extensions and per-student overrides, second half (T-R4.12b):

- §13 An attempt in progress follows a change to its window. `POST
  /teacher/assignments/:id/extend`, `PATCH /teacher/assignments/:id` (a later close),
  `POST /teacher/assignments/:id/reopen` and `PUT
  /teacher/assignments/:id/student-overrides` set the deadline of each attempt in
  progress to the earlier of its start plus its student's time limit and its student's
  close, in the transaction that changed the window, and only where that is later than
  the deadline it has. A deadline never moves earlier: removing an override (`DELETE`),
  setting a shorter time limit or a shorter close, and closing early leave a running
  attempt where it is, and so does an attempt whose deadline has already passed (judged on
  the database's clock), which is over whether or not it has been swept and is not revived.
  Each attempt moved is audited as `attempt.extended` with the old and new deadline and the
  cause. An override moves only the attempts of the students it
  names.
- §13 An attempt starts under the window as it stands when it commits. A start that is
  racing an extension stores the extended deadline, or is itself lengthened by the
  extension, whichever commits first; it is never left on the close it read before.
- §15 `closesAt` of an override must be ahead of the database's clock, not the API
  server's.
- §15 `MonitorRow.extendedTo` carries the time a student's own override closes when that
  is later than the assignment's effective close, and is absent otherwise. An override
  that closes sooner than the assignment says nothing. Closing an assignment early does
  not take an override away: a student whose override reaches past the close stays open.
- §13.9 The maintenance window's extension also moves the close of each student override of
  a published assignment that falls inside the window, by the window's length, and writes
  an `assignment.override_extended` audit entry per override. The operator's role needs
  `SELECT, UPDATE (closes_at)` on `assignment_student_overrides` (release checklist).
  `extendAssignment` and the two override writes take the same advisory lock (73819, 40)
  shared, as a start does.

**Changes since v0.64**

R4, extensions and per-student overrides, first half (T-R4.12a):

- §13 New table `assignment_student_overrides`, one row per assignment and student, that
  gives one student a later close, a longer time limit (1 to 600 minutes) and up to 10
  more attempts, with a required reason (1 to 500 characters). It cascades with the
  assignment and with the student, and a row must change something. Migration 00101.
  A missing row is the assignment as everyone has it.
- §15 `POST /teacher/assignments/:id/extend` moves the close later for everyone
  (`teaching.assignments.write`) and answers `409 ASSIGNMENT_CLOSED` for a closed
  assignment, which is reopened instead. `PUT`, `GET` and `DELETE` on
  `/teacher/assignments/:id/student-overrides[/:studentId]`
  (`teaching.attempts.intervene`) set, list and remove one student's override. A request
  names only students of the assignment the caller reaches; a student who is not one
  answers `422 VALIDATION_FAILED` for the whole request. A field the request names
  replaces the stored one and a field it leaves out keeps it. Every write is audited with
  the old and new values.
- §9 The student's card, intro, start and result read the student's own window: the later
  of the assignment's close and their override's (which lifts an early close), their time
  limit, and the attempts they were given. An assignment that closed for everyone else
  reads open to a student whose override is still ahead. A result released `after_close`
  is withheld until that student's own close; the class average still waits for the
  assignment's. Nothing in a student's payload says an override exists or why.
- An attempt already in progress kept its deadline in this version; v0.66 (T-R4.12b) recomputes it.

**Changes since v0.63**

R4, assignment review options, the note to students and the live lock (T-R4.11):

- §13 `assignments` gains `review_release` (`on_submit` or `after_close`, default
  `on_submit`), `review_show_class_average` (default false) and a nullable
  `student_note` (1 to 500 characters once trimmed). Migrations 00099 and 00100; every
  default is a constant, so nothing is rewritten.
- §14 `Assignment.review` carries `release` and `showClassAverage`, and `Assignment`
  carries `studentNote`. On a write the three are partial: omitted, they keep what is
  stored, and `studentNote: null` clears the note.
- §15 While an assignment is `open`, a PATCH that changes `testVersionId`,
  `durationMinutes` or `maxAttempts` answers `409 ASSIGNMENT_LOCKED`; nothing else locks.
- §9 A result released `after_close` is withheld until the assignment's effective close
  (score, marks, answer key, explanations and the grader's comments) and carries
  `releasesAt`. With the teacher's switch on, a released result of a closed assignment
  carries `classAverage` once at least 3 students qualify. The Test intro draws the
  teacher's note and says in its score sentence when the score comes.

**Changes since v0.62**

R4, the content editor's Rich text and Markdown modes (T-R4.64, DG-110):

- §7.1: rich prose is how a prompt and an explanation are written, no longer
  an opt-in behind `VITE_RICH_QUESTION_EDITOR`, which is removed. A field opens
  in the form it is stored in, and a field with no text opens as rich text;
  the builder's and the group composer's starter prompt was stored as Markdown
  until T-R4.31b and T-R4.34 created it as rich text (see v0.74).
  "Switch to Markdown" and "Apply conversion" are the only ways the stored form
  changes, each behind its confirmation; Markdown is refused while a
  fill-in-the-blank prompt holds a gap. Markdown gains GitHub's tables and
  `~~strikethrough~~`, for the teacher and for the student, and no other GFM
  syntax. Default, not yet confirmed by Thuong.

**Changes since v0.61**

R4, alt text for a question's image (T-R4.62a):

- A bank question whose media is an image carries optional alt text of 1 to 1000
  characters, returned to teachers as `mediaAlt` and frozen into the published
  version with the rest of the question, so a later bank edit never reaches a
  version. Students receive it beside `media` in the paper and in the result; it
  is a description for a screen reader, not part of the answer key.
- A value for a question whose media is not an image is refused with a field
  error on `mediaAlt` (400 `VALIDATION_FAILED`). A write replaces the stored
  value, so an update that leaves it out clears it. Restore as draft and a
  duplicated group carry it, and the version diff counts a changed alt text as a
  change to the question's media. Migrations 00097/00098 add nullable columns
  without backfill ([`docs/plan/20-data-model.md`](Plan-20-Data-Model) D-33, §37).

**Changes since v0.60**

R4, content editor frame (T-R4.63, DG-115):

- §7.1: a formatted paste leaves the images inside copied content out, unloaded,
  and counts them in its preview, instead of refusing the whole paste. Every
  other refusal stays; a paste holding only images, and a pasted or dropped
  file, are refused with a notice. Default, not yet confirmed by Thuong.

**Changes since v0.59**

R4, question metadata and authoring compatibility (T-R4.15):

- Teacher question reads and authoring carry nullable level and skill; draft test
  lists expose distinct sorted skills. Published metadata stays frozen through
  later bank edits and draft restoration.
- New authoring accepts at most eight choice options. Stored reads, bodyless
  copies, publication and restoration preserve legacy longer arrays. Migrations
  00087/00088 add nullable metadata without backfill. Local PG18 up/down/up,
  isolated app/migrate behavior and unchanged critical canaries pass. A separate read-only copy of the previous database reports zero oversized
  questions among 64 bank and 23 frozen rows; no cloud DDL was executed.

**Changes since v0.58**

R4, import processing presentation (T-R4.37):

- The teacher processing page follows the deck for file and pasted-text sources,
  preserving real run stages, revision guards, cancellation, retention and review
  states. Text failure titles and recovery copy do not guess which source failed.
  Paste intake editing remains T-R4.57; run-event history remains unavailable.

**Changes since v0.57**

R4, account preference adoption (T-R4.7):

- Server-authoritative account preferences, reactive date displays and same-page
  actor/cookie/cleanup ordering are complete. Teacher wall-clock inputs remain
  fixed-HCM until T-R4.43; full profile controls and photo operations remain
  T-R4.43 and T-R4.8. This task completion is not a production release.

**Changes since v0.56**

R4, private caller profile and preferences (T-R4.7, staged):

- §7, §15 Public users gain optional display name/avatar; only the caller gains
  phone, locale, zone and preferences. Self profile PATCH preserves omitted keys
  and supports explicit clearing of display name/phone. Preferences merge top-level
  keys with bounded, closed payloads and atomic audits.
- §8 The Dashboard zone port now reads the caller's stored valid zone, defaulting
  only a stored NULL to Vietnam time. §13 records migrations00085/00086.
- Frontend account preference adoption, actor/cookie ordering and reactive date
  display remain the staged companion's acceptance gates. Existing datetime
  input parsing stays fixed to Vietnam time; full profile controls/photo follow
  T-R4.43/T-R4.8. No completed frontend or release is claimed by this record.

R4, private pasted-text sources (T-R4.55):

- §16 Adds plaintext exam intake, source character counts and text evidence using
  the existing private upload lifecycle. Recognition conventions and paste editing
  remain separate T-R4.56 and T-R4.57.

**Changes since v0.55**

R4, import history read model (T-R4.21):

- §16 History adds search-scoped status facets and nullable counts from the
  current review body. Repeated statuses are OR-ed; Processing includes all
  four active statuses. Legacy uncomputed counts remain unknown, and a pending
  machine candidate never replaces the counts of the teacher's current edits.

**Changes since v0.54**

R4, import history and source upload presentation (T-R4.36):

- §16 History uses one responsive card/grid with URL-backed filters and real
  pagination. File intake keeps selected files and the title across Source mode
  changes. Facets, text metadata and paste intake follow in T-R4.21, T-R4.55 and
  T-R4.57; their data and operations are not synthesized by the presentation.

**Changes since v0.53**

R4, read-only grading queue (T-R4.14):

- §8, §15 Teachers can read pending manual answers grouped by student or frozen
  question, with complete counts and a deterministic first200-item prefix.
  Historical paper reach and the existing explicit Finish operation are preserved.

**Changes since v0.52**

R4, teacher home and shell counts (T-R4.19):

- §5 Both home operations use the caller's own teaching scope, admins included;
  repository-wide reads and the attempt list retain their existing scope.
- §8, §15 The dashboard adds live taking counts, range-bound calendar submissions,
  today's assignment events and recent activity; the nav gets its own summary.
  Grading is permission-aware, calendar queries use the actor-zone port and
  application clock, and nullable graded scores retain their existing meaning.

**Changes since v0.51**

Round 5, the merged fixes and their limits:

- §9, §15 A tab names its held session on each attempt read; a superseded
  answer stays read-only and preserves another session's local draft (#337).
- §9 A deadline lock rearms automatic submission without replacing a closed
  or superseded lock (#353, #337).
- §10.1, §10.6 A question's blocked seek records `audio_seek` (#339).
- §10.4, §10.6 Sequence numbers use a server-calibrated offset and local
  increments; cross-tab order and uniqueness are not guaranteed. The timeline
  follows its session and sequence comparator (#338).
- §10.6 A shared recording reports its end and block; duration is elapsed
  device wall time since the latest start, with pairing limits (#340).
- §11.3 A blocked play keeps its player, and an aborted start shows no
  expired-link card (#339).
- §15 The body-limit reader answers `408 REQUEST_INCOMPLETE`; the earlier
  body-key reader can still hide an incomplete request (#342).
- §15 Every JSON-body operation declares the validator's 400 response (#346).
- §5.2 Own sign-out removes `next` in that tab's guard; the second-tab expired
  card remains open work (#355, #375).

**Changes since v0.50**

R4, "Teacher workspace" (v0.10.0, [`docs/plan/74-r4.md`](Plan-74-R4)):

- §11.1 Audio may be 50 MB; an image stays at 10 MB, and the length stays at
  five minutes (DG-63). A teacher's media library has a quota, 5 GB by
  default. A file can be renamed in the library, audio can carry a default
  play limit, and an image's size in pixels is recorded at upload. §15 lists
  the search, the "not used" filter and `PATCH /teacher/media/:id`
  (T-R4.17a).

**Changes since v0.49**

R4, "Teacher workspace" (v0.10.0, [`docs/plan/74-r4.md`](Plan-74-R4)):

- §6.1 At each start-up the API replaces every join code held only as its
  SHA-256, and neither revoked nor expired, with a sealed one that keeps its
  expiry and use cap, and tells the class's teacher once in the app. The old
  code then answers as any replaced code does (T-R4.22).

**Changes since v0.48**

A code nothing sent leaves the contract, and the sections are brought level
with six fixes to the web app:

- §15 `ALREADY_ENROLLED` is removed from `ErrorCode`: no server version ever
  sent it (#315).
- §15 A path outside the contract answers `404 NOT_FOUND` and a path under a
  method it does not serve answers `405 METHOD_NOT_ALLOWED` with `Allow`, both
  in the envelope. `HEAD` is answered as `GET` without a body on the operations
  that need no token (#308).
- §9 A draft a closed tab left behind is sent under the session that wrote it
  before "Tiếp tục làm bài" gives the student a new one. A refusal that can
  never become a save drops it; any other failure keeps it, and the attempt is
  not resumed (#330).
- §10.6 Leaving the engine while the attempt goes on sends the buffered events
  through the beacon and keeps the sequence (#331).
- §10.6 A question's audio player records `audio_ended` and `audio_blocked`
  beside `audio_play`. §10.4 A play with no recorded end shows no duration and
  is not called ongoing (#314).
- §10.1, §11.4 A question's play is counted by
  `POST /app/attempts/:id/audio-play`; the three audio events report it and
  change no count.
- §11.3 The total a player shows is the server's probed length when it is
  known (#321).
- §11.3 The player's file is
  `web/src/features/media/components/AudioPlayer.tsx`.
- §9 Once the server has said the time is up, the timer and the Submit
  dialog's time left read 00:00 (#329).
- §5.2 A sign-out closes the "Vui lòng đăng nhập lại" overlay if it was raised
  while the sign-out was on its way (#328).

R4, "Teacher workspace" (v0.10.0, [`docs/plan/74-r4.md`](Plan-74-R4)):

- §5 In the teacher workspace the six content lists (tests, questions,
  question groups, media, imports, assignments) hold the caller's own rows for
  every caller, the Admin included: `scope.all` no longer widens them. It
  still reads and edits by id, and still widens the lists of classes, students
  and attempts and the dashboard. §16 says the same of the import history
  (DG-53, T-R4.54).

**Changes since v0.47**

The contract's descriptions, brought level with four fixes:

- §15 An error's `message` follows `Accept-Language` on every operation; the
  field sentences and publish violations the rules word do not yet (#284).
- §15 `publishTest` reports a question whose media file was deleted as a
  violation, not a 500 (#287).
- §15 A JSON body that repeats a member name is refused, unless the server
  filled a default into it (#288).
- §15 `createDraftFromTestVersion` answers `RESOURCE_REFERENCED` when a
  question of the draft's groups is still used elsewhere (#296).

R4, "Teacher workspace" (v0.10.0, [`docs/plan/74-r4.md`](Plan-74-R4)):

- §6.5 The signed-in operations that hand out a credential are limited per
  signed-in user, after the permission check, and no longer per address: staff
  behind one address stop sharing a budget. §5.5 says the same of
  `openDocsSession` (T-R4.53).

**Changes since v0.46**

R3, "Student console" (v0.9.0, [`docs/plan/73-r3.md`](Plan-73-R3)), the screens and the engine
as built (T-R3.5 to T-R3.11):

- §5.2 A refusal ends only the session its request was sent under, and a 401
  at app load keeps a sign-in that finished while the request was out (#317).
- §6.2 A signed-in student joins from the Join dialog on Classes and Home. A
  member is told so from the preview's `classId`; a member's join answers 200,
  and nothing sends `ALREADY_ENROLLED`. A lookup's answer is remembered for 30
  seconds.
- §6.5 The preview returns three fields, `classId` among them.
- §9 The student shell branches at 768px, with bottom tabs below it. The
  `/app` rows describe Home, the intro, the result, Classes (cards that are not
  links) and Settings (Profile, Sign-in, Appearance) as built. The engine has
  panes, a number strip or a question sheet, and the Submit dialog in place of
  the review page. Keys are A–E, F and the arrows, which stop at either end.
  §7.3's sentence on learner material says the same: one pane at a time on a
  phone, with no collapse state.
- §10.1 The clipboard listeners are on `document`.
- §10.2 The focus dialog's body is the deck's, without the seconds away or
  "the timer keeps running". The intro's start or resume click enters
  fullscreen; Home's resume card does not, and the engine's bar offers it. The
  engine leaves fullscreen once the attempt is submitted and records no
  fullscreen change after that. A blocked copy or paste raises a toast. The
  timer turns red under five minutes.
- §10.6 The monitor owns every listener that records or stops a signal. Other
  hooks listen to the same events and do neither: `useClipboardNotice` for the
  toast, `useSaveStatus` for the save line, `useVersionWatch` for a newer build.
  A question's audio player records `audio_play` through `recordAudioEvent`.
- §12 The student rules: one breakpoint, the page widths, the 44px floor and
  the controls that keep the deck's size, the dialog frame, the timer's digit
  cells, larger text in tests. The integrity UI follows the deck on the
  student side. The teacher console is the only one that still forces light.
- §7, §13.3, §15 v0.9.0 ships without R2's contract steps. The legacy `role`,
  the `NOT VALID` owner constraints with their fill triggers and the `/admin`
  alias stay until v0.9.1 (T-R3.1 to T-R3.3), no earlier than 2026-10-10.

**Changes since v0.45**

R3, "Student console" (v0.9.0, [`docs/plan/73-r3.md`](Plan-73-R3)), the contract (T-R3.4 and
three fixes):

- §15 A student's assignment card carries `liveAnsweredCount`, and the result
  carries the paper's `sections` with a `sectionId` on every question
  (T-R3.4).
- §15 `startOrResumeAttempt` accepts `resume`; a Continue never starts an
  attempt (#237).
- §15 The monitor's `answeredCount` counts by the same rule as
  `liveAnsweredCount` (#234).
- §15 A student's assignment card carries `classIds` (#240).
- §15 A logout the maintenance gate or the limiter refuses, or whose revoke
  fails, still clears the session cookies (#188, #256).
- §5.2 A sign-in stores its refresh token under the user's lock and is refused
  if the account changed meanwhile; the rotations, reuse detections and
  logouts of one user run one at a time (#248, #279).
- §5.4 An individual target who is already on an assignment stays on it when
  disabled (#210).
- §15 `deleteQuestionGroup` answers `RESOURCE_REFERENCED` (#213).

**Changes since v0.44**

R2, "Access" (v0.8.0, [`docs/plan/72-r2.md`](Plan-72-R2)):

- §1.1 Roles are data, one per user. The personas are the Admin (the owner),
  Teachers and Students; the Assistant role exists with no class staff yet.
- §1.3 One organization with several teachers. Every class, test, question,
  question group and media asset has an owner, and every Word import its
  creator.
- §5 Every operation that requires the bearer token declares `x-permission`,
  which `RequirePermission` enforces on every request from a 10-second
  principal cache; the nine open operations declare none. Another teacher's
  id answers as a missing one does.
- §5.2 The session epoch: disabling a student or resetting their password ends
  their live sessions at once, and a disabled user is refused on the next
  request.
- §5.3 Sign-in returns `CurrentUser`.
- §5.4 The web guards read the user's workspaces, not the role. The guards
  that are not permissions: strict student targets, the subset rule,
  disabling, shared students (`403 STUDENT_SHARED`) and the last Admin.
- §5.5 The API reference needs `system.api_reference`, and its cookie carries
  the session epoch.
- §6.1 New join codes are stored encrypted under `JOIN_CODE_KEY` and read back
  for their teacher. Codes issued before v0.8.0 stay hashed until R4. The key
  and its rotation are described.
- §6.4 The controls belong to the class's teacher, and to an Admin through
  `scope.all`.
- §6.5 Limits are sized for a classroom: 120/min and 600/h per address, 200/h
  per code, and the login, refresh and logout budgets. Keyed bodies take at
  most 8 KiB (`413`). Lookup is by a keyed hash.
- §7 Adds `CurrentUser`, `PermissionKey` and `Workspace`; `Role` is legacy.
- §13.2 `roles` is a table, not an enum. §13.3 adds `permissions`, `roles`,
  `role_permissions`, `users.role_id`, `session_epoch` and `created_by`, the
  owner columns and the join-code columns. §13.5 describes sealed join codes
  and the read-only access tables. §13.7 allows reference data in a migration.
- §15 Teaching operations move to `/teacher/*`, and the v0.7.0 `/admin/*`
  paths answer through an alias until R3 (v0.9.1, since v0.47). `/admin/*` keeps `deleteUser` and
  the docs session. Adds `PATCH /auth/me`, `getJoinCode`, the guards' 403s
  and `RESOURCE_REFERENCED`'s `details.referencedBy`.
- Word import: an import, its sources, review and commit belong to its
  creator, and `scope.all` reaches every import.

**Changes since v0.43**

R1, "Foundations and front door" (v0.7.0, [`docs/plan/71-r1.md`](Plan-71-R1)):

- §4 The organisation's name and front-desk details come from build-time config.
- §5.2 A refused session keeps a signed-in user's page under a "sign in again"
  overlay. A refresh that fails without refusing is not a lost session.
- §5.4 New passwords need 8 characters and a number or symbol, and must differ
  from the current one (`PASSWORD_UNCHANGED`). `/forgot-password` exists.
- §6.1 The alphabet prose now matches the alphabet, which contains `L`.
- §6.2 Join previews the class inline on `/join/:code`, and ends on a Joined
  state. `/join/:code/confirm` redirects.
- §9 Covers `/forgot-password`, the system pages, the boot splash and the
  overlays (maintenance, sign in again, a newer build).
- §10.2 Integrity pauses under the maintenance and sign-in overlays. The
  engine adopts the server's deadline from every autosave.
- §12 Records the deck's foundations as built: tokens, Be Vietnam Pro, dark
  mode, `data-scale="deck"`, the accessibility tokens and the motion list.
- §13.9 Adds maintenance windows.
- §15 Adds `GET /public/status` and the 503 during a window, plus
  `MAINTENANCE_SCHEDULED`, `DEADLINE_NOT_REACHED`, `PASSWORD_UNCHANGED` and
  `saveAnswers.deadlineAt`.

**Changes since v0.42**

- §16 Word and PDF import run in production (O-24, decided 2026-09-25). The
  image ships the import worker, and the previous host's config ran it as its own
  process group on a 1 GB machine, which the API woke over that host's private
  network. (The previous host and database were retired on 2026-11-16;
  production moved to a VPS on 2026-11-12, where the worker is its own 1 GB
  container.)

**Changes since v0.41**

- §16 Word import also takes PDF (D-10, decided 2026-09-25):
  - Only a PDF with a text layer can be read. A scan fails with `PDF_NO_TEXT`;
    there is no OCR. (Superseded in v0.99 for an import that asks for "Read with
    AI": the assistant reads the scan's pages, §16. There is still no local OCR.)
  - Underline, bold and colour are not read from a PDF, and every PDF draft says
    so. Keys come from a key file or explicit `1. A` lines.
  - PDFium reads the file inside a WebAssembly sandbox in the worker. No
    conversion runs.
  - `ImportSource.format` and `ImportLimits.formats` gain `pdf`.

**Changes since v0.40**

- §16 Word import has a retention policy (D-08, approved 2026-09-25):
  - Original files and the review draft are kept 30 days after the test is
    created and 7 days after cancellation.
  - An import untouched for 60 days is closed and its files removed.
  - History rows stay.
  - The API applies the policy at start-up and then daily. It exists wherever
    import storage does, with or without a worker.
  - `WordImport.filesRemovedAt` records the removal. The source download, the
    source view and the review then answer 410 `IMPORT_FILES_REMOVED`.
  - `GET /admin/imports/capabilities` states the three periods.

**Changes since v0.39**

- §16 Word import states whether it can run on this deployment:
  - `GET /admin/imports/capabilities` reports `intakeEnabled` and
    `processingEnabled`.
  - Processing requires `IMPORT_PROCESSING_ENABLED`, set beside a worker. Without
    it, `processWordImport` answers 503 `IMPORT_PROCESSING_UNAVAILABLE` and
    queues nothing.
  - The client hides or explains whatever cannot run.
  - Production keeps import off until O-24 is decided (#138).

**Changes since v0.38**

- §5.5 adds a docs session: the API reference (`/docs`, `/docs/openapi.json`)
  opens only with a fifteen-minute, docs-only cookie that an admin gets from
  `POST /admin/docs-session`. Its token is signed with its own key for its own
  audience and is never an access token. Local development may opt out with
  `DOCS_PUBLIC`, which production refuses. The page loads Scalar by SRI under a
  CSP that admits only that bundle and its own inline script (#135).

**Changes since v0.37**

- W-11b connects private storage, isolated conversion, chunked source extraction
  and deterministic recognition in a separate worker process. Completed stages
  survive retries; source/artifact checksums are verified before parsing. Run
  envelopes contain lineage IDs, with source and answer content in private artifacts.
  Public processing controls and full review/domain validation remain subsequent work.

**Changes since v0.34**

- W-13a adds an internal isolated legacy Word converter and private source-page
  rendition. One physical container slot, offline safe document loading, resource
  limits, cancellation and independent timeout protect processing capacity. Outputs
  retain conversion lineage and require review. Public legacy intake and durable
  processing integration remain disabled pending the complete pipeline.

**Changes since v0.33**

- W-12a adds ordered, source-bound extraction with Unicode fragment locations,
  nested/merged table evidence and explicit review reasons for private/ambiguous
  content. Bounded raster normalization retains images privately. These internal
  tools do not yet enable recognition, review or draft creation; original evidence
  is never a learner payload.

**Changes since v0.32**

- W-11 adds an internal durable processing queue with immutable source/pipeline
  identity, bounded attempts, leases, fenced writes and append-only run events.
  Cancellation and completion serialize on the import. A context-aware runner
  records safe operational metadata and preserves retryable work after shutdown.
  The production processor, supervisor and public processing controls are not
  wired yet; this checkpoint does not enable recognition or review.

**Changes since v0.31**

- W-10a adds disabled-by-default private native DOCX intake, teacher-only history,
  immutable source sets and retry identities. Storage writes have durable reservations,
  quota accounting and revision guards. Original downloads require teacher access and
  short-lived attachment URLs from a separate private bucket. Legacy conversion,
  processing, review, commit, retention and production acceptance remain later work.

**Changes since v0.30**

- W-07h integrates section → group → question authoring into the test builder.
  Outline and group writes share a serialized enclosing-test revision; acknowledged
  moves update only the editor's own revision baseline. Whole-group bank insertion,
  independent bank copies, complete learner preview and local recovery are available.
  The import pipeline and pilot acceptance remain release gates.

**Changes since v0.29**

- W-07g adds the independent group bank and a complete-group editor: shared
  materials, authorized image/audio insertion, stable gap links, learner preview,
  revision-checked autosave and explicit local recovery. Archived groups support
  bulk restoration/deletion; copies remain on the list with an indicator.
  Mixed builder editing and the import pipeline remain release gates.

**Changes since v0.28**

- W-07f saves complete mixed outlines under the test revision, moving whole owned
  groups between sections while retaining every existing group exactly once.
  Group removal remains explicit. Legacy saves clear obsolete unit rows after
  the last group is removed. Builder integration remains a release gate.

**Changes since v0.27**

- W-07e exposes teacher-only complete-group read/write/copy/archive operations,
  bounded bank summaries and ordered draft units. Writes check aggregate and
  enclosing-test revisions. Media-link outages return a retryable asset state
  without obscuring committed content. Builder integration remains a release gate.

**Changes since v0.26**

- Draft totals/tag filters include group members. Legacy question-only outline
  writes refuse grouped drafts atomically. Archived tests must be restored before
  draft restoration/default-version changes. Assignment introductions include
  shared recording policies from the assigned version and explain their scope.

**Changes since v0.25**

- W-09f supplies frozen shared context in learner results and both teacher
  grading modes. Transcript release follows each recording's policy independently
  of score/key/explanation flags. Review playback does not add attempt plays.

**Changes since v0.24**

- W-09e renders shared learner materials beside the question on wide screens and
  above it on phones with remembered collapse state. Stable recording players and
  idempotent gesture recovery preserve shared counts across member navigation,
  reload and takeover. Result/review context and authoring remain gated.

**Changes since v0.23**

- W-09d freezes the delivery algorithm on each published version. Historical
  standalone papers keep `section_v1`; group-aware snapshots use `group_v1`.
  Attempt reload, takeover and results select the frozen marker, never the
  current test default. Unsupported formats fail closed.

**Changes since v0.22**

- W-09c persists shared-recording counters and gesture receipts, deduplicates
  retries atomically with timeline events, and includes shared excess plays in
  teacher monitoring. Group authoring/player/result UI remain gated.

**Changes since v0.21**

- W-09b adds learner-safe shared context to start/resume/read attempt responses.
  Frozen media bindings require an attempt owned by the learner. Shared playback,
  result/review context and group authoring remain gated.

**Changes since v0.20**

- W-08c previews frozen group context and authorized assets without grading keys,
  follows the selected default version, and offers a 320px learner preview inside
  the supported admin shell. Group authoring and live learner delivery stay gated.

**Changes since v0.19**

- W-08b restores and duplicates complete independent context graphs, preserves
  mixed unit order and removes owned draft graphs when an unreferenced archived
  test is deleted. Grouped preview/draft UI and delivery remain gated.

**Changes since v0.18**

- W-08 defines independent frozen group membership, materials, gap targets and
  recording policies alongside existing version questions. Historical snapshots
  are not backfilled; group authoring stays unavailable until readers are ready.

**Changes since v0.17**

- W-07d adds revision-checked full-group editing, independent copy materialization,
  bank archive/restore/delete and section removal. These remain internal operations
  until complete draft, snapshot and learner readers are available.

**Changes since v0.16**

- W-07c adds atomic internal group persistence, owned-member barriers and protected
  media references. No group endpoint or authoring affordance is enabled yet.

**Changes since v0.15**

- W-07b adds relational group ownership, ordered units, stable cloze targets and
  protected material/recording bindings. Existing question ownership remains
  null; new group authoring is still unavailable until lifecycle and readers ship.

**Changes since v0.14**

- W-07a defines the bounded, independent group graph: ordered members, rich
  materials, explicit choice/blank gap targets and shared recording identities.
  Validation and detached copying precede persistence and delivery; group writes
  remain unavailable until snapshots, protected references and readers are ready.

**Changes since v0.13**

- Rich authoring supports bounded structured clipboard conversion with an explicit
  preview, atomic insertion and undo. Unsupported source content is refused in full;
  it is never silently reduced to plain text. Original clipboard HTML stays local.

**Changes since v0.12**

- Rich fill-blank prompts bind stable gap identities to answer rows. Moving gaps
  keeps answers attached; copies remap both ends; published versions preserve the
  frozen graph. Legacy Markdown and answer payloads remain compatible.

**Changes since v0.11**

- Manual/internal question writes and publication share interaction validation.
  Single-choice and true/false require one key; true/false requires two options.
  Question points are positive exact hundredths within numeric(8,2); publication
  sums exact hundredths and rejects empty exams or an overflowing total.

**Changes since v0.10**

- W-05b adds bounded semantic prompts and explanations with exact plain projections,
  immutable snapshots and policy-gated explanation delivery. Legacy Markdown remains
  on its existing reader; no old content is rewritten. Fill-blank prompts retain
  Markdown until stable gap binding is integrated.

**Changes since v0.9**

- Inline option formatting now has additive storage, snapshot/restore and learner
  readers (§7.1, §13.3). New authoring is a pilot opt-in; legacy options remain
  literal text and existing published rows are not backfilled.
- Option documents contain only marked text and line breaks; their plain text
  must match the stored `text`. Missing rich content in a legacy write cannot
  silently erase formatting. See [`docs/plan/19-content-contract.md`](Plan-19-Content-Contract).

**Changes since v0.8**

- The Word foundation defines an additive `ContentDocument` contract (§7.1).
  Existing question writes, stored Markdown and published versions are unchanged.
- Thuong approved independent copies of groups/materials and per-account local
  recovery for unsent edits, with seven-day expiry and logout clearing (§16).
- New grouped exams will shuffle whole groups within their section, retain member
  order, and share a recording's play allowance across its group (§7.2, §11.5).

**Changes since v0.7**

- The Word exam import milestone is accepted for implementation (§16). Its full
  scope includes semantic content, shared materials and groups, durable review,
  safe publication/delivery and operational release gates. It is not yet released.
- Both cloud and private AI processing remain candidates for measured evaluation;
  provider selection and external exam-data processing are not enabled by default.
  **Superseded by D19 (v0.99) for the AI assistant's features:** cloud processing is
  on, with the provider chosen and the data each feature sends decided (§2, §17).
  Private inference is still a candidate ([`docs/plan/17-word-import.md`](Plan-17-Word-Import) §8).

**Changes since v0.6**

- Dashboard work cards lead into a full-width assignment table and compact activity below.
- Student discovery has counted status filters and prominent resume cards.
- Teacher and student settings share Profile, Security and Preferences routes,
  persistent forms, section navigation and separated form rows.
- Subtle shadows, hover feedback and 150ms section transitions respect reduced motion.

**Changes since v0.5**

- Admin lists retain filters, support bulk removal and duplicate in place. The
  question bank exposes attached outlines in a nested table (§8).
- Version history supports safe draft restoration, default selection and unused
  version deletion without changing assigned snapshots or reusing version numbers.
- Assignment limits support custom durations, attempt counts and immediate
  integrity submission with retained answers and recorded violations (§10).

**Changes since v0.4**

- The approved independent UX review replaces the student mockup's sparse right
  panels with fluid discovery pages and centred reading/form pages (§9, §12).
- All live attempts remain discoverable; class/status filters, result empties,
  explicit selection/audio/save states and direct submitted-paper navigation are
  part of the student flow. Responsive changes preserve local form/filter state.
- Phone actions use 44px touch targets, including navigation and dialog controls;
  the final-question footer must fit at 320px in Vietnamese and English.

**Changes since v0.3**

- Pending student answers survive a failed save/reload within the same session;
  manual submission waits for the final save. Keyboard editing/navigation rules
  are explicit in §9.
- §12 pins the mockup type scale and phone input/touch exceptions.
- Approved O-23 defines thirteen-month integrity retention, retained audit logs
  and manual structured-identity anonymization in §13.3.

**Changes since v0.2**
- **OQ-2 answered: yes** — students self-join with a class code. New §6, new `/join` flow, join-code lifecycle in the schema. This adds a public, unauthenticated surface that did not exist before; read §6.5 on the security consequences.
- **OQ-3 answered: yes** — audio (listening) questions ship in v1, with upload and a custom player. New §11, new `media_assets` table, object storage added to the stack.
- **OQ-4 answered: yes** — `sample_answer` on `short_answer` questions, visible to the admin during grading only.
- All open questions are now closed. §17 lists the decisions that were made *inside* these answers and are worth a second look.

---


---
<sub>Generated from [`docs/quizzivy-spec-v0.3.md`](https://github.com/Quizzivy/docs/blob/develop/docs/quizzivy-spec-v0.3.md) in Quizzivy/docs. Edit that file in its repository; changes made on this page are overwritten.</sub>
<!-- generated by scripts/wiki/build.py; edit the source file in the repository -->
