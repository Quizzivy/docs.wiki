_Part 3 of 4 of [20 — Data Model](Plan-20-Data-Model) · [Previous](Plan-20-Data-Model-Part-2) · [Next](Plan-20-Data-Model-Part-4)_

## 40. Composed text (F-37)

`00103_compose_text_nfc.sql` changes data and no schema. Be Vietnam Pro draws the precomposed
Vietnamese letters, so text a person typed in a decomposed form (Unikey's "Unicode tổ hợp", a file
name from a Mac, a paste from a PDF) fell back to another font in a title or a name. From this
release the server composes the text it stores (spec §12), and this file brings the rows written
before to the same form.

**What it rewrites.** Each plain column below is set to `normalize(col, NFC)` where it
`IS NOT NFC NORMALIZED`, one `UPDATE` per column from a single list in a `DO` block:
`tests` (`title`, `description`), `test_sections` (`title`, `instructions`), `questions`
(`sample_answer`, `transcript`, `media_alt`, `tags`, and `prompt` and `explanation` only where
`prompt_content` / `explanation_content` is null), `question_options.text` where `content` is null,
`question_blank_answers.answer`, `question_groups.title`, `group_stimuli.title`,
`group_recordings.transcript`, `classes` (`name`, `description`), `users` (`full_name`,
`display_name`), `media_assets` (`display_name`, `original_filename`), `word_imports.title`,
`word_import_sources.filename`, `assignments.student_note`, `assignment_student_overrides.reason`
and `attempts` (`teacher_note`, `void_reason`). A tag array is composed element by element, a
repeat that composing makes of two spellings is dropped, and the order of first appearance is kept.
A value is left as it is when composing would take it past the `CHECK` that bounds its column
(`tests.title` 200, `classes.name` 120, `attempts.teacher_note` 2000 and the rest of the list), which
only a few scripts can do (U+0958 grows to two characters): no row can stop the deploy.

**What it leaves, and why.** The published versions (`test_version_*`, `test_versions.change_note`)
are frozen. `attempt_answers` is a student's saved work, and the server composes new saves.
`attempt_events` and `audit_log` are append-only. Every prose document (`prompt_content`,
`explanation_content`, `question_options.content`, `question_groups.instructions`,
`group_stimuli.content`) and the plain text kept beside one are left together: a write checks that
the text equals the document's projection, SQL cannot derive that projection, and composing the two
apart breaks the equality where a combining mark opens a text node. The next save of such a row
composes the pair, and the web composes it where it draws. Emails, passwords, tokens, join codes, ids,
keys, kinds, statuses and URLs are never composed.

**The accepted answers.** `UNIQUE (blank_id, answer)` would refuse composing a decomposed answer
whose composed twin exists, so the file first deletes, per blank and per composed form, every row but
one, preferring the row that is already composed. The grader folds the two spellings into one
(`normalise` composes both sides), so the answer the deleted row gave is still accepted. The write
path de-duplicates the same way.

**`updated_at`.** `app.set_updated_at()` sets `updated_at := now()` on every `UPDATE`, unconditionally.
`tests.updated_at` is the token an open editor sends back with its autosave (a moved one is a 409),
the lists sort on it, and `word_imports.updated_at` is the clock idle retention reads. So for each of the eight
tables that has such a trigger (`tests`, `questions`, `question_groups`, `classes`, `assignments`,
`assignment_student_overrides`, `users`, `word_imports`) the file runs `ALTER TABLE … DISABLE TRIGGER
<name>` before the rewrite and `ENABLE TRIGGER <name>` after it, in the same transaction. It names the
trigger: never `ALL`, never `session_replication_role`. The other tables the file touches have no such
trigger.

**Lock and duration.** One transaction, no batching, no table rewrite, no index build. `DISABLE
TRIGGER` takes `SHARE ROW EXCLUSIVE` on its table until the transaction commits: a write to one of
those eight tables (the autosave of a test, a profile edit) waits, and a read does not. The
`UPDATE`s take `ROW EXCLUSIVE` and block no reader and no writer of another row. Production holds tens
of questions and a handful of accounts (T-R4.15), so the transaction lasts milliseconds to seconds.
`SET LOCAL lock_timeout = '5s'` makes it fail instead of wait: a transaction that holds a conflicting
lock for longer than five seconds makes the migration fail at its first `ALTER TABLE`, rather than queue
every writer behind it. A failure rolls the whole transaction back, the disabled triggers included
(`DISABLE TRIGGER` is transactional), so nothing is left half done or disabled, and the deploy is
retried; the file is idempotent, so a retry, or a second run after the old binary has written
decomposed text, changes only the rows that are not composed.

**The deploy log.** The `DO` block raises `NOTICE`s: how many decomposed duplicate accepted answers
were folded, the rows per column that the `CHECK` guard left (with the table and column, nonzero
counts only), or that every listed column is composed. `TestTheComposeMigration*` captures them
through pgx's `OnNotice`.

**Down.** A no-op with a comment, a deliberate deviation (D-38). The file is data only and
forward-safe.
## 41. When and where a class meets (T-R4.18)

`00104_add_classes_schedule_room.sql` adds two nullable columns. Down drops the two constraints,
then the two columns. The number follows 00102 because 00103 is reserved for F-37, and the order
of merging is the rule: F-37 (00103) merges before T-R4.18 (00104). If the order ever inverts, the
second pull request renumbers its migration before it merges. goose refuses a database that has
applied 00104 when 00103 is missing ("found 1 missing migrations"), and a deploy never passes
`-allow-missing` to get past it.

```sql
ALTER TABLE app.classes
  ADD COLUMN schedule_label text
    CONSTRAINT classes_schedule_label_check
    CHECK (char_length(schedule_label) BETWEEN 1 AND 120),
  ADD COLUMN room text
    CONSTRAINT classes_room_check
    CHECK (char_length(room) BETWEEN 1 AND 60);
```

The commands trim both and store NULL for a value that is blank once trimmed, so a check never
meets an empty string. The checks scan `classes` once while the columns are added; a nullable column
with no default rewrites nothing. Both columns are read by the teacher's class reads, by the class a
student joins and by the student's own classes; neither reaches an index, a log or an audit row.
Since R8 (T-R8.7, §68) the API derives a class's `schedule` and `room` from its active weekly series:
`schedule_label` is the schedule's `label` beside the slots, and the column `room` is the class's own
room (`ownRoom` on the teacher's reads); the derived `room` is it when set, else the one room every
active series shares, else NULL.

The class average (`Class.averageScore`) is derived, not stored. It reads the best graded attempt of
each live member on each assignment that targets the class, through
`attempts_student_started_idx (student_id, started_at DESC)`, `assignment_classes_class_idx` and
`attempt_answers_pending_idx`; on 25 classes with 3,000 attempts each (75,000 attempts) the plan is an
index scan of `attempts` with no sequential scan and takes 173 ms for the page and 6.8 ms for one class,
so no index was added.

## 42. The legacy role goes (T-R4.49, T-R3.1)

The contract half of §30 (D-25). `00105_drop_users_legacy_role.sql` takes the legacy role out
once nothing older than v0.8.0 can still be serving. v0.8.0 and the previous binary, v0.9.0,
never name `users.role`, insert `role_id` themselves, derive what they need from
`student_like_roles`, and accept a token with or without a `role` claim.

One transaction, `SET LOCAL lock_timeout = '5s'`, in this order:

1. `VALIDATE CONSTRAINT users_role_id_not_null` under SHARE UPDATE EXCLUSIVE, so reads and writes
   continue. A row without a role stops the migration here with `23502`, before anything is
   dropped. The constraint has refused every new and updated row since 00056, so a row inserted
   meanwhile cannot make the validation fail.
2. `DROP TRIGGER users_sync_legacy_role` and its function. The trigger goes first: its
   `UPDATE OF role` list depends on the column, and dropping the column first fails.
3. `DROP INDEX users_role_active_idx`, `DROP COLUMN role`, `DROP TYPE app.user_role`. There is no
   `IF EXISTS` anywhere, so a wrong name fails the migration rather than leaving an object.

Steps 2 and 3 hold ACCESS EXCLUSIVE on `app.users` to commit. Nothing is rewritten, because a
dropped column is only marked, so the window is milliseconds at any size. What waits is a read or
write of `app.users` in those milliseconds. A query already running on the table delays the lock
request, and every later query queues behind the request, so `lock_timeout` turns a lock that does
not arrive within five seconds into a failed migration: the release stops with the schema as it
was (`55P03`), instead of a sign-in queue. The app role's grants on `app.users` are table level, so
a column added back by Down inherits them.

A deploy that fails after the migration leaves v0.9.0 serving the contracted schema, which it
reads. A rollback as far as v0.8.0 works for this migration too; v0.7.0 names the column
([`docs/setup/deploy.md`](Setup-Deploy) says roll forward).

Down restores the enum (and `USAGE` for the app role, granted explicitly rather than left to default
privileges), the column, backfilled with `users_set_updated_at` disabled so no `updated_at` moves,
then `NOT NULL DEFAULT 'student'`, the index, the function and the trigger. The backfill reads
`app.student_like_roles`: a rule over grants alone would call an Admin with "Take tests" on a
student. The constraint stays validated, because Down never weakens a valid `NOT NULL`. Nothing
runs it in production.

Tests: `platform/db/tests/contract_state_test.go` (what is gone and what is kept, and the refusal of
a user without `role_id`) and `core/tests/legacy_role_test.go`, which fails on the legacy role
anywhere in `server/`, `seed/` and `docker/` except the directory of migration tests. The stop at a
user without a role, the give-up under a held lock and the Down were proved in `contract_r3_test.go`
and the old-binary window in `expand_r2_test.go`; both were retired after v0.10.0 shipped this
migration. `TestMigrationsAreReversible` still runs this Down, and no longer checks what it restores.

## 43. Ownership is validated and the fill triggers go (T-R4.49, T-R3.2)

The contract half of §31 (D-22, D-23). `00106_validate_ownership.sql` takes the expand half's
scaffolding out once nothing older than v0.8.0 can still be serving. v0.8.0 and the previous
binary, v0.9.0, name the owner in every insert: a test, a question, a group and a media asset
carry `owner_id`, a class `teacher_id`. The `BEFORE INSERT` triggers filled it only for v0.7.0.
The five constraints have refused a NULL owner for every new and updated row since 00060 to
00065, so a row written meanwhile cannot make the validation fail.

One transaction, `SET LOCAL lock_timeout = '5s'`, in this order:

1. A `DO` block counts, for `classes.teacher_id` and `owner_id` of `tests`, `questions`,
   `question_groups` and `media_assets`, the rows still NULL. The first table that has any stops
   the migration with `23502`, whose message, `TABLE` and `COLUMN` name it, before anything
   changes. Without it `VALIDATE` would stop too, naming a relation and no more.
2. `VALIDATE CONSTRAINT` on `classes_teacher_id_not_null`, `tests_owner_id_not_null`,
   `questions_owner_id_not_null`, `question_groups_owner_id_not_null` and
   `media_assets_owner_id_not_null`. PG18 validates a `NOT NULL` this way, under SHARE UPDATE
   EXCLUSIVE with one scan of the table, so reads and writes continue.
3. `DROP TRIGGER` on `tests`, `questions` and `question_groups`, then `app.fill_owner_from_created_by()`;
   on `media_assets`, then `app.fill_owner_from_uploaded_by()`; on `classes`, then
   `app.classes_fill_teacher()`. A trigger goes before its function, and there is no `IF EXISTS`
   anywhere, so a wrong name fails the migration instead of leaving an object.

The locks, read from `pg_locks` after each phase on a migrated scratch database: the check holds
ACCESS SHARE on the five tables, the validations add SHARE UPDATE EXCLUSIVE, and the drops add
ACCESS EXCLUSIVE, all released at commit. The drops come last and touch the catalog only, so the
window in which a table refuses a read or a write is milliseconds at any size. What can wait in
it is a statement that arrives, or a transaction that is open, at that moment: a query already
running on a table delays the lock request, and every later query on the table queues behind the
request.

The migration stops in three ways, and each rolls everything back and leaves the schema, the
version row and the v0.9.0 binary as they were; the release stops, and a redeploy retries:

- `23502`, from the check in step 1, naming the table that holds a row without an owner.
- `55P03`, when `lock_timeout` turns a request that does not arrive within five seconds into a
  failed migration.
- `40P01`, when the deadlock detector ends the migration. A transaction of the previous binary that
  touches two of the five tables in the opposite order to the migration, and is open at that
  millisecond, deadlocks with it, and the detector ends one of the two after `deadlock_timeout`
  (1 s): the one whose wait the check reaches first, which the release does not choose. The other
  transaction can be the victim, and one v0.9.0 request then fails with a server error while the
  migration proceeds. The rollout notes
  ([`docs/setup/deploy.md`](Setup-Deploy), "Rolling out v0.10.0") say what to do in each case.

The previous binary is safe on both sides of the migration. Its seven `INSERT` statements name the owner
(`classes/repositories/postgres.go`, `media/repositories/store.go`, `questions/repositories/store.go`,
`tests/repositories/{store,duplicate,group_create,version_draft}.go`; a grep of the `v0.9.0` tag finds
no other `INSERT` into the five tables outside `seed/` and tests), so the triggers it never needed
going changes nothing for it, and a rollback to it after 00106 is safe. v0.7.0 does need them: it
inserts a test without `owner_id`, which now fails with `23502`. Roll forward, not back past v0.8.0.

Down recreates the three functions and the five triggers byte for byte as 00060, 00063 and 00065
created them (a test compares `pg_get_functiondef`, `pg_get_triggerdef`, owner and ACL before 00106
and after Down). The constraints stay validated, because Down never weakens a valid `NOT NULL`.
Nothing runs it in production.

Tests, in `platform/db/tests/contract_state_test.go` and `constraints_test.go`: what is gone and
what is kept; an insert that omits an owner is refused; and the not-validated constraints in `app`
equal an explicit list, which is empty once 00105 and 00106 have both run. A later expand step adds
its constraint to that list and its contract step removes it, so a forgotten `NOT VALID` fails CI.

`contract_r3_ownership_test.go` proved the migration itself and was retired after v0.10.0 shipped
it: a row without an owner, in each of the five tables, stopped the migration naming that table and
left everything as it was; a held lock made it give up with `55P03`; the previous binary's inserts,
reads and class inserts ran through it without an error; Down restored the objects and a bare insert
was filled again; and validating blocked neither a read nor a write.

## 44. Students can pause (T-D4.13)

Four migrations add the pause rule of spec §11.1, one column and one concern each.
Every Down drops its column, and the two constraints with theirs.

```sql
ALTER TABLE app.questions
  ADD COLUMN audio_allow_pause boolean
    CONSTRAINT questions_allow_pause_only_with_audio
    CHECK (audio_allow_pause IS NULL OR media_asset_kind IS NOT DISTINCT FROM 'audio'::app.media_kind);
-- the same on app.test_version_questions as tvq_allow_pause_only_with_audio

ALTER TABLE app.group_recordings ADD COLUMN allow_pause boolean NOT NULL DEFAULT true;
ALTER TABLE app.test_version_group_recordings ADD COLUMN allow_pause boolean NOT NULL DEFAULT true;
```

**Why two are nullable.** The previous binary inserts into both question tables while a
release rolls out, and its insert names no such column. A nullable column with no default
takes that insert unchanged, and a question or a version from before the control reads
`COALESCE(audio_allow_pause, true)`, which is what every audio question did. The existing
biconditional `questions_audio_policy_iff_audio` is not widened to this column: the previous
binary writes no value, and a rule that required one beside every audio policy would refuse its
rows. The new CHECKs are the one-way rule `questions_max_plays_only_with_audio` already uses,
with `IS NOT DISTINCT FROM`, because `media_asset_kind` is NULL on a question with no media.
**Why two are not.** A recording is a whole policy (`allow_seek` and
`show_transcript_after_submit` are NOT NULL columns), so there is no absent case to model, and a
constant default is stored without a rewrite.

**A save that leaves the field out keeps the value.** `updateQuestion` and `updateQuestionGroup`
replace the whole object, and three clients send no `allowPause`: a tab loaded before the
release, whose `z.object` parsers strip a key they do not name; that tab's device-recovery
draft; and every tab until T-D4.15 teaches those parsers the field. So the store keeps the
stored value on an update, for a question by its id and for a group's member by its id in the
bundle, in one statement, `audio_allow_pause = CASE WHEN <audio present> THEN
coalesce($new, audio_allow_pause, true) END`; and the group update reads the group's recordings'
`allow_pause` by id before it clears and rewrites them, which is the same rule for a recording.
A policy new to a question (it had none, or an image) and a recording under a new id are
creates, and read true. A create stores true.

Publish copies the bank's `audio_allow_pause` as it is into `test_version_questions` (a NULL
stays NULL and reads true) and a recording's `allow_pause` into
`test_version_group_recordings`, in the statements that already freeze the question and the
recording. The draft read, the lock order and the `media.LockForVersionUse` and
`questions.LockForDraftUse` calls are unchanged. Restore as draft copies the frozen value back,
and duplicating a test or copying a group carries the draft's through the bundle. The version
preview, the student's paper and the teacher's review read `COALESCE(…, true)`; the version
diff puts the value in a question's `media` part and in a group's recording print, so a changed
rule is a `changed` entry, and an unset rule and true are the same rule there.

