_Section of [Quizzivy — Frontend Portal & Data Model Specification](Spec-v0-3) · [Previous](Spec-08-Screens-and-Routes-Teacher) · [Next](Spec-10-Integrity-Monitoring)_

## 9. Screens & routes — student and public

`StudentLayout` is the deck's student shell: a 60px top bar, no sidebar,
safe-area padding, and one route outlet that stays mounted at every width. It
branches at 768px. From 768 the bar holds the destinations beside the logo
(Home, Classes, Learn since R10 and Grades since R9). Below 768 they are a bottom tab bar
(the same four, and Me, which opens Settings), and a
detail screen (the intro, the result, Settings) swaps the logo for a back arrow
and its title and hides the tabs. A destination whose module is off in
`app/modules.ts` is absent; v1.0 ships with every module on. Home's item carries a
badge, the papers still to do that close within seven days (DG-82). Since R7
the bar has a Messages button before the bell, lit while Messages is open, with
the count of unread messages from `GET /me/summary` (`unreadMessages`); the
shell polls the summary while notifications or messages is on. The avatar
button opens the account menu: Settings, the light or dark theme, Sign out.
Each page is one centred column with its own maximum width (§12). The focus
engine has no navigator column and no stored width. `AuthLayout` is the brand frame for sign-in, forgot password, set password, the Google callback, change password and join. The brand panel shows from 900px, except on join and its Joined state, which stay one column at every width. The system pages use `SystemFrame`.

The student's routes are at the root of the student host, and of an origin that serves every page (§5.8); the staff host serves the sign-in pages of this table and none of the rest. `quizzivy.com` is not the app: its pages are §9.1's. Every page names the browser's tab after itself.

