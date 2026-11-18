_Part 4 of 4 of [20 — Data Model](Plan-20-Data-Model) · [Previous](Plan-20-Data-Model-Part-3)_

## 63. Messaging (T-R7.9, T-R7.12, D17)

Five new empty tables, `00163` to `00167`, plus two follow-ups in T-R7.12. Each of `00163` to `00167` checks
that `quizzivy_maintenance` exists, as `00139` does, and fails without it.

`00163_create_message_attachments.sql` adds `app.message_attachments`, a staff member's file: `uploaded_by`
`RESTRICT`, a unique `storage_key` (objects under `messages/`), a sniffed `mime_type` among PDF, DOCX, DOC,
PNG, JPEG, MP3 (`audio/mpeg`) and M4A (`audio/mp4`) (`message_attachments_mime_type_check`; no WebP: an
image must pass `image.DecodeConfig`'s dimension cap), `bytes` 1 to 20 MiB, an `original_filename` of 1 to
200 characters (stored ending in an extension of the sniffed type, T-R7.11), a 32-byte `checksum_sha256`,
and `message_attachments_uploader_idx (uploaded_by, created_at)`. The app role holds `SELECT`, `INSERT` and
`DELETE` (no `UPDATE`): it deletes an unsent file, and once a message names one, the `RESTRICT` key from
`messages` keeps it. The daily housekeeping removes files left unsent for 24 hours, scanning the table by
`created_at` once a day, and objects under `messages/` that no row names.

`00164_create_conversations.sql` adds `app.conversations`: a class channel (`kind = 'class'`, `class_id`
alone, `conversations_class_shape`) or a direct thread (`kind = 'direct'`, `staff_id` and `student_id`
alone, `conversations_direct_shape`), with `conversations_participants_differ`. `conversations_class_key
(class_id) WHERE kind = 'class'` and `conversations_direct_key (staff_id, student_id) WHERE kind =
'direct'` give one channel per class and one thread per pair, and are the targets of the first post's
`ON CONFLICT DO NOTHING`: the row is created by the first post. `conversations_staff_idx` and
`conversations_student_idx` on `(…, last_message_at DESC) WHERE kind = 'direct'` serve each side's list.
Every key is `RESTRICT`: a class whose channel has posts, or an account with a thread, is never hard-deleted,
and the 409 names `referencedBy: messages`. The app role inserts, and updates `last_message_at` alone.

`00165_create_messages.sql` adds `app.messages`: `conversation_id`, `sender_id`, a client-made `client_id`,
`body` and `attachment_id` (unique: one file belongs to one message), every key `RESTRICT`.
`messages_body_check` stores the body trimmed, 1 to 4000 characters (`body = btrim(body, E' \t\n\r')`),
`messages_has_content` requires a body or a file, `messages_sender_client_key UNIQUE (sender_id, client_id)`
makes a retried send idempotent, and `messages_conversation_idx (conversation_id, id DESC)` serves pages, the
unread count and the newest message. The table is append-only for the app role (D-75). A post locks its
thread's row `FOR NO KEY UPDATE` before the message id is made, so a thread's ids follow the order its posts
commit and a reader who polled past an id cannot miss an earlier one.

`00166_create_conversation_reads.sql` adds `app.conversation_reads`, one pointer per reader per thread:
PK `(conversation_id, user_id)`, both `ON DELETE CASCADE`, `last_read_message_id` with no key (compared with
`messages.id` in uuidv7 order) and `read_at`. The app role holds `SELECT`, `INSERT` and `UPDATE`; the
pointer only moves forward (`ON CONFLICT … DO UPDATE … WHERE old < new`). The unread count is the other
people's messages past the pointer.

`00167_create_messaging_ties.sql` adds `app.messaging_ties (staff_id, student_id, since)`, who has taught
whom (O-R7.8, D-76): PK `(staff_id, student_id)`, both `ON DELETE CASCADE`,
`messaging_ties_participants_differ`. Up fills it from today's `class_members` joined to their class's
teacher and from the audit log's `class.member_enrolled` rows, each pair once, `since` the earliest moment
known. `shared/ties` (`Enrolled`, `Reassigned`) writes a tie in the transaction of every enrolment (the
join with a code, `addClassMember`, `createStudent` and `createUser` with a class, the user import) and of
every change of teacher (an Admin's, and R5's content transfer); a write that ties locks the class
`FOR SHARE` first, and the join with a code now locks the class before the code row. Leaving a class removes
nothing. The app role holds `SELECT` and `INSERT`. Before the fill the file adds two constraint triggers,
`class_members_fill_messaging_ties` (after insert on `class_members`) and `classes_fill_messaging_ties` (after
an update that changes `teacher_id`), `DEFERRABLE INITIALLY DEFERRED`, each `ON CONFLICT DO NOTHING`, so the
R6 binary's enrolments during the rolling deploy are tied at their commit (D-78). Their functions are
`SECURITY INVOKER`, with `search_path` pinned and `EXECUTE` revoked from `PUBLIC`. **R8's contract step drops
both triggers and both functions.** Creating them holds `SHARE ROW EXCLUSIVE` on `class_members` and
`classes` until the file commits.

`quizzivy_maintenance` holds `DELETE` on the five tables and `SELECT` only on the columns D16's anonymisation
finds rows by (D-77): `message_attachments (id, uploaded_by)`, `conversations (id, kind, staff_id,
student_id)`, `messages (id, conversation_id, attachment_id)`, `conversation_reads (conversation_id,
user_id)`, `messaging_ties (staff_id, student_id)`. Anonymisation (T-R7.12) deletes the account's direct
threads with their messages, pointers, files' rows and bell items, and its ties, in one transaction; class
channel posts stay. The objects of deleted file rows go at the next housekeeping run. `00168` grants it
`SELECT (owner_id)` on `question_sets`, which the owner check of anonymisation reads. `00169` replaces the two
fill-trigger functions so that they skip an anonymised account (`anonymous-{id}@anonymous.invalid`) and
deletes anonymised accounts' ties; its Down restores `00167`'s bodies and does not bring the deleted ties
back.

Attempt-event cards in a staff member's thread are not rows. They are computed when the thread is read, from
the student's flagged attempts on assignments the reader sees in the papers list (`visibility.Papers`), from 24
hours before the thread's first message (T-R7.10b). Storing them would create threads out of flags and repeat
the flagged notification, and the student's projection must not carry them (DG-91).

Known gaps, accepted while the tables are small and deletions rare: a user's deletion scans `messages`
(`sender_id`) and `conversation_reads` (`user_id`); the `RESTRICT` checks on `conversations` cannot use the
partial indexes; anonymisation's tie delete scans `messaging_ties` by `student_id`.

## 64. Notification switches and email (T-R7.9, T-R7.13, T-R7.14)

`notification_preferences_event_check` admits seven events: `attempt.submitted`, `attempt.flagged`,
`assignment.closing`, `assignment.due_soon`, `result.ready`, `message.received` (`00162`, T-R7.9) and
`summary.weekly` (`00170`, T-R7.13). Each replaces the CHECK by name, `NOT VALID` then `VALIDATE`. `00162`'s
Down deletes the saved `message.received` rows and restores R4's five; `00170`'s deletes the
`summary.weekly` rows and restores `00162`'s six. Plan 77 gave both events to T-R7.13; `message.received`
landed with the messaging contract, which already answered six rows.

`email` governs email since R7 (T-R7.13). A missing row is the deck's default: in the app on, except
`summary.weekly`; by email on for a teacher's `attempt.flagged`, `message.received` and `summary.weekly`, off
for `attempt.submitted` and `assignment.closing`. A student has one switch for both channels (DG-82): a
student's `email` is always stored equal to `in_app`, and a student's email is decided by `in_app`.

`00171_reset_pre_r7_notification_emails.sql` is a data step. R4's page showed only the In app switch and
saved every row with `email = false`, which no one chose. It sets `email = true` on a staff member's saved
`attempt.flagged`, `message.received`, `summary.weekly`, `assignment.due_soon` and `result.ready` rows that
hold false, keeps a row that holds true, and sets a student's `email` to their `in_app`. Its Down changes
nothing: the column was never read before R7 (O-R7.9).

Share and collaborator notices have no switch (`content.shared`, `test.published_by_collaborator`), nor have
the AI assistant's three, whose emails T-R7.23 added. Their in-app dedupe keys are
`shared:{kind}:{resource}` and `collaborator_published:{test}:{version}`. A message item is
`msg:{conversation}`, renewed per message (§34), and `summary.weekly` items are keyed `weekly:{isoWeek}`,
written by the scheduler under the switch's in-app column, off by default, and never rewritten. The email
side is §49.

**The scheduler** (T-R7.14) is one loop in each API process: it reads the next due moment from the database
at start-up and after each run and sleeps until then or six hours (`ScheduleIdle`), whichever is first;
assignment create, update, reopen, extend and override writes wake it at once. Each run is one transaction
under advisory lock `(73819, 42)` (§28) and processes every moment of the last 26 hours
(`ScheduleLookback`); a run that does not get the lock tries again after 30 seconds, and a failed one after
five minutes. An open assignment wakes it at close − 24 h, close − 1 h and, for an after-close release, at
the close. It adds no migration; `quizzivy_app` already reads every table it names and may take advisory
locks.

## 65. Email suppressions (T-R7.15, O-R5.2, D-79)

`00172_create_email_suppressions.sql` adds `app.email_suppressions`, the addresses no mail goes to:

```sql
CREATE TABLE app.email_suppressions (
  address           text PRIMARY KEY,                -- email_suppressions_address_check: lower(btrim(address))
  reason            text NOT NULL,                   -- email_suppressions_reason_check: bounced | complained
  provider_event_id text NOT NULL UNIQUE,            -- the delivery's svix-id
  created_at        timestamptz NOT NULL DEFAULT now()
);
```

Written by Resend's signed webhook (`POST /public/email-events`) for a hard bounce (`email.bounced` whose
`data.bounce.type` is `Permanent` or absent) or a complaint (`email.complained`), and only for an address
an `app.email_outbox` row (`lower(btrim(to_address))`) or an account (`lower(email)`) holds, in the same
statement as the insert, with `ON CONFLICT DO NOTHING`: a replay and a second event for a listed address
change nothing, and the first reason stays. A soft bounce and an unknown address store nothing. Read by R5's
dispatcher, which closes each due row to a listed address with `SUPPRESSED` before it claims (§49). There is
no foreign key (D-79): a user's new email is not on the list, which is how an Admin lifts a suppression
until a screen shows one (O-R7.3). The primary key serves the dispatcher's probe and the insert, the unique
key the replay check; the outbox probe has no index on the address, over a table of a few thousand rows.