Tests: `tests/application/tests/allow_pause_test.go` (a freeze that later edits do not reach, a
version from before the column, a save that leaves the field out, a create that leaves it out, a
recording replaced by a new id, and copy, duplicate and restore), the attempts and HTTP tests of
the student and teacher answers, and the diff cases in `tests/domain/tests/diff_test.go`.

## 45. A file that left the library (F-68)

The owner's decision of 2026-10-12. A media file leaves the library when it is replaced
(`replaced_by`) or deleted (`deleted_at`). Until F-68 its object stayed in storage for ever and
the file stopped counting toward its owner's quota at once, even while a published version
still served it. Now the file counts while anything names it, and its object is removed seven
days after nothing does.

**Three states.** A file is in the library (`deleted_at` and `replaced_by` NULL), or it is
retired (one of them set, `purged_at` NULL), or it is purged (`purged_at` set: its object is
gone and the row stays). A retired file is held while a row names it and pending while none
does. `media/repositories/retention.go` holds the two predicates, `retiredFile` and
`namedFile`, and every query below is built on them.

**What names a file.** A row of any of the six tables whose foreign key to `media_assets` is
`ON DELETE RESTRICT`: a question that is not deleted (`questions.media_asset_id`), a group's
recording or material (`group_recordings`, `group_stimulus_assets`, archived groups and the
drafts of deleted tests included, as `GroupReferences` counts them for the delete check), and a
frozen version's question, recording or material (`test_version_questions`,
`test_version_group_recordings`, `test_version_group_assets`). Attempts, results and grading
read an asset only through those three version tables, so a version that holds a file holds it
for them. A deleted question names nothing: a deleted bank question would otherwise pin a file
for ever. An import review draft names a file in JSON, not in a row, so it does not hold one;
a draft that still names a file the sweep removed fails at its commit as one that is gone.

**Columns (00111).** `unreferenced_at` is when the file was last seen named by nothing.
`replaceMedia` and `deleteMedia` write it in their transaction after the write that retires the
file, when nothing names it (`markRetired`), and leave it NULL when something does. The sweep
writes it for a file whose last name went afterwards, which no write announces, so the wait
starts within one sweep period of the truth (an hour). A binding of the file clears it (00113),
and the sweep clears it for a file it finds named. `purged_at` is when the sweep removed the
object. `media_assets_purged_check` says a purged file was unreferenced first. 00112 is the
partial index of the retired files, which the usage figures and the sweep read. A file that
left the library before F-68 has no date: the first sweep dates it, and its object goes seven
days after that sweep.

**The quota (`repositories.CheckQuota`).** One statement sums the owner's files that are in the
library or retired and named, under the same advisory lock `(73820, owner)` (§28). An upload
checks before it inserts with `Add` the new bytes. A replacement takes the lock, inserts the
new file, repoints the editable references and marks the old one, and checks last with `Add`
zero, so the sum is the state after the replacement: the old file counts exactly when a row
still names it after the repoint, and the check needs no "leave this file out" argument
(`QuotaCheck.LeaveOut` is gone). A replacement that published versions hold needs room for
both files. A refusal rolls everything back, and the command deletes the fresh object as it
does for every other refusal.

**Usage.** `Usage` adds `HeldBytes` (retired and named, counted toward the quota),
`PendingBytes` (retired and unnamed, counted toward nothing) and `PendingDeleteAt` (the earliest
`unreferenced_at` of those plus seven days; a file the sweep has not dated yet counts as dated
now). The figures follow the scope as the library figures do, so the teacher workspace passes
`.Own()` and `scope.all` sums every owner.

**The sweep (`command.Sweep`, `jobs.SweepRetiredMedia`).** The API runs it at start-up and
every hour, five minutes at most, and ten minutes after a failure or a file it could not
remove, on every machine and only where media storage is configured. One pass:

1. `Observe` dates the retired files nothing names and clears the date of those named again,
   in two statements.
2. `Due` lists the retired files dated at or before now minus seven days, in id order, a
   hundred at a time.
3. `Purge` takes one file in its own transaction. `SELECT … FOR UPDATE SKIP LOCKED` takes the
   row, so a file that a second sweep or a writer holds is skipped. Under the lock it checks
   again that the file is due and unnamed (a file named again has its date cleared and is left),
   deletes the object, sets `purged_at` and writes the audit row `media.purged` with no actor.
   Once the delete has succeeded, the mark, the audit row and the commit run under their own ten
   seconds and not under the sweep's budget, so a sweep whose time ends at that moment still
   records the removal; if they still fail, `Purge` answers a `PurgeMarkError` and the job logs
   the file's id at ERROR.
   The object goes before the row is marked: a failure of the delete, of the mark or of the
   commit leaves the row for the next pass, whose delete of an object already gone succeeds
   (`storage.Client.Delete` treats `NoSuchKey` as success). The delete has thirty seconds, so a
   stalled storage cannot hold a row lock for long.

**Why it cannot race a writer.** A writer that freezes or binds a file takes the row first
(`LockForVersionUse`, which answers not found for a purged file, as it does for a deleted one),
then writes. Not every writer takes it: a bank question's write checks `Readable` and inserts,
and the foreign key's share lock does not conflict with the sweep's update of an unrelated
column. 00113 closes that for every writer at once. Each of the six tables has a
`BEFORE INSERT OR UPDATE OF media_asset_id` trigger that, for a changed non-null binding,
updates the file's row to clear `unreferenced_at` and then refuses the write with
`check_violation` (constraint `media_assets_purged_binding`) if the file is purged. The update
takes the row lock when the file is waiting for removal, so the writer waits for a sweep that
holds it and then sees `purged_at`; a writer that comes first holds the lock and clears the date,
and the sweep skips the row and finds it named. A file that is not waiting is not locked.
`Readable`, `Get`, `LockForVersionUse` and `SoftDelete` treat a purged file as gone, and the
library predicate excludes it, so a replaced file cannot reappear if its successor's row is
removed (`replaced_by` is `ON DELETE SET NULL`).

**The switch.** `MEDIA_RETENTION_SWEEP` (`on` by default, or `off`; anything else stops the
start-up) is read where `core.Serve` starts the sweep. Off starts nothing and logs a warning;
quota counting and the dating by replace and delete are not behind it. A bank question's write
that names a file the sweep removed in the instant between its `Readable` check and its insert
meets the trigger, which the questions repository maps to the missing-file refusal.

**Tests.** `media/application/tests/retention_test.go` (the quota with a version holding the old
file, the dating by a replace, a delete and the sweep, the seven days and not before, a publish
and a writer racing the sweep in both orders, two sweeps, a failed delete, a purged file read by
nobody), `retention_storage_test.go` (MinIO), `sweep_test.go`, `core/jobs/tests/media_retention_test.go`
and `tests/media_retention_flow_test.go` (the answers over HTTP). Each race test fails when the
lock, the skip or the trigger is taken out.

**Rollout.** Expand only. The columns are nullable and the trigger does nothing until a file is
purged, so v0.10.0 runs on the new schema. A file v0.10.0 replaced or deleted is dated by the
first sweep of the new binary and removed seven days later, so the first object is removed
seven days after the new binary starts. Down drops the triggers, the function, the index and the columns; nothing
restores an object a sweep removed.

## 46. The AI assistant's credits (T-D4.31)

Six migrations (`00118` to `00123`, one table each, none `-- +goose NO TRANSACTION`, all on new
empty tables, so the previous binary is unaffected) hold the budget of the AI assistant that D19
to D22 approved. A credit is $0.001 of the provider's list price; the centre has a pool of
200,000 a month ($200), every teacher an allowance under it (20,000 by default), and a call
reserves its ceiling before it reaches the provider and settles what the provider metered after.