| Route | Layout | Key behaviour |
|---|---|---|
| `/join`, `/join/:code` | Auth (one column) | §6.2: inline preview, then Joined. Every failed lookup shows one plain message, with no hint about which classes exist. `/join/:code/confirm` redirects to `/join/:code`. While the centre has joining by code off, it says so in place of the form (§6.2). |
| `/login` | Auth | Password form + "Tiếp tục với Google". One message for an unknown email, a wrong password and a disabled account; a 429 shows the server's message. In a join context the subtitle names the class and a successful sign-in continues the join. The page follows the centre's answer (`GET /public/organization`, §5.6): the password form only while password sign-in is on, the Google button only while Google is on and configured, a line saying no way in is available when neither is, and the class-code link only while joining by code is on. |
| `/auth/google/callback` | Auth | Where Google sends the browser back (§5.3), on each host. It finishes the sign-in, the join or the linking that started it and goes on; a refusal says so with a way back to `/login`. |
| `/forgot-password` | Auth | Static help (§5.4). |
| `/set-password` | Auth | §5.4: the page an emailed link opens. It reads `#token=` from the address, removes it with `history.replaceState` before any request, then asks `checkSetPasswordLink`. Checking is a skeleton; a valid link names the account ("Đặt mật khẩu cho {email}") above a new and a confirm password with the §5.4 rules; an invalid one shows one message, whatever the reason, and a way to the sign-in page; while password sign-in is off it says to sign in with Google. Success enters the session and goes to the account's home. |
| `/` | Student | Home. A greeting for the time of day and one line about what is next. The resume card for the attempt in progress that closes soonest; "Tiếp tục làm bài" resumes it at once. "Hôm nay" (T-R11.21), from `getStudentWeek`: today's classes, a cancelled one struck through, and the tests that close today, which are then not repeated under Coming up; it is absent on a day with neither and when the week cannot be read, a test that has closed since leaves it unless it is still being taken, and the line under the greeting counts both. A flexible attempt's card (F1) says it is in progress and counts minutes only in the last hour before its close. Coming up: every other paper still to do, each row a link to its intro, with a pill (in progress, due today or tomorrow inside 24 hours, open now, opens …). Recent results, newest first: the score if allowed, "being graded" or "submitted", each a link to its result; since R9 the newest three, since Grades lists them all. No filters. Only the intro starts the clock. A student in no class with nothing assigned is offered the Join dialog (§6.2). |
| `/assignments/:id` | Student | Intro: class and title, three facts (time limit, questions, attempts used of allowed), and "Trước khi bắt đầu": **the rules stated plainly**, generated from the stored policy and dates (availability, the timer, fullscreen, copy and paste, leaving, the audio plays per §11.4, what the result shows). "Bắt đầu làm bài" asks "Bắt đầu ngay?" first; "Tiếp tục làm bài" resumes at once. A test not yet open, closed or with no attempts left says so in the button's place. A start the server refuses says why above the button: `409 MAINTENANCE_SCHEDULED`, for a strict start that would run into a maintenance window, or a flexible one while a window is under way (§13.9), with the server's message. When the teacher wrote a note for the students, it is drawn between "Trước khi bắt đầu" and the button: the teacher's initials, "Ghi chú từ {name}" and the text, as plain text with its line breaks; with no note nothing is drawn. The score sentence says "sau khi nộp bài" for a result released on submit and "sau khi bài đóng" for one released after the close. Under a flexible assignment (F1) the time-limit fact reads "Không tính giờ", the timer's rule says the student may stop and come back, on another device too, before the close, and that a paper not handed in is handed in then (§10.2), and the start dialog and the line under the button name the close. |
| `/attempts/:id` | Focus | The engine (below). §10, §11.3. |
| `/attempts/:id/result` | Student | The summary card (the score ring if allowed, the class, the title, one sentence on where grading stands), tiles, then every answer honoring `review.*`, with the transcript if `showTranscriptAfterSubmit`. While answers wait for the teacher the ring shows the score so far and the tiles say what waits. Once every answer is marked, a paper whose essays all carry a band (`score.band`) reads "6.0 · band" on the ring, an arc of the band out of 9, and the sentence names the grader ("Graded by {name}." from `score.gradedBy`, else "Graded by your teacher.") and names the criterion with the highest band when one leads alone. Tiles follow one rule behind `showScore`, the first match winning: a paper made of one essay with a rubric shows a tile per criterion with its band; else two or more parts show a tile per part; else questions naming two or more skills show a tile per skill, counting the questions that name one; else no tiles (topic tiles have no model, DG-85). When the paper's only hand-graded answer has a comment, the comment shows in a callout under the summary, titled with the grader's name when sent, and leaves its answer (DG-84); otherwise comments stay on their answers. A banded essay reads its band in place of its points, with each criterion's band under the answer unless the tiles show them; a matching lists each item with the choice given, and with `showCorrectAnswers` strikes the wrong ones and gives the right choice of each item missed. Home's Recent results show a banded paper's band, "6.0". A line names what the policy hides. A result released after the close is withheld until then: the ring is a lock, no score, mark, answer key, explanation or grader's comment is sent, and the line and the summary say when it is released (`releasesAt`). When the server sends `classAverage`, one muted line under the summary sentence reads "Điểm trung bình của lớp: {n}%." Filters All / Wrong / Waiting: Wrong only when scores are shown, Waiting only when something waits; an empty filter says so and offers all questions. The phone header reads "Kết quả". |
| `/classes` | Student | The classes joined, as cards: name, teacher (with photo), its timetable line (R8: "T2 · T4 · T6, 18:00 · Phòng 2" from its weekly sessions, else its label, then its room; no line when it has none of them), and "Next", the paper that comes next in that class. Beside the teacher, a message button ("Nhắn cho {name}") opens the direct thread with them (R7). A card is not a link, and nothing here leaves a class. Two actions: "Tuần này" (This week, R8) and "Tham gia lớp", which opens the Join dialog (§6.2). |
| `/week` | Student (detail) | This week (R8, DG-81): the student's week from `getStudentWeek`, at most 820px, with "← Lớp" back to Classes (the bar's back arrow below 768). One row per day, the date in a circle filled for today: sessions with the room and length or the date's note, a cancelled one struck through reading "Đã huỷ" and then its note (T-V11.4); due tests tinted amber, opening the intro; "Không có lịch" on an empty day. No week navigation; `?start=` is honoured and an invalid one ignored. A skeleton, "Tuần này không có lịch." for an empty week, and a failed read with Retry. |
| `/grades` | Student | Grades (R9, DG-81, DG-97): every result the student handed in, by class, with the average and a tile per skill, from `getStudentGrades` (below). A root destination, at most 960px. |
| `/learn` | Student | Learn (R10): the courses of the student's classes with what comes next, the word lists with what is known, today's words and the days practised. A part with nothing in it is not drawn. |
| `/learn/courses/:id` | Student (detail) | A course (R10): its units, what a closed one waits for, and its lessons. A closed lesson is text and cannot be pressed. |
| `/learn/lessons/:id` | Student (detail) | A lesson (R10) of any of the five kinds, with "Mark as done" where §7.5 asks for it, and the next lesson. A closed lesson says what comes first and shows none of its content. |
| `/learn/flashcards` | Student (detail) | Flashcards (R10, §7.4): the front, then the back with four grades. Space turns the card, 1 to 4 grade it, Z takes the last grade back, R reads the word. Grades are held until the next one and sent in order. |
| `/messages`, `/messages/class/:classId`, `/messages/teacher/:teacherId` | Student (detail) | Messages (R7, D17): the student's direct threads and the announcement channels of their current classes that are not archived and have a post, newest first, with unread counts. A direct row and the thread's header read "Your teacher · {classes}", "Former teacher" for a teacher whose classes with the student are all left or archived, or "Teacher at the centre" ("Giáo viên của trung tâm", F2) for a staff member who does not teach them and never did, an Admin included, with no role shown. A student writes first only to the teacher of a class they are in now that is not archived, and replies in any thread a staff member started, whoever that is; a thread that exists stays open after the student leaves the class or it is archived. Text only: a student attaches nothing, and Enter sends. A class channel is read-only, with its teacher named; announcements from the teacher show their files as staff see them (§8, DG-234): pictures, PDFs and audio in the bubble, the viewer, Download. The thread polls every 10 seconds while the student is active and stops after ten idle minutes. The back arrow goes home. |
| `/settings/:section?` | Student | Profile (default: name, email read-only, language), Sign-in (password, Google), Notifications and Appearance (theme, "Chữ lớn hơn khi làm bài"), under a segmented switcher. Notifications has one switch per update: New tests and changes, Test due soon, Result ready, Class sessions, Messages from teachers and the practice reminder. Each covers the app and email (DG-82), but for Class sessions, which stops the email alone, and the practice reminder, which has none. One sentence under the card says that each update that is on also reaches the student by email at their address, except the practice reminder and a new course, and that at most three such emails come in a day, the rest in one the next morning (T-V11.14). Every section stays mounted, so a form survives a change of section or of width. The old slugs redirect: `security` to `sign-in`, `preferences` and any unknown slug to Profile. |

