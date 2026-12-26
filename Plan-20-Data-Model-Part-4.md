_Part 4 of 4 of [20 — Data Model](Plan-20-Data-Model) · [Previous](Plan-20-Data-Model-Part-3)_

## 59. Rubrics, matching and band grades (T-R6.1b)

**`00150_create_question_rubric_criteria.sql`** creates `app.question_rubric_criteria (id, question_id → questions
ON DELETE CASCADE, ordinal ≥ 0, label 1..80 and not blank)` with `UNIQUE (question_id, ordinal) DEFERRABLE INITIALLY
IMMEDIATE`, the D-13 reorder pattern, and `app.test_version_rubric_criteria`, the same shape against
`test_version_questions`, with a plain ordinal key and a second key `(test_version_question_id, id)`. The app role
may not `UPDATE` the copy, as `00039` does for the frozen group graph. At most six criteria per question is the
bank's rule (T-R6.3). When criteria exist, the band is their mean rounded half up to 0.5,
`floor(mean × 2 + 0.5) ÷ 2`; without them the grader sets the band directly (D-65). Down refuses while either
table holds a criterion, since a frozen rubric is part of a published essay's grading (QC-R6B-1), and otherwise
drops both.

**`00151_index_question_options_identity.sql`** is `-- +goose NO TRANSACTION` and builds
`question_options_question_id_id_key ON app.question_options (question_id, id)` and
`test_version_options_question_id_id_key ON app.test_version_options (test_version_question_id, id)`, both
`UNIQUE` and `CONCURRENTLY`, since both tables hold rows and every save and publish writes them. An FK may
reference the columns of a non-partial, non-deferrable unique index directly; `question_options_ordinal_key` cannot
serve, being `DEFERRABLE`. Nothing attaches the index with `ADD CONSTRAINT … UNIQUE USING INDEX`, which would hand
it to the constraint so that dropping the constraint dropped the index. Each build is preceded by
`DROP INDEX CONCURRENTLY IF EXISTS`, so a rerun after an interrupted build removes the `INVALID` leftover instead of
finding the name taken and recording the file over an index that enforces nothing (as `00133` and `00138` do). Down
drops both.

**`00152_create_question_match_items.sql`** (D-66):

- `app.question_match_items (id, question_id → questions ON DELETE CASCADE, ordinal, text 1..500 and not blank,
  correct_option_id)`, with `question_match_items_option_fk FOREIGN KEY (question_id, correct_option_id) REFERENCES
  app.question_options (question_id, id) ON DELETE NO ACTION`, the deferrable ordinal key, and
  `question_match_items_option_idx (question_id, correct_option_id)` for the FK's check when an option is deleted.
- `app.test_version_match_items`, the same against `test_version_questions` and `test_version_options`, with
  `UPDATE` revoked.
- `match_allow_reuse boolean` on `questions` and `test_version_questions`, with
  `CHECK ((type = 'matching') = (match_allow_reuse IS NOT NULL))` added `NOT VALID` and validated (§58). A
  matching row can exist from `00145` on, so each table is first backfilled with `false`, the strict reading, and
  the file applies wherever `00145` has run.

The choices are the question's options in their order, none `is_correct`, keyed with roman numerals by the
editor; the items carry letters. `NO ACTION` is checked at the end of the statement, so the purge of a matching
question, which cascades to options and items together, passes, while deleting an option an item still names is
refused; `RESTRICT` would depend on the order the cascade visits the two tables. A bank save that rewrites a
question's options must therefore rewrite its items in the same statement or delete them first (T-R6.3). The
editor's bounds are 12 options and 20 items (plan 76, DG-113), the bank's rule. Down refuses while a matching
question exists in either table, or any item does (QC-R6B-1): it runs before `00145`'s refusal on a rollback to
v0.12, and without its items and its reuse rule a published matching question can never be marked again.
Otherwise it drops the columns and the tables; the indexes stay for `00151`'s Down.

**`00153_add_attempt_answer_bands.sql`** (D-67):

- `attempt_answers.band numeric(3,1)` with `attempt_answers_band_step CHECK (band IS NULL OR (band BETWEEN 3 AND 9
  AND band * 2 = trunc(band * 2)))` and `attempt_answers_band_needs_score CHECK (band IS NULL OR manual_score IS NOT
  NULL)`, both `NOT VALID` then validated. `numeric(3,1)` rounds 6.25 to 6.3 before the CHECK runs, which the step
  rule then refuses.
- `app.attempt_answer_criteria (attempt_id, question_id, criterion_id, band numeric(3,1) NOT NULL)`, `PRIMARY KEY
  (attempt_id, question_id, criterion_id)`, `FOREIGN KEY (attempt_id, question_id) → attempt_answers ON DELETE
  CASCADE`, and `attempt_answer_criteria_criterion_fk FOREIGN KEY (question_id, criterion_id) →
  test_version_rubric_criteria (test_version_question_id, id) ON DELETE RESTRICT`, with the same step CHECK and an
  index on `(question_id, criterion_id)` for the RESTRICT check. The plan named a single-column `criterion_id` FK;
  the composite one also refuses a grade naming another question's criterion, and the index follows it (D-68).

`manual_score = round(band × points ÷ 9, 2)`, so `final_score`, `finishGrading` and every points total are
unchanged. The criteria table is not append-only: a regrade replaces its rows, as it overwrites `manual_score`. A
grade that changes a mark is audited since T-R6.7 (D-069 in `decisions.md`, spec §13.4): one `attempt.graded` row per
attempt, whose diff holds the changed `manualScore`, `band` and `criteria` as `{old, new}`; the tables themselves keep no
history. The retention sweep keeps
answer rows (D-61), so a band outlives a removed response with its points. Down refuses while any band or criterion
grade exists, and otherwise drops the table and the column.

Every transactional file in this section, Up and Down, sets `lock_timeout = '5s'` (QC-R6M-4, QC-R6M-6), as §58's do;
`00151` runs outside a transaction and builds its indexes `CONCURRENTLY`, so it takes no lock that blocks writers.
It waits, without a bound, for transactions older than it, so the deploy should not start beside a long one
(QC-R6B-5). Nothing in the database ties a criterion, an item or a band to its question's type (QC-R6B-3): the
bank's rules (T-R6.3) and the grader (T-R6.4) do. A v0.12 binary that regrades an essay overwrites `manual_score`
and leaves `band`, so no binary older than T-R6.7 (band grading) may grade once bands are written.

## 60. Media in question prose (T-R6.2b, DG-109, D-064)

An image or audio block in a question's prompt or explanation names a media asset by id inside the JSON
(`prompt_content`, `explanation_content`). `00154` makes each such name a row, so the database and not a scan of the JSON
answers whether an asset is in use (D-69):

- `app.question_media_references (question_id → questions ON DELETE CASCADE, field, media_asset_id, media_asset_kind)`,
  primary key `(question_id, field, media_asset_id)`, written by `WriteMediaReferences` in the transaction that writes
  the content and rewritten on every write.
- `app.test_version_question_media_references`, the same keyed by `test_version_question_id`, written at publish
  (T-R6.5b) and never updated (`REVOKE UPDATE`, as `00039` does for the frozen group graph).