**The hard stop is two constraints.** `ai_credit_periods_within_pool` and
`ai_teacher_credits_within_allowance` each say `used + reserved <= total`, and every credit that
moves does it in an `UPDATE` of those rows, so the database refuses the call that would overspend
and no code path has to remember to. `Reserve` takes the month's row and then the teacher's
(`FOR NO KEY UPDATE`, which does not block the foreign keys that point at them), adds the ceiling
to both `reserved_credits`, and inserts the reservation. A check violation is mapped from its
constraint's name: `ai_teacher_credits_within_allowance` is the teacher's refusal and
`ai_credit_periods_within_pool` the pool's, and the teacher's is tried first so a teacher who is
out of credits is told so when the pool is short too. A paused teacher is refused by an unlocked
read before the transaction begins, and again under the lock.

**One lock order, everywhere.** The month's pool row, then the teacher's row, then the
reservation. `Settle` and `Release` lock both parents before they delete the reservation, and the
sweep selects whose they are, locks the pools and then the teachers in key order, and only then
deletes and returns in one statement. The admin writes that touch one teacher's row take only
that row; `SetRules` locks `ai_settings` first, which a first use also takes `FOR SHARE` while it
creates the rows from it. No path takes a teacher's row and then the pool's, so no two can
deadlock. `TestTwoConcurrentReservationsAgainstAPoolWithRoomForOneLeaveExactlyOne` runs the race
twenty-five times.

**A settlement cannot fail on the pool's constraint.** `Settle` charges `min(metered, reserved)`.
Moving `reserved` down by the reservation and `used` up by no more than that can only lower what
the constraints add up, so a call the provider has already been paid for is never refused; a call
that cost more than its ceiling is logged, and the ledger keeps the provider's real token counts.
A settlement for a reservation the sweep already returned writes nothing and answers
`ErrReservationGone`: the sweep takes only reservations older than ten minutes and a call lasts at
most 120 seconds.

**Credits are integer arithmetic.** `credits = ceil((input x p_in + output x p_out + cache_read x
p_cache + cache_write x p_in) / 1e9)` with the prices in millionths of a dollar per million tokens
(`config.MicroUSD`), so no call is rounded across a credit by floating point. The configuration
has no price for a cache write; the client does not ask for caching today, and a write is charged
at the input price, which never undercounts by more than the provider's write premium.

**The allowance follows the person, the grant follows the month.** `custom` and `paused` are
copied from the teacher's latest earlier row when a month's first row is created (the lookup is
`ai_teacher_credits_user_idx`), so an Admin's pause or custom figure outlives the first of the
month. `granted_credits` is what approved requests added to this month's allowance; it is part of
`allowance_credits`, is not carried over, and survives a change of the default rule. A custom
allowance is stored as the figure given plus the month's grants. `SetRules` rewrites the month's
rows that are not custom to `greatest(default + granted, used + reserved)`, so lowering the
default never breaks the constraint or takes back a credit that was spent; `SetAllowance` for one
teacher refuses a figure below the use with `ErrAllowanceBelowUse` instead of raising it.

**The warning is raised once.** `warned_at` is written in the `UPDATE` that records the use, in
the same statement that tests `used x 100 >= allowance x warn_percent`, and `old.warned_at IS NULL
AND new.warned_at IS NOT NULL` in its `RETURNING` says this call crossed it. The notification is
sent after the settlement commits, through `cqrs.Announce`, so a failure to tell never fails the
settlement.

**Who is a teacher here.** The Admin's page lists every active user whose role is the Admin
(the wildcard) or holds `ai.use`, and every user with a row that month. An allowance, a pause or a
request needs an active user who is not in `app.student_like_roles`. The managers a request tells
are the active users of the Admin role and of any role that holds `ai.credits.manage`. Both keys
are inserted by T-D4.32's migration; until it runs only the Admin matches, which is what the
wildcard means.

**Every Admin write is one statement with its audit row.** `ai.rules.updated`,
`ai.credits.added`, `ai.allowance.updated`, `ai.credit_request.approved` and
`ai.credit_request.declined` are written by a data-modifying CTE that feeds `audit_log` from the
changed row's `old` and `new`, so the diff cannot disagree with the change. A command run from
`cmd/maintenance ai-credits` is System: `actor_user_id` is NULL and the diff carries `reason:
"maintenance"` and the operator. The console's dry run runs the same handlers inside a
transaction it rolls back, with no notifier, so nothing is written and nobody is told.

**Privileges.** The app role has full DML on the five tables that hold balances and requests
(the default privileges of `00009`) and only `INSERT` and `SELECT` on `ai_usage_ledger`;
`privileges_test.go` lists the ledger beside `audit_log` and `attempt_events`. `cmd/maintenance`
runs as `quizzivy_maintenance`, which `00139_grant_maintenance_role.sql` (§55) gave what `ai-credits` and
`ai-reservations-sweep` need: `SELECT`, `INSERT` and `UPDATE` on `ai_credit_periods` and
`ai_teacher_credits`, `SELECT` and `UPDATE` on `ai_settings` and `ai_credit_requests`, `SELECT` and
`DELETE` on `ai_reservations`, `INSERT` and `UPDATE` on `notifications` (the upsert that tells a
teacher), `INSERT` on `audit_log`, and `SELECT` on the users, roles and grants they read; they
never write the ledger.

**Down.** Each file drops its table; the order is the reverse of the up. A Down loses the month's
balances, the ledger and the requests, and nothing else references them.

## 47. Reading a scan with AI (T-D4.33)

One migration, `00125_add_word_imports_read_with_ai.sql`, adds `word_imports.read_with_ai boolean NOT
NULL DEFAULT false`. The default is a constant, which PostgreSQL 18 records in the catalog without
rewriting the table, and the v0.10.x binary inserts imports without naming the column, so they read
as false and the old binary is unaffected. The column belongs to the import, not to a run: a teacher
chooses it when creating the import (`createWordImport.readWithAi`), it is fixed from then on, and a
replay of the create with a different value conflicts (`IMPORT_CONFLICT`) as a changed title does.
The worker reads it through `Sources`, which sets `Source.ReadWithAi` on every source of the run.
There is no index and no check: nothing filters on it. The Down drops the column and loses which
imports asked for AI, and nothing else.

## 48. Moving a question across the group boundary (E1)

`POST /teacher/tests/{id}/questions/move` (`moveTestQuestion`, spec §7.3 and §15) puts a
standalone question of a test's draft into a shared-context group, takes a member out of its group,
and moves a member to another group of the same test or to another place in its own group.

**No schema change in v0.11.6.** The release had no migration, no new constraint or index and no
grant (v0.11.7 added one column and its index, D-50, under "After release" at the end of this section).
Every table and column the move writes existed: `questions`, `test_section_units`, `test_section_questions`,
`question_groups`, `tests` and `audit_log`. The writes hit the primary keys, the three ordinal
constraints below and `questions_context_complete`, and the gap check hits
`group_gap_bindings_question_idx`. So nothing is expanded or contracted, the up/down/up round trip is
unchanged, and the §12 register needs no row: no table deviates. During a rolling deploy an old pod
answers the route 404, and every row the new binary writes is a row the old one already reads, because
a draft after a move is the same tables in the same shapes: standalone units and members of a group,
and a member that left its group is a row with the all-null tuple the check always allowed.

**The statements.** One transaction, `GroupsPostgres.MoveQuestion`, in three cases:

- **Into a group.** `DELETE` the section's `test_section_units` and `test_section_questions` rows for
  the bank question, renumber the section's units and recompute the standalone ordinals from them,
  then insert a new `questions` row with `context_group_id`, `context_ordinal` and
  `context_option_order = 'shuffle'` (through the questions module's `CreateGroupMember`, with new
  question, option and blank ids), and renumber the group's members so the copy sits at `index`. The
  bank row is read and never written.
- **Out of a group.** (From v0.11.7 an unedited copy of a bank question that is still in the bank
  takes the path under "After release" instead.) One `UPDATE app.questions SET context_group_id = NULL,
  context_ordinal = NULL, context_option_order = NULL, copied_from_id = NULL, owner_id = <the test's owner>
  WHERE id = $1 AND context_group_id = $2`,
  so the check sees the all-null tuple at once; renumber the source group's members; shift the
  section's units at and after `index` up by one and insert the question's `test_section_units` and
  `test_section_questions` rows, then recompute the standalone ordinals. The group stays when it
  empties.
- **Between groups, or within one.** One `UPDATE` of `context_group_id` and `context_ordinal` for a
  member that changes group; then a `row_number()`-style renumber of each touched group's members
  (`unnest` of the ids and their new ordinals), as `RemoveFromSection` renumbers a section.

Then, for every case: `UPDATE app.question_groups SET revision = revision + 1` on each touched group,
`UPDATE app.tests SET updated_at`, and the audit rows, `test.question_moved` (entity `test`, a diff of
the question, both places, the index and whether it was copied) and one `question_group.updated` per
touched group. The diff holds only facts the transaction already knows under its locks, so it needs no
data-modifying CTE (AGENTS.md). No `test_version_*` row is read or written.

**The lock order** is §19's, test, then group, then members, then media, with the question rows in
ascending id order:

1. `checkVersion`: `app.tests … FOR UPDATE`, the revision and the caller's scope; then the archived
   check and the permission. This is the parent lock publish, the outline autosave, every group write
   and "Remove group" take first, so the move serialises against all of them.
2. The source, the destination and every group the request lists are resolved inside this test, so a
   foreign or missing id is `ErrNotFound` before any revision is compared.
3. The touched groups `FOR UPDATE`, in id order, each revision compared with the request's.
4. The touched groups' members `FOR UPDATE`, in id order (`lockGroupMembers`).
5. `ensureSectionUnits` on the section whose units the move rewrites (the source section of a
   copy-in, the destination of a move-out). A section that has no `test_section_units` yet is seeded first, and
   seeding takes `questions.LockForDraftUse` on every question of the section in id order. It comes
   before the next lock so that a move never holds one question while it waits on an earlier one: the
   first build locked the moved question and then seeded, and deadlocked (`40P01`) against another
   test's autosave that shares both questions.
6. `lockBankQuestion`, which is `questions.LockForDraftUse` on the bank row. On a copy-in it comes
   before the row is read, and it is the lock `SoftDelete` contends on. On a move-out it comes after
   the `UPDATE`, before the insert into `test_section_questions` that AGENTS.md requires it for: the
   row lock is held already from step 4, and this re-asserts that the question is not deleted.
7. Copy-in only: `lockGroupAssets` on the copied question's media, the row locks of
   `media.LockForVersionUse` in id order and the caller's read check, as a group's create and update
   take them. A media soft delete counts owned-member references under the asset row lock (§19), so the
   member insert must hold it.
8. `SET CONSTRAINTS` on the three ordinal constraints, `DEFERRED`; then the writes above.
9. After the writes, the same constraints and `group_gap_bindings_member` are set `IMMEDIATE`, so a
   violation surfaces inside the move; `readGraph` reads every touched group back and runs
   `Bundle.Validate`, which is where the destination's 200 members, 4 MiB budget, audio scope and asset
   rules refuse a move; then the test is read back and the transaction commits. Any failure rolls
   everything back.

The gap check comes before any write: a move-out or a move to another group reads
`group_gap_bindings` for the question and refuses with `group_gap_bound`. A reorder within the same
group does not ask, since a gap binds a member to its group, not to a place in it. The member count
of a full destination is checked before the insert, so a full group answers `group_limits` before
`questions_context_complete` (`context_ordinal BETWEEN 0 AND 199`) can fire.

**The deferred constraints.** `questions_context_ordinal_key` (`context_group_id`, `context_ordinal`),
`test_section_units_ordinal_key` and `test_section_questions_ordinal_key` (`test_section_id`,
`ordinal`) are `DEFERRABLE INITIALLY IMMEDIATE`, and the move defers them because it renumbers a
whole list inside one statement sequence, when two rows briefly share an ordinal. The existing
writers defer the same three (`mixed_outline.go`, `group_update.go`). `group_gap_bindings_member`, the
foreign key from a gap to its member's `(context_group_id, id)`, is `DEFERRABLE INITIALLY DEFERRED`.
It would refuse the commit of a bound member's leaving anyway; the explicit check gives the teacher a
message, and the move sets it immediate before the read-back so the refusal belongs to the move.