**The student's week and the timetable line** (R8, DG-81, DG-83). The API serves both: `getStudentWeek` (`GET /app/week?start=`) is the student's ISO week, Monday to Sunday in their zone, seven days each with its items in time order. A session item is a class the student is a member of now, archived classes left out, with its start, length, room, the date's note and whether it is cancelled (a cancelled session stays, flagged); a due item is an assignment that closes in the week for that student, from their open and upcoming lists (a missed, closed one is not listed), with its close, whether an attempt is under way and its time limit, null under flexible. The week carries no count, member, attendance or other student. `MyClass` gains the class's derived `schedule` and `room` (§15): slots, label and room, with no date, note or count. The page is `/week` (above): DG-81's `/app/week` predates the two hosts, and the student's pages sit at the student host's root, while the operation keeps the API's `/app/*` prefix. A card's line and the page's labels are formatted by `lib/i18n/schedule.ts` ("T2 · T4 · T6, 18:00" / "Mon · Wed · Fri, 18:00").

**Grades and the review policy** (R9, DG-81, DG-83, DG-97; the deck's `grades` and the approved proposal `R9 Reports and Grades.dc.html`). `/grades?class=` is "Điểm số" over "Mọi kết quả, theo từng lớp.", read from `getStudentGrades` (`GET /app/grades`), again on focus and never on a timer. From two classes with results it has tabs, "Tất cả lớp" and each of them, scrolling sideways on a phone; a class the student is no longer in falls back to all of them. Then the tiles: the average, then one tile per skill with a shown score, in the bank's order, four across and two below 760px, and none when no score shows. Skills are shown separately here as on Reports, never the deck's combined "Grammar & vocab" tile (O-R9.3, DG-97). Then one row per assignment handed in, newest first, each a link to its result page: the title over "{class} · {day}", then the score ("8 / 10", or R6's band) over a bar at its percentage, "Chờ chấm" (warning, hourglass) while an answer waits for the teacher, or "Đã nộp" when the score is not shown; neither has a bar. "Xem thêm" loads the next 20. States (DG-83): a skeleton in the page's shapes; "Chưa có kết quả nào. Kết quả sẽ hiện ở đây sau khi bạn nộp bài."; a failed read with Thử lại.