`field` is `prompt` or `explanation` (a CHECK), because the two are reached differently: a student signs a frozen prompt's
media while sitting the paper, and an explanation's only through the gated result. The composite FK onto
`media_assets (id, kind)` refuses an image block that names a recording, and `RESTRICT` keeps an asset row while any row
names it. A prompt's audio marker names no asset (it places the question's own `media_asset_id`), so it has no row. The
readers ("Used in", the delete refusal, the question count, the unreferenced sweep, staff readability and student reach)
treat a row exactly as they treat the question's attached media. The Down refuses while either table holds a row.
Both tables carry `00113`'s `media_asset_binding_guard`, so no row can name a file the sweep removed, and the guard's
coverage test now finds every `app` table with a `media_asset_id` column rather than a fixed list (QC-R6D-1).

## 61. Consultation requests (T-R11.6, D18, D-71)

`00156_create_leads.sql` adds `app.leads`, one row per request the landing site's form stored (`POST /public/leads`):

- what the person typed: `full_name` (1 to 120 characters, trimmed), `phone_digits` (`^[0-9]{9,15}$`, the digits of the
  number as typed, so one number written two ways is one value), `interests text[]` (at most five of `ielts`, `toeic`,
  `communication`, `kids`, `business`), `course_for` (`self`, `child`, `company`), `call_time` (`any`, `morning`,
  `afternoon`, `evening`) and `locale` (`vi`, `en`), each a `text` with a CHECK, as `notifications.kind` is (D-28);
- the consent: `privacy_notice_version` and `consented_at`, both `NOT NULL`;
- the handling: `status` (`new`, `contacted`, `closed`, default `new`), `note` (1 to 1,000 characters or `NULL`),
  `handled_by` (→ `users`, `ON DELETE SET NULL`) and `handled_at`;
- `created_at` and `updated_at`, the latter by `app.set_updated_at()`.

There is no column for an IP address or for anything about the device, and a test pins the column list, so adding one
takes a decision (D-71). Indexes: `(created_at DESC)` for the Admin's list and the sweep's cutoff,
`(status, created_at DESC)` for a tab and the count of new requests, `(phone_digits, created_at DESC)` for the form's
cap on repeats, and a partial one on `handled_by` for the cascade from `users`.