**Why a copy on the way in, and the same id on the way out.**

- **In: a copy.** A bank question is referenced, not owned, by a draft (D-14). Other drafts may
  reference the same row (`DraftReferences`). Moving the same id into a group would turn their
  reference into a member: their next autosave would fail `LockForDraftUse`, which filters
  `context_group_id IS NULL`, with "a question in the test has been deleted", and a later "Remove
  group" would hard-delete a row their `test_section_questions` foreign key still restricts
  (`group_reference`). The bank list is defined by `context_group_id IS NULL`
  (`questions_owner_bank_idx` is partial on it), so the same id would also vanish from the bank
  without a delete, and the data could not tell a bank question from a test-only one. Published
  versions and grading history do not care: `attempt_answers` references `test_version_questions`,
  and `source_question_id` is `ON DELETE SET NULL` (D-07). The snapshot canary edits a bank question
  after publish, and a copy leaves that row alone. It is also the rule a group already follows: the
  builder inserts bank groups as complete independent copies, and "no editable source FK is retained"
  (§19).
- **Out: the same id** (v0.11.7: unless it is an unedited copy of a bank question that is still there,
  which goes back as that question). Nothing but its group can reference a member, so there is no second reader to
  protect, and a copy would only churn ids. The tuple goes to NULL in one statement. The row's
  `owner_id` is the test's owner by the group's ownership, but a member written before ownership
  existed carries an `owner_id` backfilled from `created_by` (00061, 00062), so the statement names
  the test's owner explicitly: the question comes out owned by the test's owner whoever created it,
  and then lists, opens, autosaves and soft-deletes like any bank question of that teacher.
- **Between groups: in place.** The same row changes `context_group_id`; only the group's ordinals and
  both revisions move.

**Tests of v0.11.6.** `tests/application/tests/group_move_*_test.go`, integration, on PostgreSQL 18: the three
cases and the clamp of `index` (`TestMoveInCopiesAndLeavesTheBankQuestion`,
`TestMoveOutKeepsTheIdAndReturnsItToTheBank`, `TestMoveBetweenGroupsBumpsBothRevisions`,
`TestMoveClampsIndexAndCompactsOrdinals`), the refusals writing nothing (`TestMoveRefusalsWriteNothing`
and the gap-bound case), the published versions untouched row by row across thirteen tables
(`TestMoveLeavesPublishedVersionsUntouched`), a publish after a move
(`TestPublishAfterMoveFreezesTheNewUnitsAndOrdinals`), the deal (`TestMovedQuestionsDealInsideAndOutsideTheirGroups`),
and the races, which pause one writer inside its lock and watch `pg_blocking_pids` for the other:
against a bank delete, a group save, the outline autosave, publish, a media delete, and another
test's autosave that shares questions (`TestMoveIntoGroupLocksQuestionsInIdOrderAgainstAnotherTestsAutosave`).
`server/tests/group_move_flow_test.go` drives the operation through the real stack.

### After release: the copy remembers its origin (v0.11.7)

The first release left a second bank question behind every round trip: a copy went into a group under
a new id and came out under that id as a bank question of its own, next to the original. v0.11.7
(decided 2026-10-14, [`74e-e1-group-move.md`](Plan-74e-E1-Group-Move) "After release") makes the copy remember where it came
from. It changes this section's consequence, not its decision: a copy is still a copy and the bank row
is still never written by a move into a group.

**The column** is `questions.copied_from_id uuid`, nullable, `REFERENCES questions (id) ON DELETE SET
NULL` (00126, D-50), with the partial index `questions_copied_from_idx` on the copies (00127). It
follows `test_version_questions.source_question_id` (D-07): informational, never a reason to refuse
anything. Nothing writes it but a copy into a group: `CreateGroupMember` takes it in the member's
`GroupOwnership` and inserts it with the row; a group save (`UpdateGroupMember`) never touches it; a
move between groups or within one leaves it; a member that leaves its group sets it NULL in the same
`UPDATE` that clears its tuple, because it is then an independent question. A copy the v0.11.6 binary
wrote has NULL and is never restored.

**What decides a restore.** On a move out of a group, after the gap check, all of these must hold, or the
member leaves as before:

1. the member has `copied_from_id`;
2. the origin is a live bank question: `questions.LockForDraftUse` finds it (not deleted, not a member),
   and the caller's scope reaches it (`BankQuestion`, as the copy-in reads its source);
3. the test's owner owns it (`NotOwnedBy`), the invariant the outline writer holds for every standalone
   question, so the next autosave accepts it;
4. no section of this test already holds it, so a restore never puts one question in a test twice (the
   unique key of `test_section_units` would refuse it within a section);
5. the member's content equals the origin's.

The answer says which: `restored` when all hold; `editedCopy` when 1 to 4 hold and 5 does not (the
builder tells the teacher the question was saved as a new one because it had been edited); neither when
1 to 4 fail, as there is no edit to report for a question that was never a copy or whose original is
gone. A concurrent delete of the origin is the second case of 2: `LockForDraftUse` waits for the
deleting transaction and then finds the row deleted, so the move leaves the member as a bank question
and does not restore a deleted row; if the move holds the origin's lock first, the delete finds the draft
referencing the question again and answers 409.

**Content** is `GroupQuestion.SameContent` in the tests domain, one function. It puts both questions
through `GroupQuestion.Copy` with the same fixed identities and compares what comes out, so what `Copy`
remaps (the question, option, blank and rich-prompt gap ids) cannot make an unedited copy differ from its
source, and the comparison is by position, not by id. It compares the type, level, skill, prompt and its
rich document, points, explanation and its document, sample answer, media asset and alt text, audio
policy (plays, seeking, transcript reveal, pausing) and transcript, tags (as a set), the options with
their rich content and correctness, in order, and the blanks with their ordinals, case sensitivity,
gap bindings and accepted answers (as a set). It leaves out ids, ordinals, `context_option_order` (a
group's choice, not the question's), the owner and the timestamps. Rich documents are compared as JSON
values, so whitespace and a stored `null` are not edits. There is no AI-draft flag on a question in
storage or in the contract, so there is nothing of that kind to decide. A test lists every field of the
input types and fails on a new one, so that a field added later is compared or declared an identity on
purpose, and a restore can never discard an edit to it. The diff's `questionParts` is a different
comparison for a different job: it works on frozen shapes and leaves out tags, level and skill, because
a student does not see them.

**Removing the copy** is a hard `DELETE FROM app.questions WHERE id = $1 AND context_group_id = $2`,
the statement a group save uses for a member it drops and "Remove group" for all of them. A member cannot
be soft-deleted: `questions_context_complete` requires `deleted_at IS NULL` while the tuple is set. What
can reference a member row, from the foreign keys on `questions (id)`: its options and blanks
(`ON DELETE CASCADE`, children); `test_version_questions.source_question_id` (`ON DELETE SET NULL`, D-07),
which is how a published version froze it; `test_section_questions` and `test_section_units`
(`RESTRICT`), which a member is never in; and `group_gap_bindings`, which the gap check refuses before
anything is written. Attempts and grading reference the version's frozen rows, so a published version
and an attempt on it keep working: they keep every frozen row, its options, blanks and answers, and
lose only the informational link of the copy's frozen question, which is NULL, as it already is when a
group save drops a member. A version diff against the draft then reads the original as added and the
frozen copy as removed, which is what it is.

**The lock order for a move out** is the list above through step 4, then:

1. the gap check and a read of the member's `copied_from_id`, under the member's lock from step 4;
2. `ensureSectionUnits` on the destination. When it has to seed, it takes `LockForDraftUse` in **one
   ascending sweep** over the section's questions and the origin together (an origin that is gone is
   skipped there and judged in the next step). The origin is outside the section, so locking it
   after the sweep would hold a later id while waiting on an earlier one, the order that deadlocked
   the first copy-in (`TestRestoreLocksQuestionsInIdOrderAgainstAnotherTestsAutosave` reproduces it with
   `40P01` against the unsorted order);
3. `LockForDraftUse` on the origin (a repeat when the sweep took it), then the reads that judge it:
   `BankQuestion`, `NotOwnedBy`, the origin's presence in the test, and the member's content;
4. a restore: `DELETE` the member, renumber the group, `LockForDraftUse` on the origin again directly
   before the inserts into `test_section_units` and `test_section_questions` (AGENTS.md), and insert it at
   `index`. A member that leaves as it is: the `UPDATE`, the renumber, `LockForDraftUse` on the member,
   the inserts.

A copy-in is unchanged: the source section's seeding already locks the moved question in the same
sweep. The audit entry `test.question_moved` carries `restored`, `editedCopy` and `removedMemberId`.

**Tests.** `tests/application/tests/group_move_origin_test.go`: the origin is recorded and kept across
groups; an unedited copy of each kind of question (choice with rich options, true or false, both blank
forms, short answer with an image, a listening question with a policy and a transcript) comes back as
its original, also after a group save that did not touch it; every kind of edit keeps the copy as a new
bank question; a deleted, foreign or already-present original does not fail the move; a gap-bound copy is
refused; a published version keeps every frozen row but the link; the foreign key and the index.
`group_move_origin_race_test.go` drives the races, both orders, against a delete of the origin and
another test's autosave. `tests/group_move_flow_test.go` drives the round trip over HTTP, and
`builder-groups.live.spec.ts` in a browser against the real API.

## 49. The email outbox (T-R5.2)

`app.email_outbox` (00128, D-51) holds every message the app has to send. A module enqueues in its own
transaction with `email.Outbox.Enqueue` and calls `Notify` after the commit; the API's and the worker's
dispatchers send what is due.

**What a row is.** `template` (a slug, the list is Go's), `locale` (`vi` or `en`; the recipient's
`users.locale`, else `vi`, unless the caller names one), `to_address` (one bare address, 3 to 254
characters, copied), `to_user_id` (`ON DELETE SET NULL`), `params` (a JSON object of at most 4096 bytes,
each template's own type, decoded strictly), `secret_ciphertext` (the AES-256-GCM seal of the one secret a
link carries, under the `email-outbox` key derived from `SECRETS_KEY`, with the row id as associated
data, so a ciphertext copied to another row does not open), `dedupe_key` (unique), `deliver_after`,
`attempts` (0 to 10), `last_error_code`, `provider_id`, and the two outcomes `sent_at` and `failed_at`,
which a check keeps from both being set. No sentence is stored: the subject, text and HTML are rendered
when the row is sent, from the template, the params, the organization's short name (its name when
it has none, as the settings snapshot reads it) and the locale.

**Indexes.** `email_outbox_pending_idx (deliver_after) WHERE sent_at IS NULL AND failed_at IS NULL` is
the dispatcher's claim and the earliest-due read its timer waits on; it holds the queue only.
`email_outbox_sent_idx (sent_at) WHERE sent_at IS NOT NULL` serves the day's budget count.
`email_outbox_to_user_idx` serves the cascade from `users`.

**The dispatcher.** One batch at a time across both processes, under `pg_try_advisory_xact_lock(73819,
43)` (§28): it counts the sends since local midnight in `APP_TIMEZONE`; at or over `EMAIL_DAILY_LIMIT` it
moves every due row to the next local midnight, otherwise it claims up to 10 due rows `FOR UPDATE SKIP
LOCKED`, sends them `EMAIL_SEND_RATE` a second apart, and records each outcome in the same transaction. A
sent row and a failed row lose `secret_ciphertext` in that statement. A transient failure backs off 1, 5
and 15 minutes and then hourly; the tenth attempt, or any permanent failure, sets `failed_at`. A row whose
secret cannot be opened, whose params no longer decode (a wrong type; a field the binary does not know is
ignored) or which no longer renders fails closed with `secret_unreadable`, `params_unreadable` or
`render_failed`. A row of a template the binary does not send is not its row: the claim, the day's
deferral and the timer all skip it, so it stays pending, secret and attempts intact, for the newer binary
the API and the worker run side by side while a deploy rolls out. A release therefore never removes or
renames a template while rows of it can be pending. The timer is armed only for the earliest pending
`deliver_after` of a known template, so an empty outbox never wakes the database.

**Cancelling.** Disabling an account (T-R5.9b) calls `email.CancelPending(ctx, tx, userID, at)` on the disabling
transaction: every pending row whose `to_user_id` is that account is set to `failed_at = at`,
`last_error_code = 'cancelled'` and `secret_ciphertext = NULL`, so a queued invite or reset link can no longer be
sent and carries no sealed token. The statement claims its rows `FOR UPDATE SKIP LOCKED`: a row a dispatcher
holds in its batch is sent, which is the same as the message having gone a moment before the disable. Enabling the
account again requeues nothing; an Admin who wants the person back sends a new link through Reset. `cancelled`
joins the codes a failed row can carry and is not retried.

