_Section of [Quizzivy — Frontend Portal & Data Model Specification](Spec-v0-3) · [Previous](Spec-09-Screens-and-Routes-Student-and-Public) · [Next](Spec-11-Audio-Listening-Questions)_

## 10. Integrity monitoring (proctoring-lite)

First-class requirement. Lives in `src/features/integrity/`, consumed by `take-test` (capture) and `attempts` (review).

### 10.1 Signals

Every signal produces an append-only event `{ kind, occurredAt, clientSeq, questionId?, meta? }`.

| Kind | Source | Notes |
|---|---|---|
| `tab_hidden` / `tab_visible` | `document.visibilitychange` | Primary tab-switch signal; pair to compute away-duration. |
| `window_blur` / `window_focus` | `window` blur/focus | Catches alt-tab to another **application** — the Visibility API alone misses this. |
| `fullscreen_enter` / `fullscreen_exit` | Fullscreen API | Only when `requireFullscreen` is on. |
| `copy` / `cut` / `paste` | listeners on `document` | Always recorded; **blocked** only when `blockCopyPaste` is on. |
| `context_menu` | `contextmenu` | Recorded; blocking off by default (it breaks assistive tooling). |
| `network_offline` / `network_online` | `navigator.onLine` + fetch failures | Distinguishes cheating from bad wifi. Matters for fairness. |
| `audio_play` / `audio_ended` / `audio_blocked` / `audio_seek` | player (§11.4) | Gives the teacher listening behaviour. `audio_seek` is a jump the player put back on a recording that may not be skipped. The events only report: a question's play is counted by `POST /app/attempts/:id/audio-play`. |
| `start` | server-side | The attempt began. Written once, under the first session, at `startedAt`; it only gives that session a first row, so a flush it makes later is known to the server. It is no evidence that the tab is open. |
| `resume` | server-side | Re-entry into an `in_progress` attempt: reload, crash, device change. |
| `session_takeover` | server-side | Attempt opened in another tab/device. The teacher's timeline reads "Resumed in another tab or device". A tab that still holds the attempt's session never causes one: Continue in it reads the attempt with that session and resumes nothing (§9). |
| `page_hide` | `pagehide` | Best-effort final flush via `navigator.sendBeacon`. |
| `paper_left` | the header's × | A flexible paper left by its × (a break, F1), recorded once the answers are saved, with the question on screen, and sent with the buffer (§10.6). Not recorded under strict, nor for the browser's back button or any other way out. It carries no `awayMs`, so it is never a counted absence. |
| `paper_returned` | the engine | A flexible paper opened again in the tab and session its `paper_left` was recorded in (F1), with the question on screen, recorded once. Such a return writes no `resume`, since the tab still holds its session; this ends the break instead (§10.4). A return in another session records none, because the server's `resume` ends the break there. No `awayMs`, and not a resume in the summary's count. |

**Deliberately excluded:** devtools-detection heuristics (window-size deltas, `debugger` timing). They false-positive on zoom, split-screen, and extensions, and are bypassed in seconds. Do not implement them.

**Away-duration over count.** A 2-second blur is a notification; a 90-second blur is a search. Store both endpoints so duration is visible, and only count a strike when an away episode exceeds `minAwayMs` (default 3000ms).

### 10.2 Student-facing behaviour

Announced, visible, never silent.

- The intro page states the active rules in plain Vietnamese before starting, generated from the stored policy (§9). Under a flexible assignment (F1) the rules say the student may stop partway and come back, on another device too, before the close, that a paper not yet handed in is handed in at the close, and that switching to another tab or application while the paper is open is recorded and the teacher told, while a break by the × or a closed page does not count. If `requireFullscreen` is on, the intro's click that starts or resumes the attempt is what enters fullscreen (browsers require a gesture): "Bắt đầu" in the "Bắt đầu ngay?" dialog, or the intro's "Tiếp tục làm bài". Home's "Tiếp tục làm bài" (§9) goes straight to the paper and enters fullscreen once the resume answers, when the paper asks for it: the card does not carry the policy, so its click's activation is spent on the request, and a browser that has let it lapse refuses; the engine then opens outside fullscreen and shows the fullscreen bar described below. A start or resume the server refuses leaves the fullscreen its click entered. A browser with no fullscreen is told so and takes the test as normal.
- Each counted absence opens the deck's `alertdialog` when the student returns: "Bạn vừa rời trang làm bài", one body and one button, "Quay lại bài làm". The body says where the student stands and what happens next, and only what the server does:
  - within the allowance, "Lần này được tính là lần n trong m lần được phép…";
  - past it under `flag`, that the teacher has been told and the answers are safe (D8);
  - past it under `warn`, the count and that the answers are safe, never naming the teacher;
  - with no absence allowed (`-1`), that leaving is not allowed, with no number;
  - under `auto_submit`, that the test is submitted after the allowance, and at the last one that the next absence submits it;
  - with no limit, that leaving is recorded, once a sitting;
  - under a flexible assignment (F1), that the absence is recorded, the teacher told and the answers safe, with no count, and that the × ("Tạm nghỉ") at the top left saves the paper for later. It opens on every counted absence.

  The body does not state the seconds away or that the timer keeps running: the timer is on screen. The dialog does not close from the backdrop and has no close button; the button and `Esc` acknowledge it.
