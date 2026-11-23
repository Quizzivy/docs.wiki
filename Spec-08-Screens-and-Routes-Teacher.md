_Section of [Quizzivy — Frontend Portal & Data Model Specification](Spec-v0-3) · [Previous](Spec-07-Domain-Model) · [Next](Spec-09-Screens-and-Routes-Student-and-Public)_

## 8. Screens & routes — teacher (`/teacher/*`)

`TeacherLayout` (R4, `layouts/TeacherLayout.tsx` and `layouts/shell/`): a sidebar, a top bar with the breadcrumb trail, the search, the bell and the theme toggle, and the page. It follows the theme. A route declares `handle: { crumb, width?, sidebar? }`: the whole breadcrumb trail, whose last crumb titles the document; `width: "full"`, the page frame's one exception (the import review); and a collapsed start for the visit (the import review asks for one). Every other route renders in the one page frame of §12.

- **The sidebar** groups the destinations as the deck does (Home, Calendar, Messages; Teaching: Assignments, Grading, Classes, Students, Attendance; Content: Tests, Shared with me, Question bank, Media), each shown only to a user with the permission its list operation declares. Messages carries a lime count of unread messages and Shared with me a muted count of what is shared with the caller, both from `GET /teacher/summary` (99+ above 99); the collapsed sidebar draws no count. From 768px it is in the page's flow, 248px expanded or 60px collapsed (icons, the label as the name, no badge), as the user last chose; the choice is kept in `localStorage` under `quizzivy.sidebar` and the sidebar never collapses by itself. Below 768px it is a 272px drawer over the page that traps focus and closes on every navigation.
- **Layout by content width, not viewport.** `<main>` is the scroller; a page lays itself out by the width of its content area (`useContentWidthAtLeast`, `useContentBand`), so collapsing the sidebar can widen a page into its next layout. The only viewport breakpoint is the shell's 768.
- **One outlet at every width**, so a page keeps its state across 768. A route change returns `<main>` to the top and moves focus to it; a change of a parameter alone does neither.