**Retention.** The daily housekeeping (T-R5.16, `core/jobs.Housekeep`) deletes, oldest first and 500 at a time,
the rows whose `sent_at` or `failed_at` is more than 30 days old (`email.Retention`). A pending row is never
touched, however old. The delete reads the table in order of the outcome's instant without an index: the table
holds a day's budget of mail a day for 30 days, a few thousand rows at most, and a partial index on `failed_at`
would cost every failure a write for a scan that runs once a day. A pruned row frees its `dedupe_key`: the only
producer today keys on the export id, which never comes round again, but a producer whose key can repeat after 30
days would send again. The app role has full DML on the table (it is not append-only: it is a queue).

**Notification emails (R7).** The notification emails (T-R7.13) and the AI assistant's three (T-R7.23) are
rows whose `params` hold ids only. R5's dispatcher hands each to its template's Preparer just before it
renders, and the Preparer reads what the email says as it is then, or drops a row that is no longer true:
the row is closed with `failed_at` and `last_error_code = 'SKIPPED'`, spends no attempt and is pruned like
any failed row. A submissions digest's params name the papers announced in its bucket (`attemptIds`), which
are the ones it counts. Their dedupe keys begin `email:`:

- Notify's (T-R7.13): `email:flagged:{attempt}:{user}` (plus `:{bucket}`, the Unix time divided by 900 s,
  for a later counted absence on a flagged flexible paper, F1, §67; `FlaggedAgainBucket`),
  `email:extended:{assignment}:{user}:{closesUnix}`,
  `email:ready:{attempt}`, `email:submitted:{assignment}:{user}:{bucketUnix}` (plus `:{attempt}` for a paper
  announced after its bucket's email went), `email:message:{conversation}:{user}:{lastClosedId|first}`,
  `email:shared:{kind}:{resource}:{user}:{minute}`, `email:teacher_changed:{class}:{user}:{minute}`;
- the AI assistant's (T-R7.23): `email:ai_warning:{user}:{month}` (the month's first day, as YYYY-MM-DD),
  `email:ai_request:{request}:{user}`, `email:ai_decision:{request}:{user}`;
- the scheduler's (T-R7.14): `email:due:{assignment}:{student}:{24h|1h}:{closesUnix}`,
  `email:closing:{assignment}:{teacher}:{closesUnix}`, `email:ready:{attempt}` (the key grading's result
  email uses, so a paper is emailed once) and `email:weekly:{teacher}:{isoWeek}`. A reminder or a warning
  names the close, so a close that moves earns them again; plan 77 named keys without the close (O-R7.10).
  A weekly summary's params hold its figures (`weekOf`, the Monday's date as 00:00 UTC, `count`,
  `toGrade`, `flagged`, `classNames`), which the scheduler computes once.

A message email waits ten minutes (`MessageEmailDelay`) and goes only if the thread is still unread at send
time; each message that rides on a waiting email moves it to ten minutes after itself, and the next one waits
30 minutes from the last one sent (`MessageEmailSpacing`). `NOTIFY_EMAIL_EVENTS` turns any event's email off
without a migration, and the scheduler then stops waking for it.

`last_error_code = 'SUPPRESSED'` (T-R7.15) closes a due row whose `lower(btrim(to_address))` is on
`app.email_suppressions` (§65). The dispatcher closes them first, before it claims anything, so a suppressed
row takes no claim slot and no share of the day's budget; like `SKIPPED` it spends no attempt.

## 50. Activity (T-R5.4, DG-54)

**What is recorded, and when.** A password or Google sign-in stamps `last_sign_in_at`, `last_sign_in_method` and
`last_active_at` in one statement after the session's refresh token is stored. It is not part of that
transaction, which holds the user `FOR SHARE`: two sign-ins of one account would each have to upgrade the
lock to write and would wait for each other. A failed stamp is logged and the sign-in goes on. `changePassword`
sets `password_changed_at` in the statement that sets the hash. A temporary password set by someone else does
not, so a student who has never chosen one reads no "Changed …" line.

**What "active" means.** An authenticated request that day. `adapters.Principals.Resolve`, which the permission
gate and the docs gate both call, tells the identity module's `StampActivity` of each user it resolved and did
not find disabled. The collector lets a user through once every five minutes per instance, and again at the
first request of a new local day, and writes what waits every 30 seconds or at 200 entries, only while any
waits, in one transaction: `last_active_at` raised with `greatest`, in user id order so two instances take row
locks in the same order, and the days with `ON CONFLICT DO NOTHING`. A user deleted in between drops out of both
statements. A failed write is logged and its entries dropped, since activity is a statistic and a queue behind a
database that is down only grows. `updated_at` moves with every `last_active_at` write, because the trigger has
no column list; nothing reads it for a user.

**Retention.** The daily housekeeping (T-R5.16) deletes the days older than 400 days, `domain.ActivityDaysKept`,
counted back from the start of the local day in `APP_TIMEZONE`, 500 rows a batch and oldest day first over
`user_activity_days_day_idx`. R5's readers look back 14 days at most, so nothing the product shows is lost;
`last_active_at` on the user is never pruned.

**Status.** `domain.StatusOf` applies DG-54's order: disabled, must change password, never signed in
(`last_sign_in_at IS NULL`), active. The contract's `AccountStatus` is that value, and `listStudents` filters by
it (`accountStatus`, any subset), because the order makes the Status facet's states disjoint and two flags
cannot express every pair of them. `neverSignedIn` is the plain predicate beside `mustChangePassword`.

## 51. The organization's settings (T-R5.5, T-R5.7)

`00130_create_organization_settings.sql` adds `app.organization_settings`, one row for the whole
installation, keyed `id boolean PRIMARY KEY DEFAULT true CHECK (id)` (D-53). The migration inserts
the row, named `Quizzivy`, and revokes `INSERT` and `DELETE` from `quizzivy_app`; the API only
`UPDATE`s it, under `SELECT … FOR UPDATE`, with the `set_updated_at` trigger.

- **Profile.** `name` (1 to 120 after `btrim`), and nullable `short_name` (1 to 40), `website`
  (≤ 200), `contact_email` (3 to 254), `front_desk_phone` (`^[0-9+ ().-]{6,30}$`),
  `front_desk_hours` (≤ 120) and `address` (≤ 300). An optional text that is empty after trimming
  is stored as `NULL`, never as `''`.
- **Logos.** `logo_sha256`, `logo_type` and the `_dark_` pair. A hash is 32 bytes, a type is
  `image/png` or `image/svg+xml`, and each pair is both NULL or both set. The application writes
  only `image/png`; `image/svg+xml` is a reserved value no code writes (D-019), and a row that held
  it would read as no logo. The bytes are not in
  the database: they are objects at `branding/{sha256}.png`, content-addressed, so a key's
  bytes never change and a new logo is a new URL.
- **Sign-in.** `google_sign_in`, `password_sign_in`, `force_password_change` and
  `join_codes_enabled` are `boolean NOT NULL DEFAULT true`; `allowed_google_domains text[] NOT
  NULL DEFAULT '{}'` holds at most 50 lower-case domains and no NULL element; an empty list allows
  every domain. `CHECK (google_sign_in OR password_sign_in)`.
- **Retention.** `keep_answers_months` (12 or 24, NULL for ever), `keep_focus_events_months` (6, 12,
  13 or 24, default 13) and `anonymise_disabled_after_months` (12 or 24, NULL never). T-R5.17a
  applies them; this table only holds the choice.
- **Revision.** `revision integer NOT NULL DEFAULT 1`. A save names the revision it read; the
  `UPDATE` runs only when it is still the stored one, and `revision` goes up by one. `updated_by`
  is `REFERENCES app.users ON DELETE SET NULL`.

**The lockout judgement** is a query over `app.users`, inside the save's transaction, and writes
nothing. An active account (`disabled_at IS NULL`) has a way in under a proposed policy when
password sign-in is on and `password_hash IS NOT NULL`, or when Google sign-in is on, the server
has Google configured and the account has a `user_identities` row for `google` whose
`email_at_link` is in an allowed domain (any domain when the list is empty). A policy is refused
when the actor is among the accounts left with none, or when every active built-in Admin is.
`email_at_link` is the address at the time of linking, not today's; an Admin whose Google address
changed domain since is counted by the domain they linked with, which is the one sign-in checks.

**Audit.** Every save writes `organization.updated` in the same transaction, with `fields`, the
contract paths of what changed, and the new `revision`. No value is in the diff.

**Cache.** Each server keeps the row in memory for at most 30 seconds, refreshed only when something
asks and single-flight, and replaced at once on the server that saved. Another server therefore
serves the old policy for up to 30 seconds after a change, and an idle server never queries.