`quizzivy_app` holds `SELECT`, `INSERT` and `DELETE` (the last for a future "lift" action), no `UPDATE`;
`quizzivy_maintenance` holds nothing, so D16's anonymisation does not remove a suppression (O-R7.12). The
file creates one empty table with no foreign key and locks nothing else; its Down drops it.

## 66. The maintenance console's decision email (T-R7.23, O-R7.19, D-80)

`00173_grant_maintenance_decision_email.sql` lets `cmd/maintenance ai-credits approve` and `decline` with
`-apply` email the teacher, as the Admin operation does (the owner's decision of 2026-11-16). The console hands
the decision to Notify with its email channel, which queues the row in the outbox (§49); the API's and the
worker's dispatchers send it. The grants are what that path runs, column by column:

- `SELECT (email)` on `notification_preferences` and `SELECT (locale)` on `users`, which the recipient
  query and the outbox's INSERT read;
- `INSERT` on the ten columns of `email_outbox` that `Outbox.Enqueue` names, and `SELECT (id, dedupe_key)`
  for its `RETURNING id` and its fallback read by key;
- `UPDATE` on `ai_credit_requests` narrowed from every column (00139) to `status`, `decided_by` and
  `decided_at`, the three the decision writes.

The role still cannot read, change or delete a queued row, and holds nothing on `email_suppressions` (§65).
A `BEFORE INSERT` trigger, `email_outbox_maintenance_guard`, fires `WHEN (current_user =
'quizzivy_maintenance')` and raises `42501` unless the row is the decision email
(`ai_credit_request_decided`) of a request in `approved` or `declined`, with no sealed secret, `params`
holding the request's id alone, `dedupe_key` `email:ai_decision:<request>:<teacher>`, to the teacher's own
address. With the unique dedupe key the role can queue at most one row per decided request (D-80); what the
email says is read again when it is sent. The function is `SECURITY INVOKER` with a pinned `search_path` and
no `EXECUTE` for `PUBLIC`, as 00139's users guard is. `privileges_test.go` pins the grants in both
directions, and its Down restores 00172's grants exactly.

## 67. Assignment modes and time on the paper (T-F1.2, D-81)

`00174_assignment_modes.sql` adds F1's mode to assignments and the time on the paper to attempts
([`docs/plan/77f-f1-assignment-modes.md`](Plan-77f-F1-Assignment-Modes), spec §10.2, §10.6 and §13.3):

```sql
CREATE TYPE app.assignment_mode AS ENUM ('strict', 'flexible');

ALTER TABLE app.assignments ADD COLUMN mode app.assignment_mode NOT NULL DEFAULT 'strict';

ALTER TABLE app.attempts
  ADD COLUMN active_ms bigint,                 -- attempts_active_ms_check: active_ms >= 0
  ADD COLUMN active_reported_at timestamptz;

GRANT SELECT (mode) ON app.assignments TO quizzivy_maintenance;
```

- **`assignments.mode`.** `strict` is the product as it was at v0.14.0; `flexible` makes an attempt's
  deadline its student's close and never acts on an absence. The default is a constant, which
  PostgreSQL 18 stores as metadata, so no row is rewritten, every existing assignment reads strict,
  and the v0.14.0 binary's insert, which names no such column, writes strict during the rolling
  deploy. `duration_minutes` and the leaving rule (`integrity_max_focus_loss`,
  `integrity_on_limit_exceeded`) stay `NOT NULL` and are stored, unapplied, under flexible: a nullable
  time limit would break the v0.14.0 binary's scan and a required response field. `app` now holds seven
  enum types (`migrate_test.go`).
- **`attempts.active_ms` and `active_reported_at`.** The paper's visible time as the engine reports it,
  capped by the server's clock, and the moment of the current session's last report. NULL is "not
  measured": a row from before F1, and one the v0.14.0 binary inserts during the deploy, which names
  neither column. A start writes `0` and its `started_at`. A resume moves `active_reported_at` to its
  time on a measured row and leaves a NULL one NULL. A save or an events flush that names `activeMs`
  adds `least(activeMs, now − active_reported_at + 5 s)`, never below zero, and sets
  `active_reported_at = now`, in the transaction that writes the request, only while the attempt is `in_progress`, its
  deadline has not passed and the request's session is the current one (`creditActive`). The monitor
  and the attempt review read `active_ms / 1000`.
- **The check** is added `NOT VALID` and validated in the same file, as `00147` does: every row is
  NULL, so the validation finds nothing. `lock_timeout` is 5 s in the Up and the Down, so a lock the
  file cannot get fails it at once rather than queueing writers behind the `ACCESS EXCLUSIVE` its
  `ALTER`s take. The file adds no index.
- **The grant.** `cmd/maintenance window-schedule` recomputes a flexible attempt's deadline from its
  student's close instead of adding the window's length (spec §13.9), so it reads `mode` beside the
  columns `00139` grants (§55). `privileges_test.go` pins it.
- **The Down** refuses while a flexible assignment exists (D-81); otherwise it revokes the grant and
  drops the two attempt columns, the mode and the type. goose up, down and up runs in CI, and
  `TestTheAssignmentModesRollbackRefusesWhileAFlexibleAssignmentExists` pins the refusal.

_Part 4 of 4 of [20 — Data Model](Plan-20-Data-Model) · [Previous](Plan-20-Data-Model-Part-3)_


---
<sub>Generated from [`docs/plan/20-data-model.md`](https://github.com/Quizzivy/docs/blob/develop/docs/plan/20-data-model.md) in Quizzivy/docs. Edit that file in its repository; changes made on this page are overwritten.</sub>
<!-- generated by scripts/wiki/build.py; edit the source file in the repository -->