| Route | Screen | Key behaviour |
|---|---|---|
| `/teacher` | Dashboard | Figures, submissions over 7, 14 or 30 days, today's sessions, openings and closings, recent activity with the Flagged marker, live taking counts; the teacher home API below. Polls while the user is active. |
| `/teacher/calendar` | Calendar | The week (`?week=2026-W39`, Monday first) of the caller's class sessions and the opens and closes of the tests they reach, as a grid, or an agenda from today where the content is too narrow for one; New session with `teaching.classes.write`; a session opens its popover (R8, below). `workspace.teacher`. |
| `/teacher/tests` | Tests list | Cards: title, status, skills, #questions, total points, updated. Filter by status. Create / duplicate / archive; permanent delete for unreferenced archived tests. A new test opens in the builder. |
| `/teacher/tests/:id/edit` | Test builder | Left: outline with drag-to-reorder. A question also drags into a shared-context group, out of one and between two (§7.3): each member row has a grip, the group's header takes a drop while it is tinted, and every move has a menu entry and a keyboard path. Right: the editor of what the outline has open. A question on its own opens the question editor, incl. **question media** (§11.1). A passage, a cloze or a recording (a shared-context group) opens one pane: its heading (kind, section, title, instructions, its count and points, and the first unfinished question), its material in the left half (a recording's card above a text; a word selected in the text becomes a gap and the gap's question), and its questions in the right half as a stack of cards, one open and the rest a line each, numbered as in the test, with a row that adds a question by type or from the question bank. Below 560px of the pane's own width the two halves are tabs. The group's title, instructions and material are edited in the pane; no dialog edits them. Autosave debounced 1.5s. **Publish** validates: `points > 0`; choice questions have ≥1 correct option; `fill_blank` has ≥1 accepted answer per blank; audio questions have a processed asset; no empty sections. Publishing takes an optional change note. |
| `/teacher/tests/:id` | Test detail | Student-eye preview of any version, with its history, the unpublished changes and the diff between versions. Restore a snapshot into a draft, select the default for future assignments, or delete an unused non-default version. |
| `/teacher/imports`, `/teacher/imports/new`, `/teacher/imports/:id`, `…/review`, `…/confirm` | Word import | History; one workspace per import for upload or paste and processing, its Sources pane beside its status pane (DG-207); the review workspace; preview and create (§16, [`docs/plan/18-word-import-ux.md`](Plan-18-Word-Import-UX)). Shown only while `GET /teacher/imports/capabilities` reports intake enabled. The Sources pane says what leaves Quizzivy when an import is read with AI (§16). |
| `/teacher/question-bank`, `/teacher/question-bank/new`, `/teacher/question-bank/:id` | Question bank and editor | Type, level, skill and tag filters + full-text search. CRUD. Media badge + inline preview. |
| `/teacher/question-bank/sets/:id` | Question set | A set's questions in set order with the bank's filters (R7, DG-90). The owner renames, adds from the bank, removes, shares, makes a copy and deletes; Can edit renames, edits and removes but never adds (O-R7.4); Can use reads and makes a copy. Sets are listed in the bank's filter aside (the Sets group, above Type) and made from its bulk bar ("Add to set", "Share…"). |
| `/teacher/shared-with-me` | Shared with me | The tests and question sets shared with the caller, newest grant first, under All, Tests and Question sets with counts, a search on the name and the owner, the owner (marked "Account disabled" when it is), the access pill and the date. Open, Make a copy (for a holder of the kind's write permission) and Remove from my list, which leaves the owner's grant list (R7). |
| `/teacher/messages`, `/teacher/messages/class/:classId`, `/teacher/messages/student/:studentId` | Messages | The thread list (All, Classes, Direct, with a search that also offers students to write to first) beside one open thread (R7, below). |
| `/teacher/question-bank/groups`, `/teacher/question-bank/groups/:id` | Group bank/editor | Independent complete-group copies, materials and member editing, shared recording policies, revision-safe autosave and account-scoped local recovery. |
| `/teacher/media` | Media library | Uploaded audio/images: name, duration, size, where used. Rename, replace with the same kind, set an audio file's default play limit (§11.1). Delete blocked if referenced by any published version. |
| `/teacher/assignments` | Assignments list | Test, targets, window, status, `submitted/total`, flagged count. A flexible assignment carries a "Linh hoạt" chip (F1). |
| `/teacher/assignments/new`, `/teacher/assignments/:id/edit` | Assignment wizard | Test, students, schedule, rules: the mode, duration, attempts, shuffle, review options, integrity policy (§10.3) and the note to students. Starts from the teacher's assignment defaults. The Schedule step asks the mode (F1, "Kiểu làm bài": "Nghiêm ngặt", the default, or "Linh hoạt"). Under flexible it does not ask the time limit, and the Rules step draws "Rời khỏi bài" as one sentence on what is recorded and who is told, with no limit and no "Khi vượt giới hạn"; fullscreen, copy and paste and the seconds an absence needs stay, and the draft keeps and sends the time limit and the leaving rule it holds, unapplied. |
| `/teacher/assignments/:id` | Assignment detail | Stats and the Students, Questions and Settings tabs. The roster is per student: not started / in progress (live remaining, live focus-loss) / submitted / graded; it polls every 15s while the assignment is `open` and the user is active. Extend, per-student overrides, reset, void, duplicate, reopen and close early, each with confirm. The v0.9.x `…/attempts` address opens the Students tab. A flexible assignment (F1) carries the "Linh hoạt" chip beside its title; its Settings tab shows the mode in "Đề và thời gian", locked with that group while the assignment is open and, once any attempt exists, whatever its status. Under flexible, close early says that students mid-test carry on until the planned close, and a student's extension that their deadline moves at once and can pass the close. |
| `/teacher/attempts/:id` | Review & grading | Per question; auto-graded shown; `short_answer` gets points input + comment + **sample answer panel**. Audio questions show plays used vs allowed. **Integrity tab** (§10.4). "Finish grading" → `graded`. |
| `/teacher/grading` | Grading queue | Unmarked manual answers across the caller's assignments, by student or by question (below). `teaching.grading`. |
| `/teacher/students` | Students | Table with search, class and account (Google or password) filters; create into one's own classes; edit; reset one password or up to 40 (§5.4). |
| `/teacher/attendance` | Attendance | Today's started sessions, the past sessions with no register and the last seven days' saved ones, across the caller's classes; a row opens the class's Attendance tab on that session (R8, below). `teaching.attendance`. |
| `/teacher/classes`, `/teacher/classes/:id` | Classes | Cards with their codes; CRUD, schedule and room, members, **join-code card** (§6.4). Class detail has the tabs Overview and Attendance (`?tab=attendance&session=`), the second with a count of the class's sessions not marked (R8). A card's schedule line is derived from the class's weekly sessions (R8): "T2 · T4, 18:00; T7, 09:00 · Phòng 2", else the label, else "Chưa có lịch học". While the class has slots, Edit class (the card's menu and the class's own card) shows Schedule read-only with "Đổi trong Lịch", which opens the Calendar at the week of its next session, and sends no label; Room is prefilled from `ownRoom`, never the derived room. |
| `/teacher/settings/:section?` | Settings | Profile, Sign-in & security (password, Google, signed-in devices), Notifications, Assignment defaults (the mode among them since F1), Appearance, AI assistant (`ai.use`) and the API reference for its holders. Notifications is a grid, Update by In app and Email (R7): A student submits, An attempt is flagged, New message, An assignment is about to close and Weekly summary, each with a switch per channel; by default a teacher gets email for a flag, a new message and the weekly summary. Shares and a collaborator's publish have no switch. |

**Sharing and access modes** (R7, D4; DG-90). The share dialog opens from a test's card ("Share", or "Shared · {n}") and its detail header, from a question set's page and from the bank's "Share…", for the content's owner holding `content.share` (the API also lets `scope.all` share). It searches colleagues whose role opens the teacher workspace, by name or email without accents (never the caller, a student or an anonymised account; a disabled colleague is marked), lists People with access with a level select each and Stop sharing, and shares with Can use or Can edit, with "Send a notification" and an optional message of at most 500 characters. A recipient skipped as already sharing, not a teacher, disabled or the owner is named in the toast. Every screen of shared content reads the caller's `access`:

- **Can use**: the builder opens read-only (an outline with no grips, menus or add buttons, each question as the bank's read view, a group's material and its listening settings in words), with Preview, Make a copy and Assign; test detail has no publish band and no version actions; the question editor is a read view with Make a copy. The wizard's test step lists shared tests with "Được chia sẻ bởi {name}".
- **Can edit**: the builder and the question editor work as for the owner, under a band that says so. Publish needs `content.tests.publish`; versions keep Restore as draft and Make default, not Delete. A new question, a duplicate or one added from the caller's own bank lands in the owner's bank (`forTestId`, `copyQuestionsForTest`). Editing a bank question goes through `editTestQuestion`: when the owner uses it elsewhere the edit becomes a copy for this test, the outline swaps to the copy and a toast says so. No AI entry point is drawn for a recipient (an Admin on another teacher's test keeps it).
- **Both**: an owner line (initials, name and the pill) under the title. A save refused with `STALE_WRITE` names who saved first and when, with Reload; the owner gets this too. When sharing stops while the builder is open, the next save's 404 replaces the builder with a notice and no further write is sent.

Make a copy (a test, a set, or one question of a set) makes the caller's own independent copy of the current draft and opens it.

**Messages** (R7, D17; DG-91). The page (tabs All, Classes and Direct) lists the class channels of every class in the caller's scope that is not archived, posted in or not, and the caller's direct threads, newest first, each with its unread count and a one-line preview; a former student's row reads "Học viên cũ". An open thread polls every 10 seconds while the user is active and stops after ten idle minutes; a message is marked read once the newest has been in view for a second. Sending is optimistic under a client id, and a refused send keeps the message with Retry. A direct thread opens from Students (the row menu's Send message, and Message in the bulk bar), from class detail's member menu and from the list's search, for a student whose row carries `canMessage`: a student the caller teaches or taught, or whose account they created, while the account is enabled and still a student. A thread that exists stays open after the student leaves the class; the composer is replaced only when the other account is disabled or no longer a student. A staff member's direct thread also shows the student's flagged attempts on assignments the reader sees, from a day before the thread began, as cards that never count as unread. A class channel takes announcements from a holder of `teaching.classes.write` on a class that is not archived, shows "Seen by {n} of {m}" (a count, no names), and in it Enter makes a new line and only the button posts. Staff attach one file per message (PDF, Word, PNG, JPEG, MP3 or M4A, at most 20 MiB) through the Attach dialog; the file waits in the composer as a chip, and Download opens a five-minute link. Thread details open as a popover, a sheet on a phone. Admin › Data & privacy states, in a read-only row, that messages are kept and that anonymising an account deletes its direct messages.

**Calendar and sessions** (R8, DG-92; the deck's `r.calendar` and the approved proposals `R8 Week and Class Schedule.dc.html` and `R8 Session Popover.dc.html`). A class meets in weekly series, one-off sessions and per-date changes (§13.3). The Calendar's h1 is the week ("22 – 28 tháng 9"), with previous, Today and next, and "+ Buổi học" (New session) for a holder of `teaching.classes.write`; the legend names Class session, Test closes and Test opens. The grid is a card at most 600px high that scrolls, with a 56px hour gutter, seven day columns under a sticky header, 44px hours from 08:00 to 22:00 that grow to whole hours for any earlier or later event, the weekend on `--sidebar`, today's header tinted and the now-line on today's column, static under reduced motion. The grid needs a window of at least 768px and a content area of at least 600px; elsewhere the week is an agenda from today, grouped by day. A test's open or close links to the assignment; a cancelled session stays, struck through and reading "Đã huỷ". The page reads the week once (`getCalendar`, Monday to the next Monday), again on focus and after a change, and never polls; it has a skeleton, an empty week ("No sessions this week." with New session, DG-83) and a failed read with Retry.

- **New session** asks the class (prefilled room from its `ownRoom`), the date (today), the start (18:00), the length (60, 90 or 120 minutes, 90), the room and "Lặp lại mỗi tuần" (Repeat every week, on), whose hint is "Đến hết {term end}" from the term holding the date, else "Đến khi bạn dừng lặp lại". A repeating session runs to the end of that term, or until the teacher stops it, at most two years.
- **The session popover** (a bottom sheet wherever the week is the agenda) shows the class, the date, the time range, the room, "Mỗi thứ Sáu" or "Không lặp lại", the note and a cancelled or changed badge, then the actions that apply: Take attendance once the session has started, for `teaching.attendance` (it opens the class's Attendance tab on that session); Edit this date; Cancel this date, or Restore; Edit repeating session and Stop repeating for a series; Delete for a one-off with no attendance. Arrow keys, Home and End move through the actions, and Esc closes it and returns focus to the session (DG-36).
- **Edit this date** sends only what changed; on a series date an emptied room gives the series' room back. **Edit repeating session** changes the weekday, start, length and room from a date on, by default the series' next date: earlier sessions stay as they are, the change starts tomorrow when today's session already has attendance, and the toast counts the one-off changes it cleared. **Stop repeating** takes the last date, from yesterday on. Delete answers a session with attendance with "Buổi này đã điểm danh nên chỉ có thể huỷ.", and a series date with the Cancel confirm.

**Attendance** (R8, DG-92, DG-198; v2's V-15, V-17 and V-18, and the approved proposal `R8 Attendance States.dc.html`). The page's three cards come from `listAttendanceSessions`: "Hôm nay · {date}", the sessions that have started today ("Hôm nay chưa có lớp nào bắt đầu." when none, O-R8.6); "Cần điểm danh", the earlier sessions with no register; and "Gần đây", the last seven days' saved ones. A row shows the time over the day, the class, the room and the students, or the counts once saved, and a chip (Not taken yet, Not taken, Saved). The register is the class's Attendance tab, on `?session=` or, without it, the class's latest session:

- a session picker (its menu lists the class's sessions, with Load more), a chip, a search and "Mark all present" ("Mark the rest present" once some are marked);
- a progress row, "{k} of {n} marked", with a bar in three parts and legend filters that are toggle buttons with counts (DG-17); a selection bar to mark many at once;
- a row per student: the rate, in danger ink under 80%, under "Học kỳ này" or "Toàn bộ" by `rateScope`; a `radiogroup` of Present, Late and Absent, where choosing the marked option clears it; and a note, "Only you and co-teachers see it.", up to 500 characters, enabled once the student has a status;
- the footer "Late counts as present in the attendance rate." The deck's "Students see their own attendance." is not taken: no student operation reads attendance (DG-198);
- a sticky bar while anything changed, with Discard and "Lưu điểm danh". A save with students not marked first asks, saying they stay unmarked and are left out of the rate; leaving the page, the tab or the session with changes asks too. A session that has not started, or was cancelled, is read-only and says which.

The roster is the class's active student members and anyone already marked on that session. A save sends only the marks that changed.

**Terms** (R8, DG-93; the approved proposal `R8 Terms.dc.html`). Admin › System settings › Terms (`/admin/settings/terms`, after Organization) lists the centre's terms, newest first, with Starts, Ends and a Current, Upcoming or Past pill, and adds, edits and deletes them each in its own dialog, outside the settings form's unsaved-changes bar. An overlap shows "Trùng với {name}" under the two dates; deleting asks first, saying the term's attendance rates then cover every session. A term holds the attendance rate's window and the end of a repeating session made inside it, and is read by R9's gradebook.

**The AI assistant's surfaces** (D19 to D22; V-06 to V-14 of the v2 deck, [`docs/plan/74d-d4-deck-update.md`](Plan-74d-D4-Deck-Update) section G). Every row is built: the first three in T-D4.34, the question editor's in T-D4.35, the grading card in T-D4.36, Assignment detail › Questions in T-D4.37 and the import workspace's in T-D4.39; Settings › AI assistant is T-D4.38's. The operations behind every one are built (§15). A panel is a dialog, so none adds a route.

Every entry point is drawn only while `GET /public/status` says `ai` and the caller holds `ai.use`. For a teacher who is paused, or whose allowance or the centre's pool is used up, it is drawn disabled with the reason, not hidden (§12).

| Where | Entry point | Operation |
|---|---|---|
| Test builder, title bar | "AI check" and "Generate" before Preview; both flush pending edits first, as Preview does | `checkTestWithAi`, `generateAiQuestions` |
| Question bank, header | "Clean up" and "Generate" | `cleanUpQuestionBank`, `generateAiQuestions` |
| Test detail | "Make a variant", disabled without a published version | `makeTestVariant`, then `duplicateTest`, `duplicateQuestion` and `updateQuestion` |
| Question editor, in the bank and in the builder | "Write with AI" on the Explanation, on every type (an essay needs its sample answer, N-04); "Suggest wrong options" on a single or multiple choice question | `writeAiExplanation`, `suggestAiDistractors` |
| A gap's card, in the builder's pane for a passage, a cloze or a recording | "Suggest wrong options" for the gap, typed or chosen; "Add" writes a suggestion on the card's first empty row, which makes a typed gap a choice (DG-231) | `suggestAiGapDistractors`, then `updateQuestionGroup` |
| Grading card | "Suggest a score" on a short answer while "Let AI read student answers" is on; with it off, one line that says so and links to Settings › AI assistant | `suggestAiScore` |
| Assignment detail › Questions | "Explain results with AI", under the same switch (with it off, the same kind of line); "Make a practice set" opens Generate and saves a new draft test "{title} · Practice" | `explainAssignmentResults`, then `createQuestion`, `createTest` and `updateTest` |
| Import workspace, Sources pane | the "Read with AI" card, which mirrors the preference "Read imports with AI" | `createWordImport` with `readWithAi` |

The builder's Generate adds the kept questions where its source belongs: from a passage that a shared-context group holds, to that group, as new members after its existing ones, through the group's own update under its revision ("Add {n} to {group}"); from pasted text, a topic or nothing, to the open question's section as new questions ("Add {n} to {section}"); from a standalone run fitted to a section, to that section, wherever the builder is when they are kept. Either way the first new question opens.

A panel is a session that belongs to its page, not to the drawer: it ends with Done, a primary's write or Start over, and with the page, never with the drawer closing (the deck's prototype resets on every open, and ours does not, because each run spends the teacher's credits). In the builder, "Open question" on a finding closes the drawer and opens the question beside it; the same "AI check" button brings the findings back.

A variant is a new draft test named "{title} · Variant", never a version of the open one. A copied draft names the same bank questions as the test it copies, so each changed question is duplicated and the change is written to the duplicate: the test and its questions are untouched. A copied draft's groups are its own, so a member's change is written to the copy's group, at the same place in the outline and in the group. A member whose group fixes its options' order is not reordered, and one that answers a gap of the group's passage is not reworded. The bank clean-up merges nothing: a near-duplicate offers "Open" for each question and "Keep both", and tag suggestions apply through the bulk tag write (DG-197).

**Settings › AI assistant** (`/teacher/settings/ai`, `ai.use`) holds the month's usage from `getAiUsage` (used of the allowance, what is left, a bar and the five rows generation, grading, explanations, imports and checks, with the date the allowance resets, the first of the next month in `APP_TIMEZONE`: "It resets on 1 November"), the preferences (`UserPreferences.ai`: the language the assistant writes in, tagging what it drafts as "AI draft", letting it read student answers, reading imports with it), and "Ask for more credits" (1,000 to 100,000 and a reason of at most 500 characters) while the centre's rule is to take requests and none is waiting, and the request waiting, with its date, until an Admin decides it (DG-200). With the assistant off the section says "AI is not turned on for this school." (DG-201).

**Admin › AI credits** (`/admin/ai`, T-R5.35, in the Admin console below) is the pool, the requests waiting, the teachers with their month and the rules, on D4's operations (§15); `cmd/maintenance ai-credits` ([`docs/setup/operations.md`](Setup-Operations)) still runs the same handlers as System. The rule for a pool that runs out has one value, pause everyone; "Add credits" is the Admin's approval, and the product bills nobody (DG-196).

No student screen mentions the assistant. The Test intro's sentence about cloud processing waits for Thuong's wording (§17).

The teacher home API (`getDashboard`) accepts `range=7d|14d|30d`, defaulting
to `14d`. Only `submissions` depends on this range: one zero-padded calendar day
per entry in the actor's zone, oldest first with today last, counting `submitted`,
`timed_out` and `graded` papers by `submitted_at`. The total is their sum. The
integer mean percentage rounds half up over graded papers with a valid score;
graded papers without scores still count, and the mean is null when none has a
score. The existing nullable score columns and historical rows are unchanged.

`takingNow` counts distinct students and assignments with an `in_progress` paper
whose deadline is strictly in the future. `today` holds up to 40 items of the
actor's calendar day, earliest first: published assignment openings and
effective closings (`kind: opens | closes`), where an early close uses the earlier
of `closed_at` and `closes_at`, and since R8 the sessions of the classes the
actor teaches (`kind: session`, with `sessionId`, the class and the room),
cancelled ones left out, read through the timetable's own query; an assignment
item comes before a session at the same instant. The web's Today draws a
session with its time, the brand bar, the class and the room (the item has no
length); from 15 minutes before its start, the save's grace, it links to the
class's Attendance tab on that session for a holder of `teaching.attendance`.
With nothing today it reads "Hôm nay không có buổi học, bài mở hay bài đóng
nào."
`notSubmitted` counts distinct enabled targets the caller reaches without a
handed-in paper; a former target's submission does not subtract from that roster.
`recentActivity` holds the ten newest events: one state per non-voided attempt
(started while in progress, submitted once handed in), and student-like joins
through a taught class's code. Attempt flags carry through; joins are unflagged.
These new readings contain no score, band or answer.

`getTeacherSummary` supplies live assignments matching the caller's open list,
unmarked manual answers in reachable handed-in papers, and the caller's unread
notifications. The grading count is null and its query is not run without
`teaching.grading`; live assignments is currently always a number. Both home
operations use `.Own()` even for an Admin, while `listAttempts` keeps its wider
scope. The application supplies the new queries' clock and resolves the IANA
calendar zone through `ports.Zones`; T-R4.7 wires the identity effective-zone
query. Only a stored NULL defaults to `Asia/Ho_Chi_Minh`; an invalid stored zone
or ineligible account propagates an error. A nil port retains the default for
existing callers. Frontend date displays react to the caller's accepted display
zone; existing local datetime inputs and their rules preview remain fixed-HCM
until T-R4.43. Legacy readings retain their
SQL clocks. An absent notifications summary port returns 501.

The grading queue requires `teaching.grading` and preserves the existing assignment
and paper scope. It includes saved, unmarked manual answers in submitted or timed-out
papers; a manual score of zero is marked. Student groups use student IDs; question
groups use the assignment and frozen question IDs together. Counts cover the complete
filtered set before the deterministic first200 items, with oldest submissions first
and null times last. Optional assignment and student filters apply to counts and items.
Group labels use current names or the global one-based frozen question number;
assignment titles are current, while question keys, rich content and group context
come from the published version. The aggregate, groups and item prefix share one SQL
statement snapshot; later immutable enrichment does not claim a whole-request
repeatable-read snapshot. Reading or exhausting the queue never finishes grading;
the teacher still invokes Finish explicitly. The rebuilt web queue is T-R4.28.

When nothing is left to mark (T-D4.21b) the header reads "Không còn câu trả lời nào cần
chấm." and the page checks for papers that are marked but not finished: every submitted and
timed-out paper the caller reaches with nothing waiting for a mark (`listAttempts`,
`pendingGrading=false`, read to the end), under the queue's filters. "Đã chấm xong tất cả" shows
only after that check completes and finds none; while it runs, or after it fails, the page says only
that no answers are left to mark. The papers it finds are listed under "Sẵn sàng hoàn tất", below
the panes, grouped by assignment with the oldest hand-in first, five to a group before "Show
more". A row's Review opens its check, read fresh from `getAttemptForReview`: the score, the
answers given, whether the teacher marked it, it was marked automatically or it was left blank, and
any flag. Finish grading there is enabled only while that read's `pendingManual` is 0, and the paper
is read again before the request; after a Finish the next paper's check opens with focus on its
Finish. While answers wait the list folds to one line and the header links to it. Nothing finishes
on its own, and there is no Finish for a whole assignment.

Teacher list behaviour (approved change request, 2026-09-22):

- Tests, questions, media, classes, students and assignments support explicit multi-selection and confirmed bulk removal. Class rosters support bulk membership removal. Failed items remain selected with an individual explanation; successful items are not retried. Attempt history, grading records and integrity/audit events remain retained.
- Tests and questions expose duplication beside the row menu and inside it. A duplicate leaves the teacher on the list and marks the source and newly created row until navigation.
- List search, filters and pagination survive navigation to a child and back for the signed-in session. Explicit shared URLs take precedence. The question bank shows updated time and orders newest-created questions first.
- The question bank's usage count expands a nested table of currently attached test outlines, fetched on demand, with links to their builders. Frozen published snapshots are excluded from this count and remain unaffected by bank edits.
- Archive tests/classes or disable student accounts before permanent deletion. Assignment deletion requires a draft or closed assignment without attempts. Foreign-key references to assigned work block deletion. Student actor references in retained audit history also block deletion; the existing manual anonymization policy remains separate.
- Published snapshots are never edited in place. Editing an old version copies its frozen content into new bank questions and replaces the editable draft after confirmation. Existing assignments retain their version. Switching the default does not reset the monotonically increasing publication counter. Only unused, non-default versions can be deleted.
- Empty builder groups accept question drops; double-clicking a group title opens rename. Switching questions flushes the current editor and uses the returned saved record. Fresh starter text disappears on focus without scheduling an invalid empty save. Tags suggest recent and matching existing names.
- Assignment duration offers 30, 45 and 60 minutes plus a custom minute input. Attempt count is a number input defaulting to 1. Focus loss offers unlimited, none allowed, or a custom positive count.

**The Admin console** (`/admin/*`, R5). `AdminWorkspace` holds it for the `admin` workspace and `RequirePermission` checks each route's `handle.permission` (§5.4). `AdminLayout` is the teacher console's shell (`ConsoleShell`) with the Admin's destinations: Overview; People: Users, Roles & permissions; Teaching: Classes; System: AI credits, Audit log, API reference, System settings. Each is shown only to a user who holds what its first read declares (`adminNav.ts`). AI credits carries the count of requests waiting, hidden at zero; the Users badge is the number of people on a temporary password (`GET /admin/summary`'s `mustChangePassword`), read every 60 seconds while the user is there, in the warning tone and hidden at zero. Its top bar has no search, bell or language switch, and a holder of the `teacher` workspace gets a button to the teacher view. The sidebar footer names the user's role (`CurrentUser.role`). Every route renders in the teacher workspace's page frame (§12, DG-205): the full content width up to 1600px, centred beyond it; no Admin route declares a width.

| Route | Screen | Key behaviour |
|---|---|---|
| `/admin` | Overview | `workspace.admin`. `getAdminOverview` (§13.8) as cards fed by one read, each drawing its own skeleton and error, whose Retry reads the whole page again: four KPI tiles (four columns from a content width of 900, else two), the daily-active stacked bars, Needs attention, Recent changes and Storage. A section the caller's keys do not open is left out; with none the page holds the header and Needs attention. |
| `/admin/users` | Users | `people.users.manage`. The table of §5.7 with its tabs, search and status chip in the address (`?tab=&q=&status=&page=&size=`), a search sent only from three characters; row selection across pages with bulk Reset password (a link by default; at most 40 temporary passwords, shown once with Copy all and Print), Disable and, with `scope.all` and `teaching.classes.write`, Add to class. A row opens the user sheet (`?user=<id>`): role (with `people.roles.manage`), facts and the actions `getUser`'s `can` allows, Transfer content for a disabled account that owns something. "Thêm người dùng" adds one account; "Nhập CSV" opens Import users (preview, then the job's progress and, for a sheet, its one download). |
| `/admin/roles` | Roles & permissions | `people.roles.manage`. A card per role, the permission matrix (an ARIA grid with one tab stop) with one unsaved-changes bar; a cell the caller cannot change stays focusable with its reason. New role copies another's permissions; a role is never deleted (DG-52). |
| `/admin/classes` | Classes | `scope.all`. Every teacher's classes from `listAllClasses`, Active and Archived, each with the derived schedule line and room (R8), a search of the class's or teacher's name and `?teacher=disabled`; each code in full with Copy. New class creates a class for a teacher; a row's menu edits it, changes its teacher, rotates its code and archives or restores it, the edits through the teacher workspace's own operations. A user without the console is sent to `/teacher/classes`. |
| `/admin/ai` | AI credits | `ai.credits.manage`. The month's pool with the server's projection, the requests waiting, the teachers by the share of their allowance used and the rules; a rule saves as it is chosen. `501 AI_OFF` reads as one sentence. |
| `/admin/audit` | Audit log | `system.audit.read`. Ten entries a page, newest first; the six categories with their counts, search and a date range in the address; a row opens its changes or details. Export: 7 days, 30 days or this year, CSV or JSON, optionally narrowed by the category and search (§13.4). |
| `/admin/api` | API reference | `system.api_reference`. The contract's versions and operation count, a card per tag, the base URL, `openapi.json` and the interactive reference opened through the docs session (§5.5). `/teacher/settings/api` redirects here, or to Profile for anyone else. |
| `/admin/settings/:section?` | System settings | `system.settings.write`. Organization, Terms (R8, below), Sign-in, Data & privacy and Plan & usage (§5.6). |
| `/admin/exports/:id` | Data export | `system.data_export`. Where the export email lands after sign-in. A queued or running export is read again every five seconds; a ready one shows its size and expiry and offers Download until it has been signed three times (D-024); failed, expired and another user's (404) each say so. In no sidebar destination. |

A path under `/admin/*` that is none of these is a teacher address from before R4 and redirects to `/teacher` (§5.4).

_Section of [Quizzivy — Frontend Portal & Data Model Specification](Spec-v0-3) · [Previous](Spec-07-Domain-Model) · [Next](Spec-09-Screens-and-Routes-Student-and-Public)_


---
<sub>Generated from [`docs/quizzivy-spec-v0.3.md`](https://github.com/Quizzivy/docs/blob/develop/docs/quizzivy-spec-v0.3.md) in Quizzivy/docs. Edit that file in its repository; changes made on this page are overwritten.</sub>
<!-- generated by scripts/wiki/build.py; edit the source file in the repository -->