The form's cap, two stored requests per number in 24 hours, is counted under a transaction-scoped advisory lock on the
number (`pg_advisory_xact_lock(73821, hashtext(phone_digits))`, §28's registry), because concurrent requests would
otherwise all count before any inserts. The request and one `lead_received` email per recipient are written in one
transaction.

`quizzivy_app` holds `SELECT`, `INSERT`, `UPDATE` and `DELETE` through `00009`'s default privileges. The retention
sweep's fourth step deletes rows created more than 12 months ago as `quizzivy_maintenance`, in batches, and writes one
`retention.leads_removed` audit row per batch that removed any; its grant is `SELECT (id, created_at), DELETE`
(`00139`'s rule: the role reads nothing a command does not compare). The 12 months is D18's, not a setting, and the
step runs under the sweep's one switch (O-R11.5).

`00157_add_organization_lead_recipients.sql` adds `lead_recipients text[] NOT NULL DEFAULT '{}'` with
`CHECK (cardinality(lead_recipients) <= 5)` to `app.organization_settings`: the addresses told of each new request,
stored lower-case. The constant default needs no fill. Both files set `lock_timeout = '5s'` and have a working Down.

## 62. Question sets, content shares and co-editing provenance (T-R7.1)

Three files, two new empty tables and two nullable columns on populated ones. No index is built on a
populated table, so none is `NO TRANSACTION`; each sets `lock_timeout = '5s'` and has a working Down.

`00159_create_question_sets.sql` adds `app.question_sets`, a named, ordered selection of its owner's
standalone bank questions (DG-90, interim):

- `owner_id` and `created_by` → `users` `ON DELETE RESTRICT`, `updated_by` → `users` `ON DELETE SET NULL`;
- `name` of 1 to 120 characters after `btrim`, `description` of at most 500, or `NULL`;
- `created_at`, `updated_at` (by `app.set_updated_at()`) and `deleted_at`: a set is soft-deleted, and
  the app role has no `DELETE` on the table;
- `question_sets_owner_idx (owner_id, updated_at DESC) WHERE deleted_at IS NULL` for the owner's list.

`app.question_set_items` holds references, not copies: PK `(set_id, question_id)`, so a set holds a
question once; `ordinal` (not negative) under `question_set_items_ordinal_key UNIQUE (set_id, ordinal)
DEFERRABLE INITIALLY IMMEDIATE` (D-13's reorder inside one transaction); `set_id` `ON DELETE CASCADE`;
`question_id` `ON DELETE RESTRICT`, with `question_set_items_question_idx (question_id)`, which serves the
purge check and copy-on-write's count of a question's other uses (T-R7.6); `added_by` `RESTRICT` and
`added_at`. The app role holds all four privileges on items. A question's soft delete removes its items under
its row lock, and a hard purge of a held question is refused. Every insert into this table takes
`LockForDraftUse` on the question first, as `test_section_questions` does. A set holds at most 500
questions (the domain's cap, not a constraint).

`00160_create_content_shares.sql` adds `app.content_shares`, one grant of a test or a set to a teacher:

- `kind` (`test` or `question_set`, `content_shares_kind_check`) and one nullable FK per kind, `test_id`
  and `question_set_id`, each `ON DELETE CASCADE`; `content_shares_one_resource`
  (`num_nonnulls(test_id, question_set_id) = 1`) and `content_shares_kind_matches`
  (`(kind = 'test') = (test_id IS NOT NULL)`) bind the kind to its column (D-72);
- `grantee_id` → `users` `ON DELETE CASCADE`, `access` (`use` or `edit`), `granted_by` → `users`
  `ON DELETE RESTRICT`, an optional `message` of 1 to 500 characters, `created_at`, `updated_at` (trigger);
- no owner column (D-73): the owner is the resource's current owner, so R5's transfer moves every grant
  without a write, and T-R7.8's transfer deletes only the grants whose grantee now owns what they name,
  each audited `share.revoked` by the Admin;
- `content_shares_test_grantee_key UNIQUE (test_id, grantee_id)` and
  `content_shares_question_set_grantee_key UNIQUE (question_set_id, grantee_id)`: each binds one kind,
  because NULLs are distinct, and each serves the owner's list and the access predicates' lookup;
- `content_shares_grantee_idx (grantee_id, created_at DESC)` for Shared with me, `listTests?include=shared`
  and a bank question's access.

The app role holds all four privileges. Stop sharing and Remove from my list delete the row and nothing
else: an assignment reaches its version through its own scope, never through a grant. A soft-deleted test
keeps its grants, which every read ignores; a set's delete removes its grants in the same statement. The access
SQL is defined once, in `shared/visibility` (`TestAccess`, `SetAccess`, `SharedTestIDs`, `QuestionAccess`,
and since R10 `WordListAccess`, `CourseAccess` and `TestVersionsAccess`): `owner` for the owner and
`scope.all`, the caller's grant level, or NULL.

`00202` and `00204` (T-R10.10) add `word_list_id` and `course_id`, each a plain `ON DELETE CASCADE` FK, and
replace the three CHECKs through the new kind, `NOT VALID` and then validated. `00203` and `00205` build
`content_shares_word_list_grantee_key` and `content_shares_course_grantee_key` concurrently, as partial
unique indexes. The Downs refuse while a grant of the kind exists. A word list or a course that is deleted
softly keeps its grants, which every read ignores. A published lesson of a shared course also lets its
grantee read (`use`) the lesson's word list and the published versions of its test.

The four new `RESTRICT` keys to `users` (`question_sets_owner_id_fkey`, `question_sets_created_by_fkey`,
`question_set_items_added_by_fkey`, `content_shares_granted_by_fkey`) report `referencedBy: owned_content`.
They have no index of their own, so deleting a user scans these small tables.

`00161_add_co_editing_provenance.sql` adds `tests.updated_by` and `questions.updated_by`, nullable,
→ `users` `ON DELETE SET NULL`, each FK added `NOT VALID` and validated in the same file, with no fill
trigger (D-74). Every R7 write of a test or a bank question sets it to the actor (a renumbering, a media
replacement and a fork included), and `409 STALE_WRITE` names that writer (`shared/provenance`). The R6
binary never names the column, so a row it updates after an R7 write keeps the R7 writer while
`updated_at` moves. After a rollback to v0.13, before R7 takes traffic again, clear what v0.13 wrote, with
the `updated_at` triggers disabled as `00060` does:

```sql
UPDATE app.tests SET updated_by = NULL WHERE updated_at >= :rolled_back_at;
UPDATE app.questions SET updated_by = NULL WHERE updated_at >= :rolled_back_at;
```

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
Since `00180` (F2) a third kind, a thread between two staff members, has its own pair of columns (§69).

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
`SECURITY INVOKER`, with `search_path` pinned and `EXECUTE` revoked from `PUBLIC`. Creating them held
`SHARE ROW EXCLUSIVE` on `class_members` and `classes` until the file committed. **`00179` (R8's contract
step, T-R8.2b) dropped both triggers and both functions** (§68); the table and its rows stay.

`quizzivy_maintenance` holds `DELETE` on the five tables and `SELECT` only on the columns D16's anonymisation
finds rows by (D-77): `message_attachments (id, uploaded_by)`, `conversations (id, kind, staff_id,
student_id)` (and `colleague_low_id, colleague_high_id` since `00180`, §69), `messages (id, conversation_id,
attachment_id)`, `conversation_reads (conversation_id, user_id)`, `messaging_ties (staff_id, student_id)`.
Anonymisation (T-R7.12) deletes the account's direct threads (and since F2 its colleague threads, T-F2.5, §69)
with their messages, pointers, files' rows and bell items, and its ties, in one transaction; class channel
posts stay. The objects of deleted file rows go at the next housekeeping run. `00168` grants it `SELECT
(owner_id)` on `question_sets`, which the owner check of anonymisation reads. `00169` replaces the two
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

`notification_preferences_event_check` admits eight events: `attempt.submitted`, `attempt.flagged`,
`assignment.closing`, `assignment.due_soon`, `result.ready`, `message.received` (`00162`, T-R7.9),
`summary.weekly` (`00170`, T-R7.13) and `practice.reminder` (`00198`, T-R10.6). Each replaces the CHECK by name, `NOT VALID` then `VALIDATE`. `00162`'s
Down deletes the saved `message.received` rows and restores R4's five; `00170`'s deletes the
`summary.weekly` rows and restores `00162`'s six; `00198`'s deletes the `practice.reminder` rows and restores
`00170`'s seven. Plan 77 gave both events to T-R7.13; `message.received`
landed with the messaging contract, which already answered six rows.

`email` governs email since R7 (T-R7.13). A missing row is the deck's default: in the app on, except
`summary.weekly`; by email on for a teacher's `attempt.flagged`, `message.received` and `summary.weekly`, off
for `attempt.submitted`, `assignment.closing` and `practice.reminder`. No email goes with
`practice.reminder`, whatever its `email` says. A student has one switch for both channels (DG-82): a
student's `email` is always stored equal to `in_app`, and a student's email is decided by `in_app`.

`00171_reset_pre_r7_notification_emails.sql` is a data step. R4's page showed only the In app switch and
saved every row with `email = false`, which no one chose. It sets `email = true` on a staff member's saved
`attempt.flagged`, `message.received`, `summary.weekly`, `assignment.due_soon` and `result.ready` rows that
hold false, keeps a row that holds true, and sets a student's `email` to their `in_app`. Its Down changes
nothing: the column was never read before R7 (O-R7.9).

Share and collaborator notices have no switch (`content.shared`, `test.published_by_collaborator`), nor have
the AI assistant's three, whose emails T-R7.23 added. Their in-app dedupe keys are
`shared:{kind}:{resource}` and `collaborator_published:{test}:{version}`. A message item is
`msg:{conversation}`, renewed per message (§34), `practice.reminder` items are keyed
`practice:{student}:{date}`, the student's own day, and `summary.weekly` items are keyed `weekly:{isoWeek}`,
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

## 68. Terms, weekly sessions and attendance (T-R8.2, T-R8.2b, DG-92, DG-93)

Four files, each a new empty table in one transaction, none `NO TRANSACTION`, so the R7 binary is
unaffected during the rolling deploy. Each sets `lock_timeout = '5s'`, because its foreign keys take
`SHARE ROW EXCLUSIVE` on `users`, `classes` or the table before it until the file commits.
`quizzivy_app` holds `SELECT`, `INSERT`, `UPDATE` and `DELETE` on all four through `00009`'s default
privileges; `quizzivy_maintenance` holds nothing on them. Each Down drops its table. A fifth,
`00179`, is R8's contract step for R7 (below).

`00175_create_terms.sql`, the centre's terms (DG-93), kept by admins under Admin › System settings
(`system.settings.write`):

```sql
CREATE TABLE app.terms (
  id         uuid PRIMARY KEY DEFAULT uuidv7(),
  name       text NOT NULL,                  -- terms_name_check: length(btrim(name)) BETWEEN 1 AND 60
  starts_on  date NOT NULL,
  ends_on    date NOT NULL,                  -- terms_ends_on_check: ends_on >= starts_on
  created_by uuid NOT NULL REFERENCES app.users(id) ON DELETE RESTRICT,
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now(),   -- terms_set_updated_at
  CONSTRAINT terms_no_overlap EXCLUDE USING gist (daterange(starts_on, ends_on, '[]') WITH &&)
);
```

Both ends are inclusive, so two terms sharing a day, a last day included, overlap. The exclusion
constraint holds the rule against two admins saving at once, and T-R8.3 answers its `23P01` as
`TERM_OVERLAPS` without a pre-check (D-84): the write runs under a savepoint, and only after a refusal
is the term it met read. A range type carries its own GiST operator class, so no extension is needed.
The constraint's index also serves `CurrentTerm(date)`.

`00176_create_class_session_series.sql`, a class's weekly session (DG-92):

```sql
CREATE TABLE app.class_session_series (
  id               uuid PRIMARY KEY DEFAULT uuidv7(),
  class_id         uuid NOT NULL REFERENCES app.classes(id) ON DELETE CASCADE,
  weekday          smallint NOT NULL,        -- _weekday_check: BETWEEN 1 AND 7, ISO (1 = Monday)
  start_time       time NOT NULL,
  duration_minutes smallint NOT NULL,        -- _duration_minutes_check: BETWEEN 15 AND 480
  room             text,                     -- _room_check: char_length BETWEEN 1 AND 60
  starts_on        date NOT NULL,
  ends_on          date,                     -- _ends_on_check: NULL or >= starts_on
                                             -- _two_years: NULL or <= starts_on + 731
  time_zone        text NOT NULL,            -- _time_zone_check: char_length BETWEEN 1 AND 64
  created_by       uuid NOT NULL REFERENCES app.users(id) ON DELETE RESTRICT,
  created_at, updated_at                     -- class_session_series_set_updated_at
  CONSTRAINT class_session_series_id_class_id_key UNIQUE (id, class_id)
);
CREATE INDEX class_session_series_class_idx ON app.class_session_series (class_id);
```

The zone is the creating teacher's (O-R8.4); its validity is checked in Go with `time.LoadLocation`,
and the column bounds only its length, as `users.time_zone` does. An open-ended series is bounded at
read time by the requested range, and the command refuses a first date more than two years ahead and
caps a term-derived end at 731 days. `UNIQUE (id, class_id)` is the target of the sessions' composite
key.

`00177_create_class_sessions.sql`, the stored sessions:

```sql
CREATE TABLE app.class_sessions (
  id               uuid PRIMARY KEY DEFAULT uuidv7(),
  class_id         uuid NOT NULL REFERENCES app.classes(id) ON DELETE CASCADE,
  series_id        uuid,
  series_date      date,                     -- class_sessions_occurrence_check: both NULL or both set
  starts_at        timestamptz NOT NULL,
  duration_minutes smallint NOT NULL,        -- 15 to 480
  room             text,                     -- 1 to 60
  note             text,                     -- 1 to 200
  cancelled_at     timestamptz,
  created_by       uuid NOT NULL REFERENCES app.users(id) ON DELETE RESTRICT,
  created_at, updated_at,                    -- class_sessions_set_updated_at
  CONSTRAINT class_sessions_series_id_class_id_fkey FOREIGN KEY (series_id, class_id)
    REFERENCES app.class_session_series (id, class_id) ON DELETE CASCADE,
  CONSTRAINT class_sessions_series_id_series_date_key UNIQUE (series_id, series_date)
);
CREATE INDEX class_sessions_class_starts_idx ON app.class_sessions (class_id, starts_at);
```

A row is one of three things: a one-off session (`series_id` and `series_date` NULL), a per-date
change to an occurrence of a series (moved, another room, a note, cancelled), or an occurrence that
has attendance. An occurrence has no row until a write needs one (D-82), and an occurrence edited back
to its series, with no attendance, keeps none. `series_date` stays the occurrence's original date when
the session moves, so `(series_id, series_date)` names the occurrence whatever `starts_at` says (D-83);
the unique key is the target of attendance's `INSERT … ON CONFLICT (series_id, series_date) DO NOTHING`
(T-R8.6) and the index the series key's cascade reads. The composite key keeps an occurrence in its
series' class; `MATCH SIMPLE` leaves a one-off, whose `series_id` is NULL, unchecked. A one-off is found
by its uuid only while `series_id IS NULL`, so an occurrence row's uuid is never a session id.

An edit of a series from a date on (T-R8.4) ends the old row the day before the change and inserts a
new one, so a series row is never rewritten over dates that have happened; a series that has not begun
is changed in place. Split and end judge a stored row by when it happens (`starts_at` in the series'
zone), not by its `series_date`: the old series keeps a row that has attendance or was moved before the
boundary, the new series starts after the latest such date, and the rows it does not keep are deleted
and counted. Ending a series refuses a last date before yesterday or after its current end, removes the
row only when the series has not begun, and refuses, with `SESSION_HAS_ATTENDANCE`, when a later
occurrence has a mark, which would otherwise meet the marks' `RESTRICT` key as a 500.

`00178_create_attendance_marks.sql`, a student's attendance at one session:

```sql
CREATE TABLE app.attendance_marks (
  session_id uuid NOT NULL REFERENCES app.class_sessions(id) ON DELETE RESTRICT,
  student_id uuid NOT NULL REFERENCES app.users(id) ON DELETE RESTRICT,
  status     text NOT NULL,                  -- attendance_marks_status_check: present | late | absent
  marked_by  uuid NOT NULL REFERENCES app.users(id) ON DELETE RESTRICT,
  marked_at  timestamptz NOT NULL,
  note       text,                           -- attendance_marks_note_check: 1 to 500, v2's per-mark note
  PRIMARY KEY (session_id, student_id)
);
CREATE INDEX attendance_marks_student_idx ON app.attendance_marks (student_id);
```

Unmarked is the absence of a row, and unmarking deletes it; `excused` is not built (O-R8.1). A save is
one statement, data-modifying CTEs feeding one `attendance.saved` audit row, written only when a status
or a note changed; an unchanged mark keeps its `marked_by` and `marked_at`, and the diff says "note
changed", never the note. The rate is one grouped query over the roster: `(present + late) ÷ (present +
late + absent)` on the class's sessions with `cancelled_at IS NULL` in the window, as a whole percent
rounded half up, `(200·attended + counted) div (2·counted)`, and null when nothing is counted. The
student index serves the rate and the `RESTRICT` key on a user's delete.

**Archived classes.** The timetable's loaders read the class's `archived_at` with every series and row:
a session that starts at or after it does not exist for any read or write (404 on a write), whether
computed or stored, and no rate counts a mark on one. Nothing is deleted, so the sessions before the
archiving keep their attendance, and restoring the class brings the later ones back. An archived class's
derived schedule is its label and its own room.

**Deleting a class** cascades to its series and its sessions, and a mark restricts it (D-85): the
delete reaches `attendance_marks_session_id_fkey` through the cascade and is refused, which
`deleteClass` answers 409 with `referencedBy: attendance` (T-R2.13's map, `classes/repositories/delete.go`).
A class with sessions but no attendance deletes, its sessions with it. On PostgreSQL 18 a `RESTRICT` key
refuses as `23001 restrict_violation`, not `23503`; `db.ForeignKeyViolation` maps both. Plan 78's
"fails with 23503" is read as this; `constraints_test.go` asserts 23001.
**Deleting a user** is refused by `attendance_marks_student_id_fkey` and `attendance_marks_marked_by_fkey`
as `attendance`, and by `terms_created_by_fkey`, `class_session_series_created_by_fkey` and
`class_sessions_created_by_fkey` as `owned_content` (`identity/repositories/delete.go`).

`00179_drop_messaging_ties_fill_triggers.sql` is the contract step D-78 promised and plan 78 left out
(the hosting session's decision, 2026-11-23). It drops `00167`'s two deferred fill triggers,
`class_members_fill_messaging_ties` and `classes_fill_messaging_ties`, and then their functions, under
`lock_timeout = '5s'`, with no `IF EXISTS`. The binary that serves while it runs, v0.14.1, writes every
tie itself in the transaction that enrols a student or changes a class's teacher (`shared/ties`:
`Enrolled` from the join with a code, `addClassMember`, `createUser`, `createStudent` and the user
import; `Reassigned` from the change of teacher and the transfer of ownership), and those are the only
writes of `class_members` and `classes.teacher_id`, so no tie goes missing. A transaction still open
when the file runs holds its lock on `class_members` or `classes`, so `DROP TRIGGER` waits for it and its
deferred trigger fires at its commit as before. `app.messaging_ties` and its rows stay; F2
([`77g-f2-messaging.md`](Plan-77g-F2-Messaging)) decides the table. The Down recreates both functions and both triggers as
`00167` made them (`SECURITY INVOKER`, `search_path` pinned, `EXECUTE` revoked from `PUBLIC`,
`DEFERRABLE INITIALLY DEFERRED`, the `teacher_id` guard) with the bodies `00169` gave them, so
`00169`'s own Down still finds what it replaces. The dev seeds that add members (`01`, `03`, `08`,
`09`) now write the tie with the membership, and `99-assert` refuses a member not tied to their class's
teacher. `TestTheTieTriggerDropKeepsTheTiesAndRollsBack` walks the file up, down and up over a stored
tie.

## 69. Colleague threads (T-F2.2, D-86)

`00180_colleague_conversations.sql` gives `app.conversations` (§63) a third kind, a direct thread
between two staff members ([`docs/plan/77g-f2-messaging.md`](Plan-77g-F2-Messaging), spec §8 Messages):

```sql
ALTER TABLE app.conversations DROP CONSTRAINT conversations_kind_check;
ALTER TABLE app.conversations
  ADD CONSTRAINT conversations_kind_check CHECK (kind IN ('class', 'direct', 'colleague')) NOT VALID;
ALTER TABLE app.conversations VALIDATE CONSTRAINT conversations_kind_check;

ALTER TABLE app.conversations
  ADD COLUMN colleague_low_id  uuid REFERENCES app.users(id) ON DELETE RESTRICT,
  ADD COLUMN colleague_high_id uuid REFERENCES app.users(id) ON DELETE RESTRICT;

-- both NOT VALID, then validated
CONSTRAINT conversations_colleague_shape CHECK (
  kind <> 'colleague' OR (class_id IS NULL AND staff_id IS NULL AND student_id IS NULL
    AND colleague_low_id IS NOT NULL AND colleague_high_id IS NOT NULL
    AND colleague_low_id < colleague_high_id))
CONSTRAINT conversations_colleague_columns CHECK (
  kind = 'colleague' OR (colleague_low_id IS NULL AND colleague_high_id IS NULL))

CREATE UNIQUE INDEX conversations_colleague_key ON app.conversations (colleague_low_id, colleague_high_id)
  WHERE kind = 'colleague';
CREATE INDEX conversations_colleague_low_idx  ON app.conversations (colleague_low_id,  last_message_at DESC)
  WHERE kind = 'colleague';
CREATE INDEX conversations_colleague_high_idx ON app.conversations (colleague_high_id, last_message_at DESC)
  WHERE kind = 'colleague';

GRANT SELECT (colleague_low_id, colleague_high_id) ON app.conversations TO quizzivy_maintenance;
```

- **The pair.** A colleague thread names its two staff accounts and nothing else, the smaller uuid
  in `colleague_low_id`. The order is what makes one thread per pair whoever writes first:
  `conversations_colleague_key` is the target of the first post's `INSERT … ON CONFLICT DO
  NOTHING` (T-F2.4), as `conversations_direct_key` is for a staff member's thread with a student,
  and the order check also keeps the two apart, so no separate "differ" check is needed. A class
  channel or a direct thread names no colleague (`conversations_colleague_columns`). The pair has
  columns of its own because `staff_id` and `student_id` are read as "the staff side" and "the
  student side" by the student's list, unread counts, notices, anonymisation and the export: two
  staff members there would be wrong in each of them. A members table would allow groups, which F2
  does not build (plan 77g, Q7).
- **The checks** are added `NOT VALID` and validated in the same file, as `00174` does: every
  existing row is a class or a direct thread with both columns NULL, so the validation finds
  nothing. The kind check is dropped and re-added under the same name, also `NOT VALID` then
  validated. `lock_timeout` is 5 s in the Up and the Down; the file is one transaction, so the
  `ACCESS EXCLUSIVE` its `ALTER`s take is held to its commit, and the table holds one row per
  thread, so that is brief. The three indexes are built in place, not `CONCURRENTLY`. The two keys
  lock `app.users` while the file runs.
- **The rolling deploy.** A v0.15.0 pod inserts a direct thread or a channel naming neither new
  column, so both are NULL and every check passes; its `ON CONFLICT` targets infer `00164`'s
  partial indexes as before (`TestAThreadWrittenTheV0150WayStillLands`). Its thread lists, threads
  and unread counts filter on `kind`, so a colleague row, which only the F2 binary writes, does not
  reach them, and its email check finds no reader for one. Two v0.15.0 reads take any kind, and the
  F2 binary answers both: the data export writes a colleague row as kind `colleague` with its pair
  in `colleague_a_id` and `colleague_b_id`, two columns appended after `last_message_at` so R7's
  columns keep their positions (T-F2.5; an export a v0.15.0 pod runs while one exists lists it with
  no participants), and the attachment download decides by the thread's kind, where a colleague
  thread's file had reached the channel check and answered 500 (T-F2.4).
- **The keys** are `RESTRICT`, as `staff_id` and `student_id` are. `deleteUser` answers 409
  `referencedBy: messages` for `conversations_colleague_low_id_fkey` and
  `conversations_colleague_high_id_fkey` (T-R2.13's map in `identity/repositories/delete.go`;
  `TestARefusedDeletionNamesTheColleagueThreadAUserHolds`). D16's anonymisation removes a disabled
  account's colleague threads, matching either column, with their messages, reads, attachment rows
  and both members' `msg:{conversation}` bell items, in the transaction that removes its direct
  threads; the objects go at the next housekeeping run (T-F2.5). A teacher who owns content is
  still skipped.
- **The grants.** `quizzivy_app` reads and inserts the pair through its table-wide grants and still
  updates `last_message_at` alone (§63), so a pair is never rewritten. `quizzivy_maintenance` reads
  the pair, for anonymisation, beside `id, kind, staff_id, student_id`; it writes neither column.
  `privileges_test.go` pins both (`TestTheColleagueColumnsHoldWhatT_F2_2Grants`).
- **The Down** refuses while a colleague conversation exists (D-86); otherwise it revokes the
  grant, drops the three indexes, the two checks and the two columns, and restores the two-kind
  check. goose up, down and up runs in CI, and
  `TestTheColleagueConversationsFileAppliesOverThreadsAndRollsBack` pins the refusal and that the
  schema after the Down is exactly `00179`'s. The `REVOKE` cannot be bitten, since dropping the
  columns drops their grants; it mirrors the Up, as `00174`'s does.
- **The ties** (`app.messaging_ties`, §63) are unchanged: R8's `00179` dropped `00167`'s fill
  triggers, so `shared/ties` alone writes a tie (`TestTheModuleAloneTiesAnEnrolledStudent`), and
  F2's staff rule stops reading them (T-F2.3) while "Former student" and "Former teacher" still do.

## 70. Gradebook category and weight (T-R9.1, D-87)

`00181_add_assignments_gradebook_fields.sql` adds how an assignment counts in R9's gradebook
([`docs/plan/79-r9.md`](Plan-79-R9), spec §7, §8 and §13.3, DG-93):

```sql
SET LOCAL lock_timeout = '5s';

ALTER TABLE app.assignments
  ADD COLUMN gradebook_category text NOT NULL DEFAULT 'test',
  ADD COLUMN gradebook_weight smallint NOT NULL DEFAULT 10;
ALTER TABLE app.assignments
  ADD CONSTRAINT assignments_gradebook_category_check
    CHECK (gradebook_category IN ('test', 'homework')) NOT VALID,
  ADD CONSTRAINT assignments_gradebook_weight_check
    CHECK (gradebook_weight BETWEEN 0 AND 100) NOT VALID;
ALTER TABLE app.assignments VALIDATE CONSTRAINT assignments_gradebook_category_check;
ALTER TABLE app.assignments VALIDATE CONSTRAINT assignments_gradebook_weight_check;
```

- **The weight is the source of truth** (D-87). The gradebook's header ("tests 60%, homework 40%")
  is each category's share of the term's total weight, computed on read from the columns it shows.
  A weight of 0 keeps the column in the gradebook and out of the Final.
- **Constant defaults, no fill trigger.** PostgreSQL 18 stores a constant default as metadata, so
  no row is rewritten and every assignment made before R9 reads "test, weight 10": equal weights,
  so the Final starts as the plain average of the graded cells. The v0.15.x binary's insert names
  neither column and writes the defaults during the rolling deploy. The API's update writes
  `coalesce` of the request's value and the stored one, so a client that names no `gradebook` (a
  v0.15.x tab) keeps the stored values, and duplicating an assignment copies both.
- **The checks** are added `NOT VALID` and validated in the same file, as `00174` does: every row
  holds the defaults, so the validation finds nothing. `lock_timeout` is 5 s in the Up and the
  Down, so a lock the file cannot get fails it at once rather than queueing writers behind the
  `ACCESS EXCLUSIVE` its `ALTER`s take. The file adds no index.
- **R5's data export** lists both columns in `assignments.csv`, in its explicit column list, with
  their descriptions in `README.txt`.
- **The Down** drops both columns and refuses nothing: the v0.15.x binary never reads them, and a
  weight lost is a teacher's setting, not a student's result.

**R9's reads add no table.** The `gradebook` module (the gradebook, its export, Reports and the
student's Grades) reads the attempts and their answers, the assignments with their classes and
per-student overrides, classes, members and users, the frozen version questions, `terms`,
`class_sessions` and `attendance_marks` (§68), and `user_activity_days` (§50), and writes
nothing. Its one
counted-attempt rule is SQL: per student and assignment, the attempt with the highest
`score_earned / score_total` among those with `graded_at` set and status not `voided`; it never
orders by `attempt_answers.final_score`, a virtual column (§10). No index was added for these
reads when the release's read models merged. T-R9.11 measures them on the volume seed
(`seed/volume/volume.sql`); any index it finds needed goes in its own `-- +goose NO TRANSACTION`
file with `CREATE INDEX CONCURRENTLY`, recorded here and in the table above.

## 71. Previews of pictures sent in messages (DG-234, D-88)

`00182_message_attachment_previews.sql` records the preview the server makes of a PNG or JPEG
sent in a message (Quizzivy/web#222, spec §8, §13.3 and §15):

```sql
SET LOCAL lock_timeout = '5s';

ALTER TABLE app.message_attachments
  ADD COLUMN preview_key text,
  ADD COLUMN preview_width smallint,
  ADD COLUMN preview_height smallint,
  ADD COLUMN preview_tried boolean NOT NULL DEFAULT false;
ALTER TABLE app.message_attachments
  ADD CONSTRAINT message_attachments_preview_key_key UNIQUE (preview_key),
  ADD CONSTRAINT message_attachments_preview_check CHECK (
    (preview_key IS NULL) = (preview_width IS NULL)
    AND (preview_key IS NULL) = (preview_height IS NULL)
    AND (preview_key IS NULL OR preview_tried)
    AND preview_width BETWEEN 1 AND 640
    AND preview_height BETWEEN 1 AND 640) NOT VALID;
ALTER TABLE app.message_attachments VALIDATE CONSTRAINT message_attachments_preview_check;

GRANT UPDATE (preview_key, preview_width, preview_height, preview_tried) ON app.message_attachments TO quizzivy_app;
```

- **The preview** is a JPEG of the whole picture, never cropped, at most 640 pixels on its long
  side and never enlarged, turned upright by its EXIF orientation, laid on white where it is
  transparent and encoded afresh with nothing but its pixels (`imagesafe.Fit`, under the server's
  one decode gate and its 48 MB decode budget). It is stored at `messages/{id}-preview.jpg`, beside
  the file.
- **`preview_tried`** is set once the server has tried. The upload tries since this file; the daily
  housekeeping's `message_attachment_previews` step tries, a batch at a time, every PNG or JPEG
  that is not tried yet, oldest first, which covers the pictures sent before v0.16.5 and those the
  v0.16.4 binary inserts during the rolling deploy. A picture that does not decode within the
  limits, or whose object is gone, is settled tried with no preview, and the thread shows it as
  the chip. A store failure stops the step and leaves the picture for the next run. A file that is
  not a picture is never tried.
- **Written once.** The backfill's update names `NOT preview_tried`, so two runs never both write;
  a preview whose row was removed meanwhile, or that lost the race, is deleted again. The app role
  may still not rewrite a file (R7, `00163`): it is granted `UPDATE` on these four columns alone,
  which `privileges_test.go` pins.
- **Objects.** The unsent sweep removes a preview with its file; the sweep of objects no row names
  keeps an object a row names as `storage_key` or as `preview_key`.
- **No row is rewritten.** The NULL columns and the constant default are metadata on PostgreSQL 18;
  the check is added `NOT VALID` and validated in the same file, where every row passes.
- **The Down** revokes the grant and drops the constraints and columns; it refuses nothing, since
  the v0.16.4 binary never reads them. The preview objects stay until the object sweep removes
  them as named by no row.

## 72. Vocabulary and flashcards (T-R10.1, D-89)

Five new tables, each in its own file (`00183` to `00187`), hold R10's word lists, their words, the
classes that practise them and what each student knows. All are empty when created, so their indexes
are inline; each file sets `lock_timeout` to 5 s because its foreign keys lock a populated table.

```sql
CREATE TABLE app.word_lists (                    -- 00183
  id          uuid PRIMARY KEY DEFAULT uuidv7(),
  owner_id    uuid NOT NULL REFERENCES app.users(id) ON DELETE RESTRICT,
  name        text NOT NULL,                     -- word_lists_name_check: 1 to 120, not blank
  level       text,                              -- word_lists_level_check: pre_a1 | a1 | a2 | b1 | b2 | c1 | c2
  description text,                              -- at most 500
  created_by  uuid NOT NULL REFERENCES app.users(id) ON DELETE RESTRICT,
  updated_by  uuid REFERENCES app.users(id) ON DELETE SET NULL,
  created_at, updated_at, deleted_at
);
CREATE INDEX word_lists_owner_idx ON app.word_lists (owner_id, updated_at DESC) WHERE deleted_at IS NULL;

CREATE TABLE app.words (                         -- 00184
  id               uuid PRIMARY KEY DEFAULT uuidv7(),
  list_id          uuid NOT NULL REFERENCES app.word_lists(id) ON DELETE CASCADE,
  ordinal          integer NOT NULL,             -- words_list_ordinal_key, deferrable [D-13]
  term             text NOT NULL,                -- 1 to 120, not blank
  part_of_speech   text,                         -- noun | verb | adjective | adverb | phrasal_verb
  meaning          text,                         -- at most 300
  example          text,                         -- at most 500
  audio_asset_id   uuid,
  audio_asset_kind app.media_kind,               -- words_audio_pair, words_audio_is_audio [D-05]
  created_at, updated_at,
  CONSTRAINT words_audio_fkey FOREIGN KEY (audio_asset_id, audio_asset_kind)
    REFERENCES app.media_assets (id, kind) ON DELETE RESTRICT
);
CREATE UNIQUE INDEX words_list_term_key ON app.words (list_id, lower(term));
CREATE INDEX words_audio_idx ON app.words (audio_asset_id) WHERE audio_asset_id IS NOT NULL;

CREATE TABLE app.flashcard_assignments (         -- 00185
  id                uuid PRIMARY KEY DEFAULT uuidv7(),
  word_list_id      uuid NOT NULL REFERENCES app.word_lists(id) ON DELETE RESTRICT,
  class_id          uuid NOT NULL REFERENCES app.classes(id) ON DELETE CASCADE,
  new_words_per_day smallint NOT NULL DEFAULT 10,      -- 5 | 10 | 15 | 20
  daily_reminder    boolean NOT NULL DEFAULT true,
  assigned_by       uuid NOT NULL REFERENCES app.users(id) ON DELETE RESTRICT,
  assigned_at       timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT flashcard_assignments_list_class_key UNIQUE (word_list_id, class_id)
);
CREATE INDEX flashcard_assignments_class_idx ON app.flashcard_assignments (class_id);

CREATE TABLE app.word_reviews (                  -- 00186
  student_id        uuid NOT NULL REFERENCES app.users(id) ON DELETE CASCADE,
  word_id           uuid NOT NULL REFERENCES app.words(id) ON DELETE CASCADE,
  ease              numeric(3,2) NOT NULL,       -- 1.30 to 3.00
  interval_days     smallint NOT NULL,           -- 0 to 365
  repetitions       integer NOT NULL,            -- 0 or more
  lapses            integer NOT NULL,            -- 0 or more
  due_at            timestamptz NOT NULL,
  last_grade        smallint,                    -- 1 Again, 2 Hard, 3 Good, 4 Easy
  last_review_id    uuid NOT NULL,
  first_reviewed_at timestamptz NOT NULL,
  last_reviewed_at  timestamptz NOT NULL,
  PRIMARY KEY (student_id, word_id)
);
CREATE INDEX word_reviews_due_idx ON app.word_reviews (student_id, due_at);
CREATE INDEX word_reviews_word_idx ON app.word_reviews (word_id);

CREATE TABLE app.practice_days (                 -- 00187
  student_id uuid NOT NULL REFERENCES app.users(id) ON DELETE CASCADE,
  day        date NOT NULL,
  reviews    integer NOT NULL,                   -- 1 or more
  PRIMARY KEY (student_id, day)
);
```

- **A word is one term of its list**, whatever its case; two lists may hold the same term. Its
  recording can only be audio, which the composite key holds in the schema: a picture is refused, and
  so is a video (§73).
- **A review state, not a log** (D-89). `last_review_id` is the client's id for the review that wrote
  the state, so a retried review is recognised and not applied twice. A row exists only once the word
  has been reviewed.
- **`day` is the student's own calendar day**, in the time zone of their profile. The app role may not
  delete a row: nothing takes a practised day back.
- **Two indexes serve a word's delete**: `words_audio_idx` is the check an asset's delete makes, and
  `word_reviews_word_idx` is the cascade from a word and the list's stats over its students.
- **Deleting a class** takes its flashcard assignments and leaves what its students learned, which
  names no class. **Deleting a word** takes its review state and no practised day. **Deleting a
  student** takes both. A list a class has cannot be purged.
- **Deleting a user** who owns or made a list is refused by `word_lists_owner_id_fkey` or
  `word_lists_created_by_fkey` (409, `referencedBy: owned_content`), and one who assigned flashcards by
  `flashcard_assignments_assigned_by_fkey` (`assignments`).
- **Privileges.** `quizzivy_app` holds `SELECT`, `INSERT`, `UPDATE` and `DELETE` on the first four and
  no `DELETE` on `practice_days`. `quizzivy_maintenance` holds `SELECT (owner_id)` on
  `word_lists` since `00200` (T-R10.8a), and nothing on the others.
- **The Downs** drop the tables, rows included, and refuse nothing.

## 73. Video as a media kind (T-R10.2, D-90)

`00188` adds `video` to `app.media_kind`, and `00189` says what such an asset may be. A video is for a
lesson (T-R10.3) and nothing else.

| Kind | Types | Size | Duration |
|---|---|---|---|
| `audio` | `audio/mpeg`, `audio/mp4`, `audio/aac` | 95 MiB since `00207` (T-V11.8), 50 MiB before | required, 45 minutes since `00207`, 5 minutes before |
| `image` | `image/png`, `image/jpeg`, `image/webp` | 10 MiB | none |
| `video` | `video/mp4` | 95 MiB (99,614,720 bytes) | required, 30 minutes |

- **95 MiB** with its multipart framing stays under the 100 MB request body Cloudflare lets through.
  The contract publishes the limits in `x-media-limits`, and a test holds the server to them.
- **One check per rule, written by kind.** `media_assets_duration_by_kind` replaces the two that spoke
  of audio alone; the type, kind and size checks keep their names.
- **No paper holds a video.** `questions_media_not_video`, `question_media_references_not_video`,
  `group_stimulus_assets_not_video`, `tvq_media_not_video`, `tvq_media_references_not_video` and
  `tvga_not_video` refuse it. The group recordings (`00037`, `00039`) and a word's recording (§72)
  already held audio alone.
- **What makes a file a video** is its content: an MP4 with a picture track. An MP4 of sound alone
  stays audio, whatever its name or brand.
- **The Downs** refuse while a video exists, and `00188`'s leaves the enum value behind (D-90).

## 74. Courses (T-R10.3, D-91 to D-93)

Five new tables (`00190` to `00194`) and a link on `assignments` (`00195`, `00196`).

```sql
CREATE TABLE app.courses (                       -- 00190
  id, owner_id, created_by   uuid,               -- users, RESTRICT
  title, level, description  text,               -- 1-160; one CEFR level or NULL; up to 500
  status                     text,               -- draft | published
  updated_by, created_at, updated_at, deleted_at
);
CREATE TABLE app.course_units (                  -- 00191
  id, course_id              uuid,               -- CASCADE
  ordinal                    smallint,           -- UNIQUE (course_id, ordinal) DEFERRABLE
  title, release_rule        text,               -- open | after_previous | on_date
  release_on                 date                -- set exactly when on_date
);
CREATE TABLE app.course_lessons (                -- 00192
  id, unit_id                uuid,               -- CASCADE
  ordinal                    smallint,           -- UNIQUE (unit_id, ordinal) DEFERRABLE
  kind, title, status        text,
  published_at               timestamptz,        -- set exactly while published
  minutes                    smallint,           -- 1-240
  body                       jsonb,              -- semantic_v1
  media_asset_id, media_asset_kind, word_list_id, test_id   -- RESTRICT
);
CREATE TABLE app.course_classes (                -- 00193
  course_id, class_id        uuid,               -- PK; RESTRICT, CASCADE
  starts_on date, pace text, assigned_by uuid, assigned_at timestamptz,
  started_units              integer             -- 00201
);
CREATE TABLE app.lesson_progress (               -- 00194
  lesson_id, student_id      uuid,               -- PK; both CASCADE
  completed_at               timestamptz
);
```

| Lesson kind | Holds | May also hold |
|---|---|---|
| `reading` | `body` | |
| `video` | a `video` asset | `body`, its notes |
| `listening` | an `audio` asset | `body`, its notes |
| `flashcards` | `word_list_id` | |
| `test` | `test_id` | |

- **A draft may lack what its kind holds; a published lesson may not.** No lesson holds another
  kind's thing. Both are checks, so a half-built lesson never reaches a student.
- **The start day and the pace belong to the class**, so two classes take one course at their own
  times. `started_units` (`00201`, T-R10.8b) counts the units the two had let through when either last
  changed. It never falls, so a start day moved later closes no unit the class had reached.
- **A lesson names no removed file.** `course_lessons_media_binding_guard` is `00113`'s guard, as on every
  table that names a file. `00197` gives a word's recording (§72) the same, which `00184` had left out.
- **The files a body shows are rows**, `course_lesson_media_references (lesson_id, media_asset_id,
  media_asset_kind)` (`00199`, T-R10.7), written with the body, as `question_media_references` is for a
  question. They go with their lesson, and a file they name stays. The delete check, the sweep, the
  library and a student's reach read these rows and not the JSON.
- **Deleting a class** takes its courses and leaves what its students finished. **Deleting a lesson**
  takes its progress and keeps the assignment that delivered it, closed and without the link
  (T-R10.8b). **Giving a test lesson another test** does the same to its assignment, and writes
  `lesson_progress` for each student who had handed the old one in: the one case where a test lesson has
  such a row. A course a class
  has cannot be purged, nor can a file, a list or a test that a lesson uses.
- **Deleting a user** who owns or made a course is refused by `courses_owner_id_fkey` or
  `courses_created_by_fkey` (409, `referencedBy: owned_content`), and one who gave a class a course by
  `course_classes_assigned_by_fkey` (`assignments`).
- **Privileges.** `quizzivy_app` holds `SELECT`, `INSERT`, `UPDATE` and `DELETE` on the first four, and
  `SELECT` and `INSERT` on `lesson_progress`. `quizzivy_maintenance` holds `SELECT
  (owner_id)` on `courses` and `word_lists` since `00200` (T-R10.8a), for the owner check of
  anonymisation, and nothing else of either.
- **The Downs** drop the tables and the column, and refuse nothing.

## 75. Notices of v1.1 (T-V11.4, T-V11.5, T-V11.14)

`00206`, `00208` and `00209`. What each kind says and when is in spec §15; this is what the database holds for it.

- **Three more switches** (`00206`). `assignment.opened` takes over from `assignment.due_soon` the notices
  of a test that opened, moved or got more time, so a saved `assignment.due_soon` is copied to it: somebody
  who turned that off had asked not to be told of either. A missing row is still the default.
- **`class_session_notices`** (`00208`) is what a class was told about its sessions:

```sql
CREATE TABLE app.class_session_notices (
  id         uuid PRIMARY KEY DEFAULT uuidv7(),
  class_id   uuid NOT NULL REFERENCES app.classes(id) ON DELETE CASCADE,
  opened_at  timestamptz NOT NULL,
  entries    jsonb NOT NULL CHECK (jsonb_typeof(entries) = 'array'),
  authors    uuid[] NOT NULL CHECK (cardinality(authors) > 0),
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);
```

  The first change told opens a row and those of the next ten minutes join it, each in the transaction of
  the change and under the class row's lock, so a class never has two open. The email is queued when the row
  opens and reads it when it is sent; the class's next notice deletes the old ones. `authors` has no foreign
  key, as an array cannot, and its reader joins `users` for the names.
- **`email_outbox.held_by = 'digest'`** (`00209`) marks a student's notification email past the third of one
  of their own days. Such a row is never sent on its own: the next morning's email lists it and closes it.
  The caps' `day` and `month` keep their meaning (§49).
- **The Downs** delete the rows of the three switches, drop the table and free the held rows, and refuse
  nothing.

## 76. Answers that arrived late (T-V11.2)

`00210`. When an answer is late and what becomes of it is in spec §9 and §15; this is what the database
holds.

```sql
CREATE TABLE app.attempt_late_answers (
  attempt_id       uuid NOT NULL REFERENCES app.attempts(id) ON DELETE CASCADE,
  question_id      uuid NOT NULL REFERENCES app.test_version_questions(id) ON DELETE RESTRICT,
  payload          jsonb NOT NULL CHECK (jsonb_typeof(payload) = 'object'),
  typed_at         timestamptz,
  received_at      timestamptz NOT NULL,
  last_heard_at    timestamptz NOT NULL,
  result_released  boolean NOT NULL,
  accepted_at      timestamptz,
  accepted_by      uuid REFERENCES app.users(id) ON DELETE SET NULL,
  replaced_payload jsonb CHECK (jsonb_typeof(replaced_payload) = 'object'),
  PRIMARY KEY (attempt_id, question_id),
  CONSTRAINT attempt_late_answers_accepted
    CHECK (accepted_at IS NOT NULL OR (accepted_by IS NULL AND replaced_payload IS NULL))
);
```

- **A table of its own, not a column of `attempt_answers`.** Every mark, count and queue reads
  `attempt_answers`, and none of them reads this one, so a late answer cannot change a mark by a query that
  forgot to leave it out. Accepting copies `payload` into `attempt_answers` and keeps what stood there in
  `replaced_payload`, which is null when the question had been left blank.
- **Whose clock.** `received_at`, `last_heard_at` and `result_released` are the server's own. `typed_at` is the
  device's word: nothing checks it, and no query decides anything by it except to leave out an answer that
  the device itself says was typed after the deadline.
- **The first arrival stands.** The insert does nothing on a conflict, so a tab that sends again, or a second
  tab with an older draft, changes no row.
- **Which answer a mark is for** (Quizzivy/api#209). An answer has no version column: it is version 1 as the
  paper closed, and 2 once a row here has `accepted_at`, which nothing takes back. Accepting and marking
  both lock the attempt first, so a mark reads the version that stands when it is written.
- **Privileges.** `quizzivy_app` has no `DELETE`: a row goes only with its attempt. `quizzivy_maintenance`
  reads `attempt_id, question_id, payload` and updates `payload` and `replaced_payload`, for the retention
  sweep, which writes the marker of D-61 into the first and empties the second.
- **The Down** drops the table and what it holds.

_Part 4 of 4 of [20 — Data Model](Plan-20-Data-Model) · [Previous](Plan-20-Data-Model-Part-3)_


---
<sub>Generated from [`docs/plan/20-data-model.md`](https://github.com/Quizzivy/docs/blob/develop/docs/plan/20-data-model.md) in Quizzivy/docs. Edit that file in its repository; changes made on this page are overwritten.</sub>
<!-- generated by scripts/wiki/build.py; edit the source file in the repository -->