- A small persistent indicator shows remaining strikes when a limit is set: after the save line from 768, in the strip under the header below it (§9). Past the allowance it reads "Giáo viên đã được báo" under `flag`. `maxFocusLoss = 0` retains the unlimited default; `-1` permits no counted departure; positive values permit that many departures. Under a flexible assignment (F1) it shows no count: it reads "Giáo viên đã được báo" once an absence has been counted, and nothing before.
- Under a flexible assignment (F1) neither `maxFocusLoss` nor `onLimitExceeded` is applied, whatever is stored: the first counted absence flags the attempt and tells the teacher (§10.4), and no absence submits or locks the paper, on the server or in the engine.
- Under strict, `onLimitExceeded`: `warn` = dialog only; `flag` = attempt marked for the admin, student told; `auto_submit` = immediate submission on exceeding the count, retaining answers for grading and recording the violation. There is no cancellation or extra strike. The final answer/event batch is saved before the server grades and closes. While offline, the attempt is locked locally, pending answers are retained and submission is retried with a visible notice.
- Fullscreen exit shows a bar under the header with a "Quay lại toàn màn hình" button, or one sentence on a browser with no fullscreen. It is a bar, never a dialog. Never trap the student: `Esc` always works and there is always a visible way to leave and submit.
- Once the attempt is submitted on an assignment that requires fullscreen, by the student, the timer or an auto-submit, the engine leaves fullscreen itself. That exit is the app's, so from then on no `fullscreen_enter` or `fullscreen_exit` is recorded, the student's own on the submitted screen included. A paper that is locked without a submit (taken over, already ended) stays as it is while it is on screen.
- Leaving the paper by any way out, the ×, the browser's back button or any other navigation, leaves the fullscreen the engine asked for, once the engine has unmounted and none is mounted a tick later (so React's development remount keeps it). The monitor's listeners are gone by then, so that exit is not recorded. A fullscreen the assignment did not ask for is left alone.
- Under `blockCopyPaste`, a copy, cut or paste is stopped and recorded, and a danger toast says "Sao chép và dán đã bị tắt trong bài này": one toast, however often.
- Under five minutes the timer takes the danger tones (D8); a flexible paper's timer counts down only in its last hour (§9). A polite live region says the time left once when it passes 5:00 and once when it passes 1:00.
- While the maintenance or sign-in-again overlay (§9) covers the engine, no focus change is recorded. An away episode already open when one appears is dropped, so time on an overlay never counts against the student.
- The engine adopts the server's deadline from every autosave (`deadlineAt`). It also adopts it from a timer submit that came too early (`409 DEADLINE_NOT_REACHED`; the server allows 5 s of grace). So a teacher's extension, or a maintenance window's, reaches an open attempt on its next autosave.

### 10.3 Policy defaults (per assignment)

`requireFullscreen: false`, `blockCopyPaste: true`, `maxFocusLoss: 0`, `onLimitExceeded: 'flag'`. Conservative on purpose — the teacher opts into stricter modes per test.

The assignment's mode is `strict` unless the teacher's assignment defaults store `flexible` (F1). A flexible assignment stores the policy whole and applies `requireFullscreen`, `blockCopyPaste` and `minAwayMs`; `maxFocusLoss` and `onLimitExceeded` wait, unapplied, for a switch back to strict before the open.

### 10.4 Teacher review

What the teacher sees, by D8 (R4). One tone marks "Flagged" everywhere, the danger tokens (`features/integrity/tones.ts`): the dashboard's figure and its Recent activity marker, the assignment's Flagged count, the roster's row, the attempt sheet and the attempt page, and the flagged notification.

- **The Flagged count** on Assignment detail's progress card (T-D4.22) counts the flagged attempts that are not voided: exactly the rows its filter shows, over the whole roster whatever the search. A flagged attempt that is later voided leaves the count.