**Tests.** `organization/domain/tests/settings_test.go` (the validation table),
`organization/application/tests` (revision conflict, the snapshot's reads and refresh, the
logo-in-store check), `organization/repositories/tests` (the constraints, the lockout outcomes and
counts, the concurrent saves, the audit row, the grants), `organization/http/tests` (the public
document's exact keys, the logo headers and caches, the error mapping).

## 52. Data exports (T-R5.15)

`app.data_exports` (00134, D-54) holds one row for each request for the centre's data. An Admin asks, the
worker builds a ZIP of CSV files into the private import bucket at `exports/{id}.zip`, and the requester
fetches it from an app page, up to three times.

**What a row is.** `requested_by` (`ON DELETE CASCADE`), `include_answers`, `status` (`queued`, `running`,
`ready`, `failed`, `expired`), `attempts` (0 to 3, the claims so far), `storage_key` (1 to 200 characters),
`bytes` (above 0), `error_code` (1 to 64 characters), and the instants `created_at`, `started_at` (the
current claim), `completed_at`, `expires_at` (24 hours after `ready`), `downloaded_at` and `downloads`. `ready` requires
`storage_key`, `bytes` and `expires_at`; `failed` requires `error_code`. A read reports a `ready` row past
`expires_at` as `expired`. The daily housekeeping (T-R5.16) makes it true in the table: it deletes the object,
then sets `status = 'expired'` and `storage_key = NULL` on the row, guarded by `status = 'ready' AND expires_at <=
now()` so a second run changes nothing. The row stays, with `bytes`, `expires_at` and `downloads`, for the audit
trail of who asked.

**One at a time.** `data_exports_active_idx` is a unique index on the constant `true` over the rows
`queued` or `running`. A second request inserts into it, fails with `23505` and answers
`EXPORT_IN_PROGRESS`; a finished or failed export leaves the index at once.

**One an hour (D-021).** In the same transaction, before the insert, the request reads the newest row of
`requested_by` with `status <> 'failed'` and `created_at > now() - 1 hour` on `data_exports_requested_by_idx`;
if there is one it answers `RATE_LIMITED` with the seconds until that row is an hour old. A `failed` row never
counts, and a refused request leaves no row, so neither a `409` nor a `429` spends the hour. Two requests of one
actor at once both pass the read, and the active index lets only one insert.

**The claim.** One transaction first fails the `running` row whose lease (30 minutes from `started_at`) has
lapsed and whose `attempts` has reached 3 (`WORKER_INTERRUPTED`), then takes the oldest `queued` row or
lapsed `running` row `FOR UPDATE SKIP LOCKED`, sets `started_at = now()` and adds one to `attempts`. Complete,
fail and release each name the attempt they hold and change the row only while it is `running` under that
attempt, so a worker whose lease was taken changes nothing. Complete also enqueues `data_export_ready` into
`email_outbox` (§49) in the same transaction.

**The fetch (D-024).** `UPDATE … SET downloaded_at = coalesce(downloaded_at, now()), downloads = downloads + 1
WHERE requested_by = $actor AND status = 'ready' AND expires_at > now() AND downloads < 3 RETURNING storage_key`
is the whole check; it signs the address and audits `data_export.downloaded` before it commits, so a failure to
sign counts nothing. `downloads smallint NOT NULL DEFAULT 0` is checked between 0 and 3, and `downloaded_at` keeps
the first fetch. The server cannot tell whether a transfer finished (the browser reads the object from storage),
so a failed transfer may be tried twice more without building another ZIP. Another admin's export finds no row
for them and answers as a missing one.

**Reading the tables.** The worker reads every file in one `REPEATABLE READ`, read-only transaction with a
20-minute statement timeout. Each file's columns are listed in `exports/domain/files.go` and the snapshot
fails a query whose columns differ, so a new column on a table never reaches a file unnoticed. A time is
written as ISO 8601 in UTC and a boolean as `true` or `false`; NULL is an empty cell.

**Tests.** `exports/domain/tests` (the catalogue, vi and en for every column, no secret column names, the
README), `exports/application/worker/tests` (the flow with fakes), `exports/repositories/tests` (the index,
the claim and its races, the lease, the three fetches, the audit rows, the notice, every query's columns),
`server/tests/data_export_flow_test.go` (API, worker and MinIO), `data_export_heap_test.go` (50,000 attempts).

## 53. Set-password links (T-R5.3, D15, DG-05)

`00135_create_set_password_tokens.sql` adds `app.set_password_tokens` (D-55). A link is the way an account
chooses a password without anyone typing one for it: an invite carries a new account's first password, a reset
any later one. The token is 32 random bytes in unpadded base64url; the row keeps `sha256(token)` and nothing
that could be presented. The raw token lives in two places only, the link in the email and the sealed secret
of the outbox row that carries it, which is cleared when the row is sent or fails (§49).

**States.** A link is *usable* while `used_at` and `revoked_at` are NULL, `now < expires_at` and its account is
not disabled. Every other state is one `domain.ErrSetPasswordLinkInvalid`, and the HTTP layer answers it as one
`410 SET_PASSWORD_LINK_INVALID` with one body, so nothing says which state a link is in. A link is revoked by
issuing another to the same account (`RevokeUnused`), using one (`Claim` revokes the account's other unused
links), or disabling the account: `Students.Update` runs the same `revokeUnusedLinks` in the transaction that
sets `disabled_at`, beside the revoke of the refresh families, and the anonymisation command revokes them (§55).
Enabling the account again issues nothing, so a disable then an enable within 24 hours leaves the old link
revoked and an Admin sends a new one through Reset. The lookup's `AccountDisabled` check and the claim's
`disabled_at IS NULL` stay as the second line, for a link issued in the instant before a disable.

**Issuing.** `IssueSetPasswordLink` is a command other commands call with a `domain.LinkTx`, the writes of one
transaction the caller owns: `Recipient`, `RevokeUnused`, `Insert`, `EndSessions`, `Enqueue`, `Audit` and
`AfterCommit`. `repositories.SetPasswordLinks.InTx` begins that transaction for a caller that has none;
`Writes(tx)` returns the same writes over a transaction the caller already holds (T-R5.9a creates the account
in it), and the function that runs what was registered with `AfterCommit`, which the caller runs after its own
commit and never after a rollback. That is where `Principals.Forget` and the dispatcher's wake-up wait, so
neither fires for a transaction that rolled back. `Enqueue` maps the outbox's `ErrNoSecretsKey` to
`domain.ErrSetPasswordUnavailable`, which the HTTP layer answers `501`, as media does without storage. Order
inside the transaction is: read the recipient, revoke unused links, insert the link, (for a reset someone else
asked for) end sessions, enqueue the message, audit.

**Claiming.** `Claim` is one transaction: `UPDATE set_password_tokens SET used_at … WHERE token_hash = $1 AND
used_at IS NULL AND revoked_at IS NULL AND expires_at > $now RETURNING user_id, purpose`; then the account's
password hash, `must_change_password = false`, `password_changed_at` and `session_epoch + 1` (refused, and the
whole claim rolled back, for a disabled account, so a refused claim leaves the link unused); then the account's
other unused links revoked, its refresh tokens revoked, and `user.password_set` written as the account itself
with `{"purpose": …}`. The lock order is the link, then the user, then its refresh tokens, the order issuing
takes them in, so issuing and using links at once cannot deadlock. The caller forgets the principal, reloads the
account and issues the session (`SignInSetPasswordLink`, stamped like any sign-in, §50). A token that is
unknown, used, revoked, expired or for a disabled account is refused by `Find` and `Usable` before the password
is hashed, so an invalid token costs the server no argon2 work.

**Self-service.** `RequestSetPasswordLink` issues a `reset` to the signed-in account with `By` set to itself and
`KeepSessions`, writes `user.password_link_requested` in the same transaction, and ends nothing: the account
asked while signed in on purpose, and using the link ends the other sessions. A Google-only account keeps its
`user_identities` row, since setting a password adds a way in and removes none.

**Not here.** A reset does not clear the account's current password; T-R5.9b's "a link reset clears the
password" belongs to that task.

**Retention.** The daily housekeeping (T-R5.16) deletes a link 30 days after it ended, by being used, revoked or
expiring, whichever came first (`least(used_at, revoked_at, expires_at)`, `domain.SetPasswordLinksKept`), the
earliest first and 500 at a time. A link that can still be used has not ended and is never touched, and a token
whose row is gone is refused as any unknown one is. The batch locks its rows `FOR UPDATE SKIP LOCKED`: a link that
was never revoked is also a target of `RevokeUnused`, and a delete that waited on rows in its own order could
deadlock with it; a locked row is left for the next run. The scan has no index of its own, because the table holds the
links of 30 days; the cascade from `users` keeps using `set_password_tokens_user_idx`. The anonymisation command
revokes a user's unused links (§55) and leaves the rows to this sweep, which removes them 30 days on like any other.

**Tests.** `identity/domain/tests/setpassword_test.go` (token shape, the purposes, the usable states),
`identity/application/tests/set_password_test.go` (every path against fakes: the order of the writes, forgets
after the commit, the policy, a disabled account, an unusable link costs no hash) and
`set_password_db_test.go` (the real repository, the outbox and the app role: hash-only storage, a sealed token,
a reissue revokes, eight concurrent submits set once, expiry at exactly 24 hours, a rolled-back issue leaves no
link, mail or wake-up, issuing and using at once do not deadlock), `identity/http/tests/set_password_test.go`
(byte-identical 410 bodies in both languages, the 200 with its cookie, the 400, 422 and 501 mappings),
`platform/db/tests/set_password_tokens_test.go` (each constraint fires, the cascade and the `SET NULL`) and
`core/router/tests/set_password_limits_test.go` (a class of 40 behind one address, the per-address and
per-token limits, a weak password spends the token's budget, the per-user limit of the request).
`identity/application/tests/prune_set_password_links_test.go` and `prune_set_password_links_db_test.go` (the cutoff
and the limit against a fake store; against Postgres, ten links in every state either side of 30 days, a live link
untouched, the earliest first from rows inserted newest first, the edge to the microsecond, a row another transaction
holds skipped without waiting, and a second run changing nothing).

## 54. User imports (T-R5.14)

`00136_create_user_import_jobs.sql` and `00137_create_user_import_rows.sql` add `app.user_import_jobs` (D-56) and
`app.user_import_rows` (D-57). An Admin uploads a CSV or XLSX file of people; the API reads it, judges every row
against what the Admin may give, and stores the job and the rows that passed in one transaction; the worker then
creates the accounts a few at a time and, for a sheet job, hands the temporary passwords out once.

**Judging a file.** The columns are `full_name` and `email` (required) and `role` and `class` (optional), found in
the header whatever their case or order; any other column is ignored. A header that lacks a required column, or
names one twice, is refused as a whole. Every other rule refuses one cell, so one pass shows everything to correct,
and a row with a refused cell is counted once in `invalidCount` and never stored. The cells are composed (NFC) and the
name's whitespace collapsed before they are judged.

| Code | Field | Meaning |
|---|---|---|
| `REQUIRED`, `TOO_LONG`, `INVALID` | `full_name`, `email` | empty; over 200 characters (254 for an address); a control or invisible character, or an address that is not a bare `local@domain` |
| `FORMULA_LIKE` | `email` | a valid address that starts with a character a spreadsheet reads as a formula (`=`, `+`, `-`, `@`, a tab or carriage return, or a full-width form, after any spaces); the sheet would write it `'+x@…`, which does not sign in (D-039) |
| `DUPLICATE_IN_FILE` | `email` | the address, in any letter case, appeared in an earlier row, whether that row was refused or not |
| `UNKNOWN_ROLE`, `AMBIGUOUS_ROLE` | `role` | no role has that name or key; two roles do (a custom role named like a built-in key) |
| `ROLE_NOT_ALLOWED` | `role` | the role holds a permission the importer lacks (the subset rule of §5) |
| `ROLE_NOT_GIVABLE` | `role` | the Assistant, which no one is given. The plan called this `ROLE_NOT_ASSIGNABLE`; the code generator prefixes a constant that two enums share, and the other is an `ErrorCode`, so the row code has its own name |
| `UNKNOWN_CLASS`, `AMBIGUOUS_CLASS` | `class` | no active class has that name; two do |
| `CLASS_NOT_ALLOWED` | `class` | the importer lacks `scope.all`, or the row's role is not a student target |

A role is named by its built-in key (`student`), its name (`Học viên`; the accents count) or a custom role's name,
compared without case or extra whitespace; empty takes the dialog's default, which is the built-in Student or
Teacher role and one the importer must be able to give, or the whole request is refused `403
TARGET_ROLE_NOT_ALLOWED`. An address that already belongs to an account, of any state, is not refused: its row is
stored settled `skipped_exists`, counted as `existingEmails`, and the account is never changed. A file in which no
row would create an account is refused `422 USER_IMPORT_NOTHING_TO_CREATE`.

**Reading a file.** The format is chosen by the file's first four bytes (`PK\x03\x04` is a workbook), never by its
name or the browser's type. The platform's reader (T-R5.13) takes it under its default limits, 5 MiB, 2,000 rows,
20 columns and 1,000 characters a cell; each of its errors has its own code and a vi/en message that says what to
do, and no message carries the reader's error text, since that can hold up to 64 KiB of the file. One file is held
at a time (a one-slot semaphore), a waiting upload that is cancelled leaves it.

**Creating the job.** `createUserImport` re-reads and re-judges the file; the preview is never trusted. A
`requestId` the caller has used returns that job without reading the file. Otherwise the job and the accepted rows
are inserted in one transaction with `ON CONFLICT (created_by, request_id) DO NOTHING`, so two requests at once
store one job, and `user_import.requested` is audited with the counts and the format, never with the file's names or
addresses. Both deliveries need `SECRETS_KEY` (a link by email and a sheet's passwords are sealed); without it, or
without the import worker, the operations answer `501`. A `sheet` also needs password sign-in on
(`422 PASSWORD_SIGN_IN_DISABLED`).

**Reading a job.** `getUserImport` finds the job by `id` and `created_by`; another user's job is a missing one.
`sheet` is null for an email job and otherwise says whether the sheet can still be downloaded: the job is `done`,
created an account, has not been downloaded and has not passed `sheet_expires_at`.

**Running a job.** The worker claims the oldest `queued` job, or a `running` one whose `started_at` is over 30
minutes old (`ImportLease`), in one statement `FOR UPDATE SKIP LOCKED`, and adds one to `attempts`. A job that has
been claimed three times and is claimable again is failed `WORKER_INTERRUPTED` instead, in the same transaction
that erases its sealed passwords. A run is cut off after 25 minutes (`ImportRunLimit`) and the job goes back to
`queued` with the attempt spent; a shutdown puts it back and takes the attempt away. Every write the worker makes to
a job names the attempt it holds (`status = 'running' AND attempts = $n`), so a worker whose claim was taken over
writes nothing. The rows still `pending` are the work left, so a resumed job needs no state beyond the table.

A batch of 25 rows is one transaction. It locks the job row, locks each role of the batch `FOR SHARE` and compares
its `revision` with the one the worker read the role at (a role edited in between sends the worker to read it again,
three times at most), inserts the account with `ON CONFLICT ((lower(email))) DO NOTHING` (no row back is a
`skipped_exists`), adds the class membership (`joined_via 'admin'`, `added_by` the importer; a class archived since
the job was stored is left out, the account still counts as created and the row forgets the class), issues the invite for an email job,
audits `user.created {role, roleId, delivery, via: import, jobId}` with the importer as the actor, settles the
row and moves `created_count` and `skipped_count`. The batch that makes them reach `total_rows` sets `done`,
`completed_at` and, for a sheet job that created an account, `sheet_expires_at` 24 hours on. The importer is read
again before every batch: a disabled account or one that lost a right fails the job `IMPORTER_NOT_ALLOWED`, and a
sheet that can no longer be sealed or a sign-in policy that turned passwords off fails it `DELIVERY_UNAVAILABLE`.
The accounts made before a failure stay. A failed job's sealed passwords are erased in the transaction that fails
it, so those accounts are reached by a password reset.

**The hand-out sheet.** `POST /admin/user-imports/{id}/sheet` locks the requester's job row `FOR UPDATE`, answers
`SHEET_UNAVAILABLE` (`410`) unless the job is `done`, delivered by `sheet`, created an account, has not been
downloaded and is within `sheet_expires_at`, opens each `created` row's `secret_ciphertext` in `ordinal` order,
sets every ciphertext NULL, sets `sheet_downloaded_at` (`WHERE sheet_downloaded_at IS NULL`, one row, as a second
guard), writes `user_import.sheet_downloaded` (the row count, never a password) and commits, so two requests at once
give the file to one and an unreadable ciphertext leaves the sheet whole. A job with no sealed row left is
`SHEET_UNAVAILABLE` and nothing is written. The role and class names on a line are read at that moment; the class
column is blank for a student the worker did not place in it.

**Erasing what nobody took.** The housekeeping step `import_sheets` (the API's 24-hour tick, D-038) clears
`secret_ciphertext` on the rows of the sheet jobs whose `sheet_expires_at` is at or before the sweep's time and that
were not downloaded, at most a batch of rows at a time, locking each job `FOR UPDATE SKIP LOCKED` so a download in
flight finishes first. It changes nothing else; no index serves it, since the jobs are few.

**Retention.** The rows keep full names and addresses for as long as the job exists, so the daily housekeeping
(T-R5.16, the step `import_jobs`) deletes a job 30 days after `completed_at` (`domain.UserImportsKept`), the earliest
first and 500 at a time, and the `ON DELETE CASCADE` of `user_import_rows.job_id` takes its rows. A job that is
`queued` or `running` has no `completed_at` and is never touched. The accounts, the classes and the audit trail
stay. The job is locked `FOR UPDATE SKIP LOCKED`, the lock `TakeSheet` and `EraseExpiredSheets` take first, so a
download in flight is passed over and left for the next run. No index serves it, since the table holds the jobs of
30 days. The step is attached whether or not the import worker is configured, so a server that turned imports off
still removes what it stored. An account anonymised before its job's 30 days are up keeps its old name and address
in the job's row until then. **Known limit (D-044, #701 QC-H-18, H-19, H-22):** the delete locks the job `SKIP LOCKED`
but not its rows, which a class delete or a user delete locks (their `SET NULL`) in another order, so the prune can wait
for them and, with a class or user delete running in the same moments, be chosen as a deadlock victim (`40P01`); the
step reports it and the next run goes on, and if the delete is the victim its action fails and is repeated. The same
cycle exists between a class delete and a user delete without the prune. If it shows in a production log, delete the
rows first in `(job_id, ordinal)` order with `SKIP LOCKED` and then the empty jobs, and fix the row order of the two
deletes. `getUserImport` and the sheet answer `404` for a removed job, as for any unknown id, which
the Users screen (T-R5.9b) has to read as "no longer kept".

**Tests.** `identity/application/tests/prune_user_imports_test.go` and `prune_user_imports_db_test.go` (the cutoff and
the limit against a fake store; against Postgres, jobs in every state either side of 30 days with their rows, an
open job 60 days old kept, the account an import made untouched, the earliest first from jobs inserted newest first,
the edge to the microsecond, a job another transaction holds skipped without waiting) and
`server/tests/housekeeping_flow_test.go` (the start-up run, also with the import worker off). `identity/domain/tests`
(the rules table, the sniff, the header, the file name), `identity/application/tests/user_imports_db_test.go`
(preview counts, the stored rows and their order, the audit diff, replay, another user's job, nothing to create, the
subset rule, classes, deliveries, 2,000 rows, one file at a time), `identity/http/tests/user_imports_test.go` (the form,
each reader error's code and both languages, no echo of the file), `core/adapters/tests/user_import_tables_test.go`,
`platform/email/tests/budget_test.go`, `server/tests/user_import_api_flow_test.go` (the real router: 401, 403, 413,
422, 501, the rate limit). The worker and the sheet: `identity/application/tests/user_import_worker_db_test.go`
(batches, the lease and its loss, the third claim, each failure code, a role edited in between, an archived class,
the sheet's single use) and `server/tests/user_import_flow_test.go` (the router and the worker runner together).

## 55. The maintenance role and the retention sweep (T-R5.17a, D16)

`00139_grant_maintenance_role.sql` gives `quizzivy_maintenance` what `cmd/maintenance` uses and nothing else (D-60).
`scripts/provision-db.sh` creates the role (`LOGIN NOSUPERUSER NOCREATEDB NOCREATEROLE CONNECTION LIMIT 2`,
password from `QUIZZIVY_MAINTENANCE_PASSWORD`) and grants it `CONNECT`, as it does the other two. On a database
that is not local it sets that password and no other, and grants no `CREATEDB`; a local run keeps the development
defaults. The migration
fails when the role is missing, so there is no conditional grant. The role owns nothing, creates nothing, has
no privilege on a sequence (an identity column's insert needs none) and none on `ai_usage_ledger`, and holds
`INSERT` alone on `audit_log` and no `UPDATE` or `TRUNCATE` on `attempt_events`. It holds `USAGE` on schema `app`
and on schema `public`, the second because `app.immutable_unaccent` calls `public.unaccent` and the trigram
indexes on a user's name and email call it on every write: `scripts/provision-db.sh` denies `public` to
everyone else, and the first role-world run of the accounts step failed on exactly that. It has no `CREATE`
anywhere. Down revokes every grant the role holds in the schema, the sequences and `USAGE` on both schemas. The `CONNECTION LIMIT` is cluster-wide, so
the command's pool is capped at two and the tests that connect as the role do not run at the same time.

**Which answers are due (D-035).** `shared/retention.EndedBefore` over `AttemptJoins` reads an attempt's own
student's close, `greatest(least(closed_at, closes_at), assignment_student_overrides.closes_at)`
(`schedule.CloseOf("o")`), so an assignment reopened for one student does not lose that student's answers while it
is open to them. The events step reads the same close (`retention.ClosedBefore`, D-041): the 00029 command read
`coalesce(closed_at, closes_at)` on the assignment alone, which predates R4's per-student closes (00101), so it was a
rule nobody had revisited and not a decision, and two steps that disagree about when an assignment closed would be
harder to explain than one. The step pages by `(received_at, id)` on `attempt_events_retention_idx`, each batch
starting after the last event the one before took, so events an extension keeps alive are read once and not again by
every later batch (QC-RS-19: 150,000 held events cost the unpaged step 5 minutes 41 seconds for 446,900 events, and 7
seconds paged).

**The guard on `app.users` (D-042).** The role's `UPDATE` on the identity columns is what anonymising needs and is also
what a leaked credential would use to take an account over. `app.users_maintenance_guard()` is a `SECURITY INVOKER`
trigger function with a pinned `search_path`, no `EXECUTE` for `PUBLIC`, fired `BEFORE UPDATE FOR EACH ROW WHEN
(current_user = 'quizzivy_maintenance')`; it raises `42501` unless the new row is anonymised:
`email = 'anonymous-' || id || '@anonymous.invalid'`, `password_hash IS NULL`, `must_change_password = false`,
`disabled_at IS NOT NULL`, and `phone`, `avatar_key` and `display_name` NULL. That is exactly what the anonymise
statement writes and all it writes (`full_name` is a name, not a credential, and is not pinned). The role holds no
`INSERT` on `user_identities` or `set_password_tokens`, so it cannot reopen an anonymised row. Every other role pays one
`current_user` test. Which accounts may be anonymised is not the trigger's rule: the sweep and `anonymize-user`
skip an account that owns classes or content (`ownsContent`, which reads the six owner columns the role holds
`SELECT` on) or has an attempt in progress, and `users_last_admin` refuses the last active Admin. The credential can
therefore anonymise any other account by direct SQL, a teacher's included, and [`operations.md`](Setup-Operations) states that among the
costs of a leak (QC-RS-17; the owner chose on 2026-10-16 not to enforce the owner rule in the trigger).
Anonymisation clears `users.avatar_key` and does not delete the photo object, which T-R5.16's housekeeping removes
for anonymised accounts (`email = 'anonymous-' || id || '@anonymous.invalid'`, §56).

| Table | Privilege | Columns | Used by |
|---|---|---|---|
| `organization_settings` | `SELECT` | the three retention columns | the sweep, `retain-integrity` |
| `attempts` | `SELECT`, `UPDATE` | `id, assignment_id, student_id, status, submitted_at, deadline_at`; `deadline_at` | the sweep and `anonymize-user` read; `window-schedule` extends |
| `assignments` | `SELECT`, `UPDATE` | `id, created_by, published_at, closed_at, closes_at`, and `mode` since `00174` (§67); `closes_at` | the same; `window-schedule` reads `mode` |
| `assignment_student_overrides` | `SELECT`, `UPDATE` | `assignment_id, student_id, closes_at`; `closes_at` | the answers and events steps read a student's own close; `window-schedule` (T-R4.12b) extends |
| `attempt_answers` | `SELECT`, `UPDATE` | `attempt_id, question_id, payload`; `payload` | the answers step |
| `attempt_events` | `SELECT`, `DELETE` | `id, attempt_id, received_at` | the events step |
| `users` | `SELECT`, `UPDATE` | `id, email, full_name, display_name, role_id, disabled_at`; `email, full_name, display_name, phone, avatar_key, password_hash, must_change_password, disabled_at` | the accounts step |
| `student_like_roles`, `roles`, `role_permissions` | `SELECT` | all | the placeholder name; the AI status read |
| `user_identities`, `refresh_tokens` | `SELECT (user_id)`, `DELETE` | | the accounts step |
| `set_password_tokens` | `SELECT`, `UPDATE` | `user_id, used_at, revoked_at`; `revoked_at` | the accounts step revokes unused links |
| `notifications` | `SELECT`, `INSERT`, `UPDATE`, `DELETE` | `id, user_id, kind, params, target, dedupe_key`; `user_id, kind, params, target, dedupe_key`; `kind, params, target, read_at` | the accounts step deletes; the AI commands upsert |
| `notification_preferences` | `SELECT` | `user_id, event, in_app` | the AI commands' notices |
| `classes`, `tests`, `questions`, `question_groups`, `media_assets` | `SELECT (teacher_id)` or `(owner_id)` | | the owner check |
| `audit_log` | `INSERT` | all | every command |
| `maintenance_windows` | `SELECT`, `INSERT`, `UPDATE` | all; `starts_at, ends_at`; `ends_at, cancelled_at` | the window commands |
| `class_join_codes` | `SELECT`, `UPDATE` | `id, class_id, revoked_at, code_ciphertext, key_id, lookup_scheme`; `code_hash, code_ciphertext, key_id` | `rekey-join-codes` |
| `ai_credit_periods`, `ai_teacher_credits` | `SELECT`, `INSERT`, `UPDATE` | all | `ai-credits` |
| `ai_settings`, `ai_credit_requests` | `SELECT`, `UPDATE` | all | `ai-credits` |
| `ai_reservations` | `SELECT`, `DELETE` | all | `ai-reservations-sweep` |

`platform/db/tests/privileges_test.go` reads the role's effective column privileges from the catalogue and
compares them with its own list (`maintenanceGrants`), which this table mirrors, in both directions: a grant nothing uses fails as surely as a missing one.

**What column privileges cost the SQL.** `FOR UPDATE` and `FOR SHARE` need `UPDATE` on the table, so a row is
locked only where the role holds it; `RETURNING col` needs `SELECT` on `col`, so a data-modifying CTE that feeds
`audit_log` returns nothing the role cannot read (`RETURNING 1`, or no `RETURNING`, needs none); and
`ON CONFLICT … DO UPDATE` needs `SELECT` on its inference columns and on every `EXCLUDED` column it reads. A
missing grant on `notifications` is not an error to the AI commands: `cqrs.Announce` swallows a notice's
failure, so the teacher was simply not told, and the role test asserts that the notification exists.

**Settings to cutoffs.** `keep_answers_months`, `keep_focus_events_months` and
`anonymise_disabled_after_months` (§51) become `(now() at time zone 'UTC' - N months) at time zone 'UTC'`,
read once per step, and every comparison is a strict `<`. A row exactly at the cutoff stays.

**Answers.** An attempt is eligible when it has ended, `status IN ('submitted', 'timed_out', 'graded',
'voided')`, `coalesce(submitted_at, deadline_at)` is before the cutoff (a voided attempt that was never submitted
ends at its deadline) and the close of its assignment for its student, `schedule.CloseOf("o")` (`greatest(least(closed_at,
closes_at), override.closes_at)`), is too. The rule
is `shared/retention.EndedBefore`, which the sweep, its dry run and the settings page's impact count (T-R5.17b)
all build their SQL from, and the statuses are listed so that a status added later has to be considered. An
attempt in progress is never eligible, however overdue, because the lazy close that ends it scores it from the
stored answers; the report counts those as `overdueInProgress` (`OverdueInProgressBefore`). Each eligible
answer whose `payload` is not already `{"removed": true}` gets that payload (D-61); the scores, comments and grader stay. A batch
is `-batch` attempts picked by id after the last one (a keyset, not an offset), their answers locked
`FOR UPDATE OF x SKIP LOCKED`, and one `retention.answers_removed {cutoff, attempts, answers, databaseRole}`
entry for the batch when it removed any. An answer row another transaction holds is skipped and taken by the next run.

**Events.** `RetainEvents` with `keep_focus_events_months`: an event is eligible when `received_at` is before the cutoff
and the assignment has closed for the attempt's student before it (`retention.ClosedBefore`, the same close as the
answers, D-041). At the default 13 it deletes what 00029's command deleted except the events of a student whose
extension is still open. A batch is `-batch` events in `(received_at, id)` order, and one `integrity.retained` entry
for the batch.

**Accounts.** A user disabled before the cutoff, not already anonymous (`email = 'anonymous-' || id ||
'@anonymous.invalid'`), is anonymised unless they own a class, a test, a question, a group, a media asset or an
assignment, or have an attempt in progress. Owners and the in-progress are counted in the report, not touched.
`users.created_by` is not read: an Admin reaches an account they created through the Users directory.
The statement is one data-modifying CTE per batch: it deletes the notifications whose `params` hold the user's
full or display name as a value (the names are a `MATERIALIZED` set the notifications are joined to; written as
`= ANY(array)` inside a correlated `EXISTS`, the planner re-aggregated the 500 users' names for every
notification and a batch took 256 seconds over 50,000 notifications, where the join takes 0.4), the Google link and the refresh tokens, revokes the unused set-password links
(`revoked_at = now()` where `user_id` matches and `used_at` and `revoked_at` are NULL, the statement a disable
runs, so §53's states stay true and the role needs no `DELETE` there), rewrites the user, and writes
`user.anonymized` for each. The student placeholder name is for a user whose role is in `student_like_roles`,
"Người dùng đã ẩn danh" for any other. `anonymize-user` runs the same statement for one id on request, without
the cutoff, and refuses an owner or an attempt in progress; the `users_last_admin` trigger refuses the last
active Admin, because anonymising disables the account.

**Audit.** Every sweep entry has `actor_user_id` NULL and `databaseRole` in its diff, so the log shows which
credential did it. `attempt_answers` is an All-only entity in the audit console (`audit/domain/categories.go`), so only the All tab
lists it.

**Tests.** `core/maintenance/tests/retention_test.go` runs each step at, just before and just after its cutoff
in two worlds, one transaction on a shared scratch database as the owner and one scratch database per test with
the role's own pool, so a missing grant fails a test and not production. The defaults touch no answer and no
account; owners and in-progress attempts are skipped; a notification naming an anonymised user is gone; a second
run changes nothing; a dry run writes nothing and runs read-only; and every audit entry has a NULL actor.
`role_test.go` runs the window commands, `rekey-join-codes`, the AI commands and `retain-integrity` as the role.
A scratch database is created by the migrate role (`CREATEDB`, `scripts/provision-db.sh`), migrated, and dropped
with the test; `TEST_MAINTENANCE_DATABASE_URL` names the role, and in CI its absence fails the test.

## 56. Photo objects of anonymised accounts (T-R5.16, D-050)

`app.avatar_sweeps` (`00140_create_avatar_sweeps.sql`, D-59) holds one row for each anonymised account whose
objects under `avatars/{user_id}/` the daily housekeeping has deleted: `user_id uuid PRIMARY KEY REFERENCES
app.users(id) ON DELETE CASCADE` and `swept_at timestamptz NOT NULL`. The app role may read and add rows and
cannot change or delete one; the row goes with the account. Down drops the table (`IF EXISTS`).

**Which accounts are due.** `repositories.AvatarSweeps.Due` reads the accounts in the shape anonymisation leaves
(`core/maintenance/anonymize.go`, and what `users_maintenance_guard` requires of the maintenance role's writes):
`email = 'anonymous-' || id || '@anonymous.invalid'`, `disabled_at IS NOT NULL` and `avatar_key IS NULL`, with no
row here, in id order, at most `limit`. An account re-enabled or given a photo again is not due. The read is a scan of
`users` with an anti-join on this table's key; no index serves the predicate, which costs little at a centre's size.

**Marking.** `identity.SweepAvatarObjects` deletes every object under the account's prefix first and then
`INSERT … ON CONFLICT (user_id) DO NOTHING`, so a second machine that swept the same account keeps the first mark,
and an account whose objects could not be listed or deleted has no row and is tried at the next run. A server
without media storage has no step, so it writes no row and a bucket configured later still finds every account. A
photo written under a marked account's prefix later is not removed (anonymisation leaves no way to write one).

## 57. Usage limits, link expiry and over-limit import rows (CR-002, D-060, v0.12.2)

**`00142_add_organization_limits.sql`** adds ten nullable columns to the one-row `app.organization_settings`:
`limit_seats` and `limit_teachers` (`integer`, 1 to 1,000,000), `limit_storage_bytes`,
`limit_media_per_teacher_bytes`, `limit_import_bytes`, `limit_import_per_teacher_bytes` and
`limit_database_bytes` (`bigint`, 1 MiB to 1 PiB), `limit_emails_per_day` (`integer`, 1 to 100,000),
`limit_emails_per_month` (`integer`, 1 to 10,000,000) and `warn_at_percent` (`smallint`, 50 to 100), each
with a named CHECK on that range. `NULL` is "not set": the reader (`shared/limits.Read`) takes the deploy
variable when one is set, else the hosting plan's constant, and for seats and teachers no limit. There is no
0 sentinel. The app role already holds `UPDATE` on the row, so no grant changes. Down drops the columns.

**`00143_add_email_outbox_expires_at.sql`** adds `email_outbox.expires_at timestamptz`, set at enqueue for the
templates whose link expires (invite, sign-in invite, password reset, export ready) and `NULL` for the rest.
Dispatch fails a waiting row whose `expires_at` has passed with `last_error_code = 'expired'` and
`secret_ciphertext = NULL`, `FOR UPDATE SKIP LOCKED`, before it claims what to send. It also adds
`email_outbox.held_by text` (`CHECK IN ('day', 'month')`, and `NULL` on a sent row): the cap that deferred
the row, set by the deferral and cleared when dispatch, with both budgets left, releases it ahead of newer
mail (D-061). A held row that expires keeps it, which is what the Overview's `email_expired` row counts.
Down drops both columns.

**`00144_add_user_import_over_limit.sql`** adds `user_import_rows.outcome = 'skipped_limit'` for a row the
seat or teacher limit refused when the job ran, and `user_import_jobs.over_limit_count smallint NOT NULL
DEFAULT 0`, with the count and done checks widened so that created, skipped and over-limit rows together
reach `total_rows`. Down folds the over-limit rows back into `skipped_exists` and the skipped count first, so
it never fails on data the release wrote.

**Counting.** Seats are `app.users` rows with `disabled_at IS NULL` (an anonymised account is always disabled); teachers are
those whose role holds a key under `content.`, `teaching.` or `people.students.` (D-052's teacher
workspace), one SQL predicate (`limits.TeacherRole`) used by the guards and by `GET /admin/usage`. While a
limit is set, a guard takes `pg_advisory_xact_lock(73819, 45)` for accounts or `(73819, 46)` for storage
before it counts, in the transaction of the write, so two writes cannot both take the last place.

## 58. Question types, "choose N" and word limits (T-R6.1a)

R6 adds three types and two rules to the question bank and its frozen copy. Every change is additive, so the
v0.12.0 binary keeps writing with its own column lists (`TestTheV0120WritesStillInsert`).

**`00145_add_question_types.sql`** adds `tfng`, `matching` and `essay` to `app.question_type` with
`ADD VALUE IF NOT EXISTS`. They are enum values rather than a `text` column because `type` already is the enum:
`questions_type_id_idx`, every CHECK and every repository compare it as one, and a second column would be a
second source of truth. A value added in a transaction cannot be used before that transaction commits, so no
statement in the file names one, and every CHECK that does is in a later file. The Down refuses while a question or
version question uses one of them and otherwise leaves them in place (D-62): PostgreSQL cannot drop an enum value,
and rebuilding the type fails on the CHECKs that compare `type`. `IF NOT EXISTS` is what lets the up after that
Down run.

- `tfng` is True / False / Not given: three `question_options` in fixed order with exactly one correct, answered
  with the `choice` shape and marked by the choice rule (plan 76). The three-option shape is the application's
  rule, enforced by the bank's validation (T-R6.3), not by a CHECK.
- `matching` reuses `question_options` as its choice list and adds items (T-R6.1b).
- `essay` is a written answer scored on a band (T-R6.1b).

**`00146_add_question_select_count.sql`** and **`00147_add_question_max_words.sql`** add `select_count smallint`
and `max_words smallint` to `questions` and `test_version_questions` (D-63):

- `CHECK (select_count IS NULL OR (type = 'multiple_choice' AND select_count BETWEEN 2 AND 7))`. NULL is a plain
  multiple choice, all or nothing; N is "choose exactly N", marked per correct pick.
- `CHECK (max_words IS NULL OR (type = 'short_answer' AND max_words BETWEEN 1 AND 100))`. NULL is no limit. The
  limit is advice: the server stores what was typed, and the grader sees the over-limit badge.

Both tables hold rows, so each CHECK is added `NOT VALID` and then validated, the pattern every populated table
gets (§13). Each file runs in one transaction, so the `ADD COLUMN`'s `ACCESS EXCLUSIVE` lock is held through the
`VALIDATE`: the pattern buys no weaker lock here, and the scan reads a centre's bank, where the column is NULL on
every row. It keeps the two steps apart, so the rehearsal on a branch of the previous database times each, and it is already the shape a table too
large to scan under that lock would need, split across two files. Each file sets `lock_timeout = '5s'` in its Up and
its Down, so a lock it cannot get fails the deploy at once, to be run again, rather than queueing every writer behind it (as
`00103` does). The Downs refuse while either table holds a value, since an older binary would mark a choose-N
question all or nothing and the rule cannot be rebuilt once the column goes, as `00145` refuses for the types; with
no value they drop the columns.

**`00148_allow_essay_sample_answer.sql`** replaces `questions_sample_answer_only_short_answer` with
`questions_sample_answer_only_written`, `CHECK (sample_answer IS NULL OR type IN ('short_answer', 'essay'))`, added
`NOT VALID` and validated before the old rule is dropped, so no moment has neither (D-64). `test_version_questions`
has no such rule and gains none. The Down refuses while an essay has a sample answer and otherwise restores the
original the same way.

**`00149_allow_fixed_order_for_tfng_and_matching.sql`** widens 00035's `questions_context_option_order` to
`CHECK (context_option_order IS DISTINCT FROM 'fixed' OR type IN ('single_choice', 'multiple_choice', 'true_false',
'tfng', 'matching'))` (D-64). A True / False / Not given question's three options are never shuffled, and matching's
choices keep the order their keys name, so a group member of either type stores `fixed`; `shuffle` would record an
order nobody applies. An essay has no options and stays out. The rule keeps its name: it is dropped and added in one
`ALTER TABLE`, `NOT VALID`, then validated. The Down refuses while a `tfng` or `matching` member keeps `fixed` and
otherwise restores the original. Group members' frozen copy (`test_version_group_members.option_order`) has no
type rule and needs none.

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

_Part 3 of 4 of [20 — Data Model](Plan-20-Data-Model) · [Previous](Plan-20-Data-Model-Part-2) · [Next](Plan-20-Data-Model-Part-4)_


---
<sub>Generated from [`docs/plan/20-data-model.md`](https://github.com/Quizzivy/docs/blob/develop/docs/plan/20-data-model.md) in Quizzivy/docs. Edit that file in its repository; changes made on this page are overwritten.</sub>
<!-- generated by scripts/wiki/build.py; edit the source file in the repository -->