**Grades never carries a score the review policy withholds.** An item shows its score (`display: score`) only when the student's result page would show it now: the assignment shows scores (`review_show_score`), and one released after the close (`review_release = after_close`) only once the student's own close has passed. It then holds the best graded attempt. Otherwise it holds the latest handed-in attempt, never the best graded one, so the attempt chosen cannot reveal which scored higher; `display` is `pending` while a manual answer waits and `submitted` after, and `score`, `max`, `percent` and `band` are absent from the JSON, not null. The average and the skills are computed over the items that show a score only, so a withheld score cannot be found by subtraction. Voided attempts never count. The operation takes no student id and reads the caller's own results; a `classId` the student is not a member of answers 404, as an unknown class does. Its types are its own (`StudentGrades`, `StudentGradeItem`), shared with nothing the teacher reads, so a field added for teachers cannot reach a student.

Shared:

- `/change-password` (§5.4).
- `/403`, and the 404 page for any unknown route.
- Something removed (T-R11.18). A page that opens one thing by its address answers a 404, or an id that could not be one, with a card inside the app, the bar and the tabs in place: it is not there, or not the reader's to see, with the way back to its list and no retry.
- A page whose code did not load (T-R11.16). The card that says Quizzivy was updated shows only when `/version.json` names another build. Otherwise the page says that it could not be loaded, inside the app, with "Thử lại", and opens by itself when the connection is back.
- The unexpected-error page, with a copyable error ID (the server's `requestId` when there is one).
- The maintenance page.

"Home" on these pages is the caller's console, or `/login` when signed out. The system pages (403, the 404 page, the unexpected-error page and the maintenance page) ship in the entry chunk, so they render when a lazy chunk cannot load; `/change-password` is a lazy route.

**Boot splash.** The app starts behind the deck's splash. Before the bundle runs, `index.html` paints the mark, the track with the first step's 12% fill and the version line; the step label stays empty until the bundle writes it.

- It shows three steps, and the bar moves only when a step is done, with no minimum duration:
  1. "Đang kiểm tra phiên đăng nhập…" — refresh and `/auth/me`.
  2. "Đang tải lớp học của bạn…" — the first route's code.
  3. "Sắp xong rồi…" — the hand-over.
- **Slow:** eight seconds without a step shows "Tải lâu hơn bình thường" and "Tải lại".
- **Offline:** a session restore that got no HTTP response shows "Mất kết nối" and retries after a ten-second countdown, or as soon as the browser is back online.

**Overlays** stand over a mounted page, which becomes inert; focus moves into the overlay. They follow the theme over every console.

- **Maintenance** closes when `GET /public/status` reports no window under way. It checks on "Kiểm tra lại", and every minute while the user is active. Closing refetches everything.
- **Sign in again** (§5.2).
- **A newer build.** `/version.json` is checked when the tab becomes visible and every ten minutes while the user is active. A different build shows "Quizzivy vừa được cập nhật" at the next navigation, never on the engine's route. A route whose code cannot load shows it at once.
- **Precedence:** maintenance, then sign in again, then a newer build.

---

**The engine** shows one question at a time, except that a run of a cloze's gaps
is one screen ("A cloze" below).

- **Header.** The × ("Thoát khỏi bài làm"; "Tạm nghỉ" under a flexible
  assignment), from 768 the title over the save
  line, the timer, and "Nộp bài". The × asks first, except on a locked paper,
  which it leaves at once and without saving. Leaving saves what is
  unsaved and goes to `/`; a save that fails keeps the student on the paper.
  Below 768 the header has no save line. A strip under it carries one only when
  a save has failed or the device is offline with an answer unsaved, never for
  a save on its way, and carries the strike count where a strict assignment
  sets a limit, or under a flexible one (F1) the line that the teacher has been
  told, once an absence has been counted (§10.2). A locked paper (taken over, out of time, ended) says why in a
  bar under the header at every width. Once the server has said the time is
  up, the timer and the Submit dialog's time left read 00:00. A deadline lock
  rearms automatic submission at the device's recorded deadline, whichever
  request was refused and even after a second refusal. Submission can still
  fail and retry. A deadline refusal never replaces a closed or superseded lock.
- **A flexible paper** (F1). Its deadline is the student's close, which can be
  days away. Until the last hour the timer's pill shows when the paper closes,
  with a calendar icon and no seconds ("Đóng 22:00, 26/09", "Đóng 22:00 hôm
  nay" on the day; below 768 without the word), and nothing in it ticks; from
  the last hour it is the countdown, in the danger tones under five minutes as
  under strict, and the paper is submitted as `timer_expired` at the close. A
  close further away than a day is waited for a day at a time. The Submit
  dialog names the close in place of the time left. The × is a break: it asks
  "Tạm nghỉ?", says the answers are saved and the paper can be carried on, on
  another device too, before the close, and offers "Tạm nghỉ"; once the answers
  are saved it records `paper_left` (§10.1) and goes to `/`. The student comes
  back by "Tiếp tục làm bài" on Home or the intro, as after any leaving; a
  return in the same tab records `paper_returned` (§10.1). There
  is no paused state: the attempt stays `in_progress` until it is handed in or
  its deadline passes. Under strict the × records nothing of its own.
- **Section head.** Above every question the question column states its
  section's title over its instructions, so a part's instructions are read on
  each of its questions, not only on the first. A paper of one section with no
  instructions has no head, nor has a section with neither a title nor
  instructions. A group's own instructions stay in the stimulus pane, under its
  heading.
- **Panes.** A question whose group has shared content (a material or a
  recording) shows the stimulus pane beside the question pane from 768, each
  scrolling by itself. The question pane is then on the sidebar's surface with
  its column at most 600px wide; alone, or on a phone, it is on the page's
  background at most 720px wide. The stimulus pane leads with the group's title
  as a kicker over the heading of its first material with something to read; a
  material that is only a recording has no heading, and a shared recording's
  card stands at its audio node (§11.3). Below 768 the
  question fills the screen and the shared content is a drawer from the left
  over it, 88% of the width and at most 420px, above a darkened backdrop. A
  handle at the left edge ("Mở ngữ liệu", or "Mở bài nghe" for a recording,
  with a dot while the group's recording plays) or a swipe to the right opens
  it; a swipe back, Esc, the backdrop or its close button closes it and returns
  focus to the handle. Until the student has opened a group's drawer once in
  the attempt, the handle nudges (not under reduced motion) and a tip beside it
  says what is there. A closed drawer stays mounted and inert, so the place in
  the passage and a playing recording survive. Every move to another question
  closes it, and so does a gap tapped inside it, which lands on its question or
  blank; while it is open the keys that answer or flag do nothing. Crossing 768
  with it open shows both panes, with nothing remounted.
- **Navigation.** Under the question pane: Previous, a middle, and Next, which
  is "Hoàn tất" on the last screen. The sections rail ("Các phần"), a 236px
  column before the panes, shows when the engine is at least 900px wide on a
  question with no shared content and at least 1180px wide on one with it, and
  never below 768, so from 900 to 1179px it comes and goes between questions.
  It holds one block per section, the section's title beside "n / m" answered
  over a five-column grid of squares, and the legend at its foot. While it
  shows, the footer's middle is the key hint ("← → để chuyển câu · A–D để chọn
  đáp án"; "để chuyển · A–D để chọn" beside shared content; "để chuyển câu" on
  a question with no options). Otherwise, at every width, the middle is the
  grid button, "Câu 4 · đã làm 3 trên 8" ("4 · 3/8" beside shared content from
  768 and below 420px), which opens the question sheet: a bottom sheet below
  768 and a 560px card from 768, with the same blocks in six columns and the
  legend; its name and the answered total are for a screen reader only. It opens on
  the open question's square, keeps focus inside, closes on Esc, the backdrop
  or a square, and closes when the engine grows past the rail's threshold.
  A square is answered (filled), partly answered (a fill-in with some of its
  blanks typed, which still counts as unanswered) or empty; the open question's
  square is ringed in lime and a flag is an amber dot. There is no strip of
  numbered squares.
- **A cloze.** Two or more consecutive single-choice members of a group, each
  bound by a gap of one material and none with an image or audio of its own, are
  one screen: "Câu 23–27 trên 34 · Điền từ vào đoạn văn · 5 chỗ trống". It
  prints their shared plain prompt once (or each member's own prompt in the gap
  card), a chip per gap, and the open gap's card with its options and its worth;
  a choice opens the next gap with no answer, going round. Previous, Next and
  the arrows step over the whole run. Every gap stays a question with its own
  number, square, flag, points and result row: the squares are tied within a
  row ("Cùng màn hình" in the legend) and all ringed while the run is open. A
  member with media, or a gap left alone, is a question of its own whose line
  says "Điền từ vào đoạn văn · 1 trong 5 chỗ trống".
- **Submitting.** "Nộp bài" in the header and "Hoàn tất" open the Submit
  dialog, the only way a student hands a paper in: answered, flagged, time left, and a
  "Đến câu" chip for each unanswered question. There is no review page.
  Submitting saves what is unsaved first. A submission that fails says so in
  the dialog, which stays open. The submitted screen offers Home and the
  submitted paper.
- **An unknown type.** A question of a type the page has no renderer for shows
  a block that names it and offers a reload, and takes no answer.
- **Local drafts.** Student answers awaiting server confirmation are cached
  locally per student, attempt and session until saved or closed. They may be
  restored before the server deadline after a reload. A draft a closed tab left
  behind is sent under the session that wrote it before the student is given a
  new session by "Tiếp tục làm bài" on Home or the intro. The server saves it
  if that session is still the attempt's. If it is refused with one of the
  attempt's own codes for a paper whose time is up (`DEADLINE_PASSED`,
  `ATTEMPT_CLOSED`), its answers are handed over as late (below). If it is
  refused as superseded (`SESSION_SUPERSEDED`) or as a body that can never be
  accepted (`VALIDATION_FAILED`), it is dropped: a superseded session must not
  overwrite a newer session's answers. The student is told which answers a
  superseded draft held (below). On any other failure the draft is kept
  and the attempt is not resumed.
- **A computer that students share** (Quizzivy/web#313). A sign-out removes that
  student's own unsent answers and unconfirmed plays from the browser, and the
  sessions the tab holds. What another student left stays until that student is
  back, and no one else's page reads it. It does not stay for ever: when somebody
  else signs in or out in that browser, the answers whose last one was typed seven
  days ago or more are removed, and so are the plays of a paper whose time is up.
  A student's own answers are never too old for that student: they are sent when
  the student is back. A draft from before v1.1, which does not say when it was
  typed, counts from its deadline.
- **Answers that miss the deadline** (T-V11.2). Nothing is typed into a paper
  whose time is up on the tab's own reckoning of the server's clock, online or
  not. Answers the server does not have by then stay on the device and go to it
  as late (`sendLateAnswers`, §15): before the paper is handed in at its
  deadline, at once when the server ended the paper earlier than the tab
  expected, when the paper is opened again, on "Tiếp tục làm bài", and
  whenever the student's app opens or the device is back online, and when the
  time runs out while the student is on another page of the app. While the
  server cannot be asked, the paper and the student's app both try again,
  waiting longer each time up to a limit. Each answer carries the time this
  device says it was typed.
  - *The student reads* how many answers are still on the device, and not to
    sign out before they are sent; then, by question number, which answers came
    after the time ran out, do not count and can be read by the teacher, and
    which were not kept at all. The first is a line under the header, the
    second also on the submitted screen; the result page names the late ones,
    which the server keeps, and not the ones that were not kept. Answers another
    page of the app sent are told in a notice with a way to the paper. What is
    to be told is kept until the paper could be read, or the student goes back
    to another page, so a failed load does not lose it.
  - *The server decides.* If the time is not up after all
    (`DEADLINE_NOT_REACHED`), because the deadline moved later meanwhile or the
    device's clock was set forward, the paper opens again on the server's
    clock, which the refusal carries, and the answers are saved the ordinary
    way. A lock the tab set by its own clock, while the server could not be
    asked, is lifted once that clock says there is time left. A paper handed in
    before its deadline takes none, and only the answers it was not handed in
    with are named as not kept. A voided one takes none either, and the notice
    of the void says so: nothing on it counts.
  - *A paper that went on elsewhere.* Unsaved answers on the old tab or device
    are not sent on. Whether the student typed them again is not known there,
    so the page names them as answers that may not have been saved and asks the
    student to check; the old tab still shows them, read-only. A paper opened
    again under a newer session than the draft's says the same in a notice, by
    question number, while the answers can still be checked. Once the paper has
    ended there, the old tab is told that it is over, as for any paper handed in
    before its deadline, with the answers that do not count.
  - *Two tabs, one session.* A tab removes a draft only if it is the one it
    wrote or took over itself. Two tabs that both type offline still write to
    one place, and the later write stays.
- **Held session.** A tab names the session it holds each time it reads an
  attempt. An in-progress paper taken over elsewhere is answered as
  `superseded`: it stays read-only after a reload or refetch, reads no local
  draft, and removes a draft only if its own session wrote it. It writes
  again only when the student continues the attempt there. A tab that holds
  no session is given the current one. Such a read still replaces the
  attempt's beacon token, and two tabs of one browser can share a session.
  "Tiếp tục làm bài" in a tab that holds a session for the attempt reads it
  with that session and starts no resume, so the tab never takes over from
  itself. When that read answers `superseded`, another tab or device has
  taken the attempt, and Continue then resumes, which takes it back and
  records the takeover, and the tab keeps its session if that resume fails.
  A tab that holds none resumes. A tab that learns it was superseded, by a
  `409 SESSION_SUPERSEDED` on a save or a play or by a read that answers
  `superseded`, sends the events it holds once, under its own session,
  through the bearer events request, drops them whatever the answer, and
  records nothing until it holds a session again.
  An attempt that has ended releases the tab's held session, and a paper
  sealed as ended or superseded stops its deadline timer.
- **Keys.** A–E choose an option, on a cloze for the open gap; a sixth has no
  key, because F flags the question. The arrows move between screens, as
  Previous and Next do, and stop at either end. Esc closes a dialog, the sheet
  or the drawer. None acts in a text field or another control
  that owns the key, with Ctrl, Alt or the command key held, while a dialog or
  the question sheet is open, or on a locked paper.

### 9.1 The landing site's pages

`quizzivy.com`, a site of its own (§5.9), drawn in `docs/design/deck/proposals/R11 Landing.dc.html` and `R11 Privacy and Status.dc.html`. It reads its page from the address, without a router. Vietnamese comes with the page and English on the first switch, from strings of its own (`features/landing/locales/`); the language and the theme are kept on the device, for this site alone. Its words say what the product has, and nothing it promises is missing from the product.

| Address | Page |
|---|---|
| `/` | The Landing. The header (three links into the page, EN and VI, the theme, "Đăng nhập" with the student's and the staff's host, "Đăng ký tư vấn"); below 960px a menu holds what the header has no room for. The hero with a photo and the join box, which follows §6.1's rules and opens `/join/<code>` on the student host. How it works in four steps, three rows on what it does, the band on fair tests, the consultation form, five questions, and the footer with the centre's lines. A quote of a student or a parent needs that person's recorded consent; there is none yet, so there is no such section (O-R11.2). |
| `/privacy` | The privacy notice, version `2026-11`: what the form asks for and why, where it is kept, for how long (12 months) and how to have it removed. It can be printed. |
| `/status` | Whether the service is up, from `GET /public/status`: checking, all normal, an update planned, being updated, or could not check. It asks once on opening and again only on "Kiểm tra lại". |
| any other | A not-found page with the way back to `/`. |

- **The form** asks for a name, a phone number, what the person is interested in, for whom, and the best time to call, and a box to tick that links to the notice. It names one mistake at a time. It sends `POST /public/leads` and then thanks the person whatever became of the request (§6.5); being told to wait and a failure each have words of their own, and what was typed stays.
- **Who is told.** Each address in `leadRecipients` (§5.6) gets an email with the given name, the interests, for whom and the best time, and a link to `/admin/leads/:id`. It never carries the phone number: the person agreed to a call, not to their number in several inboxes.

_Section of [Quizzivy — Frontend Portal & Data Model Specification](Spec-v0-3) · [Previous](Spec-08-Screens-and-Routes-Teacher) · [Next](Spec-10-Integrity-Monitoring)_


---
<sub>Generated from [`docs/quizzivy-spec-v0.3.md`](https://github.com/Quizzivy/docs/blob/develop/docs/quizzivy-spec-v0.3.md) in Quizzivy/docs. Edit that file in its repository; changes made on this page are overwritten.</sub>
<!-- generated by scripts/wiki/build.py; edit the source file in the repository -->