- **Under a flexible assignment** (F1) the first counted absence flags the attempt, which then reads "Flagged" in the same tone, and tells the teacher (`attempt.flagged`, §15). Each later counted absence tells them again with the new count: a teacher holds one such item per attempt for each quarter of an hour on the clock, which each later absence in that quarter updates and marks unread again, and its email, where the teacher's switch sends one, goes at most once per attempt in each quarter of an hour. Nothing is done to the paper: the events are information.
- **Two times** (F1). The roster and the attempt sheet show time on the paper ("Thời gian trên bài"), the visible time the engine reported over every sitting (§10.6), in minutes, and under it the time from start to hand-in when that comes to a different number of minutes ("trong 2 ngày 1 giờ"). An attempt started before F1 has no time on the paper and shows the elapsed time as before; the roster's column is named for both times once any of its rows reports time on the paper.

- **The roster** (the assignment's Students tab) shows Focus lost as "—" or "{n}×", in danger ink after a flag icon once the attempt is flagged, on a row in the danger's soft tone. Where the column is hidden, the same mark sits under the student's name.
- **The attempt sheet** draws a compact timeline from the start (info) to "Submitted" (success, once handed in). Leaving the test and an automatic submission are danger, with the time away on the label ("Left fullscreen · 14 s"); every other kind keeps a neutral dot.
- **The rules** keep §10.5's honest limits beside the integrity policy in the assignment wizard.

`/teacher/attempts/:id` → **Integrity** tab: ordered timeline with event kind, wall-clock time, offset from attempt start, duration for paired events, and the question on screen. Summary strip: total away-time, away episodes ≥ `minAwayMs`, paste count, resume count, audio replays. Neutral text — no red banners, no "CHEATING DETECTED". The teacher judges; the app reports. Once an attempt's events fall on more than one day (F1), the first event shown of each day carries its date ("Thứ 2, 22/09 · 19:02:10") and an offset past a day reads "1 ngày 01:29:30". A break (`paper_left`) reads "Tạm nghỉ" in the neutral weight, its length running to the next `resume`, `session_takeover` or `paper_returned`. A return in the same tab writes no `resume`, since the tab still holds its session (§10.1, §10.6) and "Tiếp tục làm bài" only reads the attempt with it, so the engine records `paper_returned` there: the break ends at it, the timeline draws no row for it, and a later move to another device no longer draws the break across the same-tab sitting. An audio play with no recorded end shows no duration and is not called ongoing.

Sessions are ordered by their earliest `receivedAt`, with `sessionId` breaking
ties. Within a session, `start` and `resume` come first and `session_takeover` last.
Within each priority, two events with different non-null `clientSeq` values
compare by `clientSeq`; otherwise by `occurredAt` and then event id. This order
is not a guarantee of wall-clock chronology across tabs or sessions.

The timeline draws no row for `start`: the synthetic "Started" row already
marks it, and an attempt whose only recorded event is `start` shows the empty
state.

### 10.5 Honest limits — say this in the UI help text

Browser monitoring detects *this tab* losing focus. It cannot see a second device, a phone beside the laptop, a person in the room, or a printed sheet. The signals are **evidence for a conversation**, not proof. Do not build auto-zero or auto-ban features that assume otherwise.

### 10.6 Client implementation

- One `useIntegrityMonitor` hook owns every DOM listener that records a
  signal or stops one, registered and torn down in a single `useEffect`.
  Four signals are recorded outside it, by a question's audio player through
  `recordAudioEvent` (§11.4): `audio_play` from its play callback,
  `audio_ended` when playback reaches the end, `audio_blocked` when the browser
  refuses to start it, and `audio_seek` when the player puts a jump back.
  None changes a play count. A shared recording's play is written by the
  server (§11.5); the browser records its end and block with `scope: group`
  and `recordingId` in `meta`, without a question id. A known end duration is
  elapsed device wall time since the latest start, clamped to zero if the
  clock moved backwards; it is not total listening time. A resume overwrites
  that start; an end or block clears it. The timeline pairs the latest open
  play once, by question id first or otherwise by recording id. It accepts
  numeric `durationMs` from 0 through 86,400,000, truncating fractions to
  whole milliseconds; missing, malformed or out-of-range durations fall back to the
  nonnegative span between event clocks. Delayed play counts or clock skew
  can leave events unpaired. Overlapping sessions have no play-id matching.
  Other hooks listen to some of the same events and record and stop nothing:
  `useClipboardNotice` has its own `copy`, `cut` and `paste` listeners on
  `document`, only to show §10.2's toast; `useSaveStatus` listens to `online`
  and `offline` on `window`, only for the save line (§9); `useVersionWatch`
  listens to `visibilitychange` on `document`, only to look for a newer build
  (§9). The monitor records and stops whether or not they run.
- Events buffer in memory + `sessionStorage`, flush with the autosave batch, and immediately on `pagehide` via `sendBeacon`. Leaving the engine while the attempt goes on sends what is buffered through the same beacon and keeps the sequence in `sessionStorage`, so a return in the same session numbers on from it; once a tab learns that the attempt has ended or was taken over, what is buffered goes out once through the bearer endpoint, nothing more is recorded, and the buffer is forgotten (T-V11.2), so the events of a tab that was offline until after the deadline are not lost. Under flexible the × also marks the stored buffer as on a break (F1); the monitor beginning the same session again clears the mark and records `paper_returned` (§10.1), and a buffer begun for another session drops it. When `sessionStorage` throws, the buffer, its numbering and the mark are kept in memory by attempt and outlast the engine's unmount, as the held session does, but not a reload. A tab that begins a new session on an attempt whose stored buffer belongs to another session still holding events sends those events first, through the bearer `POST /app/attempts/:id/events` under their own session id, which the server accepts as one the attempt has recorded events under, in slices of at most 500, one after another; a refusal or a failure drops the rest quietly, and the new session is not held back. No request carries more than the contract's 500 events: an autosave or the pagehide beacon takes the oldest 500 and leaves the rest buffered, and an autosave that leaves events schedules the next one. The pagehide beacon takes the oldest events that fit about 60 kB, because `sendBeacon` refuses a body above 64 KiB, and removes them from the buffer only when the browser took them. Submitting, manually or by `auto_submit`, flushes again while events wait, so none is dropped when the attempt ends. A page that is unloading, not one that may return from the back/forward cache, records nothing after `page_hide`, so a reload leaves no open away episode.
- **Time on the paper** (F1, both modes). The engine adds up, on the device's
  clock, the time the paper is loaded, not locked and not being submitted while
  the document is visible and no maintenance or sign-in-again overlay covers it.
  Each save sends what the server has not acknowledged yet as `activeMs`, at
  most 600,000; the pagehide beacon carries it too, and it is settled once the
  browser takes the beacon, so a page restored from the back/forward cache does
  not send it again. A save goes at least once a minute while time has accrued
  and nothing else is on its way, and a manual hand-in reports before it
  submits. The server adds at most the time since that session's previous
  report plus 5 seconds, only while the attempt is in progress, before its
  deadline and from its current session; a superseded session's report is
  dropped, and an attempt started before F1 stays unmeasured. A lost beacon
  under-reports; the server's clock caps the rest.
- `clientSeq` uses an attempt-relative millisecond offset, calibrated by
  `getAttempt` from `startedAt` and `serverTime`, and is never below the tab's
  stored next sequence. It increases within a tab. The offset component caps
  at 2,000,000,000; subsequent local increments can exceed that value.
  Response latency, clock changes and local increments can cause reordering
  or collisions across tabs, even for events in different milliseconds.
  Cross-tab chronology and uniqueness are not guaranteed. Older builds still
  send counters from zero, which the server accepts. The append-only dedup
  key remains `(attempt, session, clientSeq)`; a repeated key is treated as a
  retry and not stored. A `clientSeq` above 2,147,483,647 or below 0 answers
  `400` on every path that takes events, the beacon included, and writes nothing.
- A flush names the session it was written under. The server accepts the
  attempt's current session, or one that began with a `start` or `resume` and
  so has a row of its own (a superseded tab finishing its flush), and answers `403 FORBIDDEN`
  for any other id without writing. A flush never changes which session is
  current.
- Failed background event flushes do not block answering or manual submission.
  The immediate `auto_submit` policy retries its final answer/event batch before
  confirming submission so the violation is retained with the answers.
- An event transport failure alone does not block input. The explicit `auto_submit` policy locks further answering once exceeded, while preserving and retrying the pending answers.

---

_Section of [Quizzivy — Frontend Portal & Data Model Specification](Spec-v0-3) · [Previous](Spec-09-Screens-and-Routes-Student-and-Public) · [Next](Spec-11-Audio-Listening-Questions)_


---
<sub>Generated from [`docs/quizzivy-spec-v0.3.md`](https://github.com/Quizzivy/docs/blob/develop/docs/quizzivy-spec-v0.3.md) in Quizzivy/docs. Edit that file in its repository; changes made on this page are overwritten.</sub>
<!-- generated by scripts/wiki/build.py; edit the source file in the repository -->
