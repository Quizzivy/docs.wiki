_Part 1 of 4 of [20 — Data Model](Plan-20-Data-Model) · [Next](Plan-20-Data-Model-Part-2)_

# 20 — Data Model

Full DDL for every table in §13, expanded from the sketches. Every foreign key
has a decided `ON DELETE`, every index has a reason, and every deviation from the
§13.3 sketch is flagged with `[D-nn]` and justified in §12 of this document.

Governed by the `postgres-best-practices` skill (schema-design, indexing)
and the PostgreSQL 18 docs (§13.1). PG18-specific constructs cite their docs
section. Verified behaviour is recorded in [`00-overview.md`](Plan-00-Overview) §1.

**Target: PostgreSQL 18.** `uuidv7()` and virtual generated columns have no
fallback on 16/17; this schema does not degrade, it fails to create.

---

## 1. Provisioning (outside migrations)

Roles cannot be created by the migration role, so they are provisioned by the
compose `initdb` script locally and by a documented runbook step in production:

```sql
CREATE ROLE quizzivy_migrate LOGIN PASSWORD :'migrate_pw';
CREATE ROLE quizzivy_app     LOGIN PASSWORD :'app_pw';
CREATE DATABASE quizzivy OWNER quizzivy_migrate;
GRANT CONNECT ON DATABASE quizzivy TO quizzivy_app;
```

`quizzivy_migrate` owns the schema and runs `goose`. `quizzivy_app` is what the
API connects as and never owns anything (§13.5). `pg_trgm` is a trusted extension
in PG13+, so `quizzivy_migrate` can install it without superuser.

Since R5 a third role, `quizzivy_maintenance` (`LOGIN`, `CONNECTION LIMIT 2`), is
what `cmd/maintenance` connects as (`MAINTENANCE_DATABASE_URL`). All three are
created by `scripts/provision-db.sh`, which the compose `initdb` hook runs too, and
the new one gets `CONNECT` like the app role; `00139` grants it the columns its
commands use and fails when it is missing (§55, D-60).

---

## 2. Foundations

### `00001_create_schema_and_extensions.sql`

```sql
CREATE SCHEMA app;

CREATE EXTENSION IF NOT EXISTS pg_trgm;    -- questions_prompt_trgm_idx [D-11]
CREATE EXTENSION IF NOT EXISTS unaccent;   -- Vietnamese search        [D-11]

-- unaccent() is STABLE in PG18 -- BOTH the one-argument and the two-argument
-- form; verified on 18.6. Postgres therefore refuses it in an index expression
-- ("functions in index expression must be marked IMMUTABLE"). This wrapper pins
-- the dictionary and asserts immutability, which is the standard workaround.
--
-- The assertion is a deliberate white lie: if the unaccent dictionary file ever
-- changes, every index built on this function must be REINDEXed. That is an
-- accepted trade-off and is why the dictionary is named explicitly.
CREATE FUNCTION app.immutable_unaccent(text) RETURNS text
  LANGUAGE sql IMMUTABLE PARALLEL SAFE STRICT AS
  $fn$ SELECT public.unaccent('public.unaccent'::regdictionary, $1) $fn$;

-- Documentation only: this has been the default since PG15. Kept so the
-- intent in spec §13.2 is visible in the schema history.
REVOKE CREATE ON SCHEMA public FROM PUBLIC;
```

Both extensions are *trusted* in PG13+, so `quizzivy_migrate` can install them
without superuser.

### `00002_create_enums.sql`

Enums where the set is genuinely closed (§13.2). Adding a value is easy;
removing one is not, so anything that might grow is `text` with a `CHECK`, or a
lookup table.

```sql
CREATE TYPE app.user_role        AS ENUM ('admin','student');
CREATE TYPE app.test_status      AS ENUM ('draft','published','archived');
CREATE TYPE app.question_type    AS ENUM ('single_choice','multiple_choice',
                                          'true_false','fill_blank','short_answer');
CREATE TYPE app.attempt_status   AS ENUM ('in_progress','submitted','timed_out',
                                          'graded','voided');
CREATE TYPE app.media_kind       AS ENUM ('image','audio');
CREATE TYPE app.join_source      AS ENUM ('admin','join_code');
CREATE TYPE app.integrity_action AS ENUM ('warn','flag','auto_submit');   -- [D-15]
```

`integrity_action` is new — §7's `IntegrityPolicy.onLimitExceeded` is a closed
three-value set and belongs in the type system, not a `CHECK`.

**`attempt_events.kind` is deliberately not an enum.** §10.1's list looks closed,
but an append-only telemetry log reliably gains kinds, and each new one would be
a migration plus a deploy-ordering problem for a value that is never joined on.
Constrained by length only.

### `00003_create_updated_at_trigger.sql`

`updated_at` via trigger, never application code (§13.2). One function, reused.

```sql
CREATE FUNCTION app.set_updated_at() RETURNS trigger
LANGUAGE plpgsql AS $fn$
BEGIN
  NEW.updated_at := now();
  RETURN NEW;
END;
$fn$;
```

Applied to `users`, `classes`, `questions`, `tests`, `assignments`,
`attempt_answers` — every table with an `updated_at` column. Version and event
tables are immutable or append-only and have none.

---

## 3. Identity

### `00004_create_users.sql`

```sql
CREATE TABLE app.users (
  id                   uuid PRIMARY KEY DEFAULT uuidv7(),
  email                text NOT NULL CHECK (length(email) BETWEEN 3 AND 254),
  full_name            text NOT NULL CHECK (length(full_name) BETWEEN 1 AND 200),
  role                 app.user_role NOT NULL DEFAULT 'student',
  password_hash        text,                  -- NULL = Google-only account
  must_change_password boolean NOT NULL DEFAULT false,
  disabled_at          timestamptz,
  created_at           timestamptz NOT NULL DEFAULT now(),
  updated_at           timestamptz NOT NULL DEFAULT now(),

  CONSTRAINT users_must_change_needs_password
    CHECK (NOT must_change_password OR password_hash IS NOT NULL)   -- [D-16]
);

CREATE UNIQUE INDEX users_email_lower_key ON app.users (lower(email));
CREATE INDEX users_role_active_idx ON app.users (role) WHERE disabled_at IS NULL;

CREATE TRIGGER users_set_updated_at BEFORE UPDATE ON app.users
  FOR EACH ROW EXECUTE FUNCTION app.set_updated_at();
```

- `text` with a length `CHECK` over `varchar(n)`, per the schema-design reference:
  `varchar(n)` gives no performance benefit and makes future changes harder. 254
  is the RFC 5321 address limit.
- `users_email_lower_key` is the §13.3 sketch, unchanged. Case-insensitive
  uniqueness must be an expression index — a plain `UNIQUE (email)` would let
  `A@x.com` and `a@x.com` coexist and break §5.1's linking rule.
- `users_must_change_needs_password` encodes §5.4's "Google-only users never hit
  `/change-password`" as a constraint rather than a convention.
- `users_role_active_idx` serves §8's active-student count. Tiny table; it exists
  so the dashboard query is not a repeated seq scan, not because it is hot.

### `00004` (cont.) — `user_identities`

```sql
CREATE TABLE app.user_identities (
  id               uuid PRIMARY KEY DEFAULT uuidv7(),
  user_id          uuid NOT NULL REFERENCES app.users(id) ON DELETE CASCADE,
  provider         text NOT NULL CHECK (provider IN ('google')),
  provider_user_id text NOT NULL,             -- Google `sub`, immutable
  email_at_link    text NOT NULL,
  created_at       timestamptz NOT NULL DEFAULT now(),

  UNIQUE (provider, provider_user_id),
  UNIQUE (user_id, provider)                  -- [D-08]
);
```

- `ON DELETE CASCADE`: an identity is a true owned child of a user — meaningless
  without it, and never referenced elsewhere.
- `UNIQUE (provider, provider_user_id)` is §5.3 step 4's "identity exists → log
  in" lookup and prevents one Google account reaching two users.
- `UNIQUE (user_id, provider)` is new. §15's `DELETE /auth/google/link` and §7's
  `linkedProviders` both assume at most one Google identity per user; without it
  "unlink Google" is ambiguous.
- **The §13.3 sketch's `CREATE INDEX ON (user_id)` is dropped** — it is now the
  redundant prefix of `UNIQUE (user_id, provider)`. The indexing reference is
  explicit: avoid redundant single-column indexes when a composite exists.
- `provider` stays `text + CHECK` rather than an enum: a second provider is a
  plausible v2 change and `ALTER TYPE` in a deploy is worse than `ALTER TABLE`.

### `00005_create_refresh_tokens.sql`

§13.5 specifies the columns in prose only. Full DDL:

```sql
CREATE TABLE app.refresh_tokens (
  id          uuid PRIMARY KEY DEFAULT uuidv7(),
  user_id     uuid NOT NULL REFERENCES app.users(id) ON DELETE CASCADE,
  family_id   uuid NOT NULL,
  token_hash  bytea NOT NULL UNIQUE CHECK (length(token_hash) = 32),
  issued_at   timestamptz NOT NULL DEFAULT now(),
  expires_at  timestamptz NOT NULL,
  revoked_at  timestamptz,
  replaced_by uuid REFERENCES app.refresh_tokens(id) ON DELETE SET NULL,
  user_agent  text,
  ip          inet,                                                 -- [D-10]

  CHECK (expires_at > issued_at)
);

CREATE INDEX refresh_tokens_family_idx ON app.refresh_tokens (family_id);
CREATE INDEX refresh_tokens_user_live_idx
  ON app.refresh_tokens (user_id) WHERE revoked_at IS NULL;
CREATE INDEX refresh_tokens_expiry_idx
  ON app.refresh_tokens (expires_at) WHERE revoked_at IS NULL;
```

- `token_hash bytea` with a length check — SHA-256 is exactly 32 bytes, so a
  wrong-length value is a bug caught at write time. Lookup is by hash and the
  comparison is constant-time in Go, per §13.5.
- `family_id` is the rotation chain. §5.2's reuse detection is
  `UPDATE … SET revoked_at = now() WHERE family_id = $1`, which is why
  `refresh_tokens_family_idx` exists and is not optional.
- `replaced_by` `ON DELETE SET NULL`: rows are pruned by expiry, and a pruned
  predecessor must not cascade-delete a live successor.
- `refresh_tokens_expiry_idx` is the cleanup job's index. Partial on
  `revoked_at IS NULL` because revoked rows are deleted by family, not by expiry.
- `ip inet` not `text`: `inet` validates, normalizes IPv6, and supports subnet
  containment if abuse investigation ever needs it. Same for `audit_log.ip`.

---

## 4. Classes and join codes (§6)

### `00006_create_classes.sql`

```sql
CREATE TABLE app.classes (
  id                uuid PRIMARY KEY DEFAULT uuidv7(),
  name              text NOT NULL CHECK (length(name) BETWEEN 1 AND 120),
  description       text,
  self_join_enabled boolean NOT NULL DEFAULT true,
  created_at        timestamptz NOT NULL DEFAULT now(),
  updated_at        timestamptz NOT NULL DEFAULT now()
);

CREATE TRIGGER classes_set_updated_at BEFORE UPDATE ON app.classes
  FOR EACH ROW EXECUTE FUNCTION app.set_updated_at();
```

No index beyond the PK. There will be single-digit classes; §8's list is a seq
scan and that is the correct plan.

R4 adds `schedule_label` and `room` (T-R4.18, D-39, §41).

### `00006` (cont.) — `class_join_codes`

```sql
CREATE TABLE app.class_join_codes (
  id         uuid PRIMARY KEY DEFAULT uuidv7(),
  class_id   uuid NOT NULL REFERENCES app.classes(id) ON DELETE CASCADE,
  code_hash  bytea NOT NULL UNIQUE CHECK (length(code_hash) = 32),
  code_hint  text NOT NULL CHECK (length(code_hint) = 4),
  expires_at timestamptz NOT NULL,
  max_uses   integer CHECK (max_uses IS NULL OR max_uses > 0),
  uses_count integer NOT NULL DEFAULT 0 CHECK (uses_count >= 0),
  revoked_at timestamptz,
  created_by uuid NOT NULL REFERENCES app.users(id) ON DELETE RESTRICT,
  created_at timestamptz NOT NULL DEFAULT now(),

  CHECK (expires_at > created_at),                                  -- [D-09]
  CHECK (max_uses IS NULL OR uses_count <= max_uses)                -- [D-09]
);

CREATE UNIQUE INDEX class_join_codes_one_active
  ON app.class_join_codes (class_id) WHERE revoked_at IS NULL;
```

- `code_hash` is the only lookup path, through its `UNIQUE` index. A typed code
  is looked up as `code_hash = ANY(candidates)`, and revocation, expiry and
  uses are judged on the row found (§33). The plaintext code is never stored
  (§13.3). From `00078` a new code is also sealed under a key the database
  never holds (D-27), so a dump does not hand it over; a legacy row's SHA-256
  still does, in 2^20 guesses, but no legacy row is live: the start-up rotation
  of v0.10.0 revoked the live ones, `00141` the expired ones, and since R5 no
  lookup reads a legacy hash (§33, T-R5.1).
- **The exhaustion check is in the database**, not only in the handler. §6.5
  treats the code as a bearer secret; a `uses_count > max_uses` row is a silent
  policy failure and this makes it impossible.
- `class_join_codes_one_active` is §13.3's, unchanged. Note what it does *not*
  say: an **expired** code still satisfies `revoked_at IS NULL` and so still
  occupies the active slot. That matches §6.1 — only rotation revokes — and means
  rotation must revoke before inserting, inside one transaction.
- `created_by ON DELETE RESTRICT`: the audit trail for who issued a bearer secret
  must not be erasable by deleting a user.
- No separate `(class_id)` index. The partial unique covers the only hot lookup
  (the class's active code) and per §13.6 B-tree skip scan is left passive rather
  than adding prefix indexes preemptively.

### `00007_create_class_members.sql`

```sql
CREATE TABLE app.class_members (
  class_id     uuid NOT NULL REFERENCES app.classes(id) ON DELETE CASCADE,
  user_id      uuid NOT NULL REFERENCES app.users(id) ON DELETE CASCADE,
  joined_via   app.join_source NOT NULL,
  joined_at    timestamptz NOT NULL DEFAULT now(),
  added_by     uuid REFERENCES app.users(id) ON DELETE SET NULL,     -- [D-10]
  join_code_id uuid REFERENCES app.class_join_codes(id) ON DELETE RESTRICT,  -- [D-10]

  PRIMARY KEY (class_id, user_id),
  CONSTRAINT class_members_source_consistent
    CHECK ((joined_via = 'admin') = (join_code_id IS NULL))
);

CREATE INDEX class_members_user_idx ON app.class_members (user_id);
```

- `join_code_id` is new and cheap. §6.4 shows `joined_via` so the teacher can
  spot unexpected enrolments; recording *which* code someone came through means
  that after a rotation the teacher can tell "joined via the code I leaked" from
  "joined via the current one". `ON DELETE RESTRICT` because codes are revoked,
  never deleted — and `SET NULL` here would violate the consistency `CHECK`.
- `class_members_user_idx` is required, not optional: §9's `/app/classes` and the
  assignment target resolution both query by `user_id`, which the PK cannot serve.

---

## 5. Audit (§13.4)

### `00008_create_audit_log.sql`

```sql
CREATE TABLE app.audit_log (
  id            bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  actor_user_id uuid REFERENCES app.users(id) ON DELETE SET NULL,
  action        text NOT NULL CHECK (action <> ''),
  entity        text NOT NULL CHECK (entity <> ''),
  entity_id     uuid,
  occurred_at   timestamptz NOT NULL DEFAULT now(),
  ip            inet,
  user_agent    text,
  diff          jsonb
);

CREATE INDEX audit_log_entity_idx
  ON app.audit_log (entity, entity_id, occurred_at DESC);
CREATE INDEX audit_log_actor_idx
  ON app.audit_log (actor_user_id, occurred_at DESC);
```

`00133_index_audit_log_recency.sql` (R5, T-R5.12) adds the order the Admin audit log is read in:

```sql
DROP INDEX CONCURRENTLY IF EXISTS app.audit_log_recent_idx;
CREATE INDEX CONCURRENTLY audit_log_recent_idx
  ON app.audit_log (occurred_at DESC, id DESC);
```

The drop is there for a rerun: a build that is interrupted leaves the index INVALID and the file
unrecorded, and `CREATE INDEX CONCURRENTLY IF NOT EXISTS` would find the name taken, build nothing
and let goose record the file.

Neither index above leads with the time, so without it every page sorts the whole range and the
export's keyset batches `(occurred_at, id) < ($1, $2)` have no index to walk. `entity` is read from
the heap; the facet statement at `range=7d` reads a week of rows through the index and `range=all`
reads the table once (100,000 rows: 18 ms). Grants are unchanged: the app role still has `INSERT` and
`SELECT` only.

- `bigint IDENTITY` not uuid, for the same reason §13.3 gives for
  `attempt_events`: a high-volume append-only log read by a narrow key is better
  served by a narrow sequential key. `GENERATED ALWAYS AS IDENTITY` over `serial`
  per the schema-design reference.
- `actor_user_id ON DELETE SET NULL` — an audit row must survive the actor. The
  only nullable-actor case besides deletion is a system action.
- No `(occurred_at DESC)` index until R5. §8 had no global audit screen, and §13.6
  says to leave skip scan passive rather than adding indexes preemptively. The
  Admin console's audit log is the screen that needs it, and `00133` above adds it.

Required entries per §13.4: class enrolment, join-code generation and rotation,
attempt reset/void/extend, password reset, media deletion, test publish. Each is
written with the `OLD`/`NEW` CTE pattern in [`00-overview.md`](Plan-00-Overview) §4.4.

---

## 6. Media (§11)

### `00010_create_media_assets.sql`

```sql
CREATE TABLE app.media_assets (
  id                uuid PRIMARY KEY DEFAULT uuidv7(),
  kind              app.media_kind NOT NULL,
  storage_key       text NOT NULL UNIQUE,
  mime_type         text NOT NULL CHECK (mime_type IN
                      ('audio/mpeg','audio/mp4','audio/aac',
                       'image/png','image/jpeg','image/webp')),
  bytes             bigint NOT NULL CHECK (bytes > 0 AND bytes <= 10485760),
  duration_ms       integer CHECK (duration_ms IS NULL
                                   OR (duration_ms > 0 AND duration_ms <= 300000)),
  original_filename text NOT NULL,
  checksum_sha256   bytea NOT NULL CHECK (length(checksum_sha256) = 32),
  uploaded_by       uuid NOT NULL REFERENCES app.users(id) ON DELETE RESTRICT,
  created_at        timestamptz NOT NULL DEFAULT now(),
  deleted_at        timestamptz,

  CONSTRAINT media_assets_id_kind_key UNIQUE (id, kind),            -- [D-05]
  CONSTRAINT media_assets_audio_has_duration
    CHECK ((kind = 'audio') = (duration_ms IS NOT NULL)),
  CONSTRAINT media_assets_kind_matches_mime
    CHECK ((kind = 'audio') = (mime_type LIKE 'audio/%'))
);

CREATE INDEX media_assets_kind_created_idx
  ON app.media_assets (kind, created_at DESC) WHERE deleted_at IS NULL;
CREATE INDEX media_assets_checksum_idx
  ON app.media_assets (checksum_sha256) WHERE deleted_at IS NULL;   -- [D-06]
```

- **§11.1's limits are constraints, not just handler code.** 10 MB = 10485760
  bytes, 5 minutes = 300000 ms. The handler validates first with a friendly
  Vietnamese message; the `CHECK` is what makes "we validate server-side" true
  even if a code path is added later that forgets.
- `mime_type` is an allowlist, matching §11.1's mp3/m4a decision exactly. Adding
  `.ogg`/`.wav` later is a one-line migration — which is the right shape for a
  decision §17.3 flags as revisitable.
- **`UNIQUE (id, kind)` is the composite-FK target [D-05].** `id` is already the
  PK, so this adds an index that is redundant for lookups. It exists purely so
  `questions` and `test_version_questions` can declare
  `FOREIGN KEY (media_asset_id, media_asset_kind) REFERENCES media_assets (id, kind)`,
  which is what lets a `CHECK` on those tables enforce §7's "audio policy present
  iff `media.kind === 'audio'`" *relationally* instead of in application code.
  Postgres requires a `UNIQUE` on exactly the referenced columns.
- **`checksum_sha256` has a plain index, never `UNIQUE` [D-06].** §13.3's comment
  says the checksum is for "dedupe identical re-uploads", but §11.1 says
  "Re-uploading creates a new `media_assets` row; it never overwrites an existing
  key". Those cannot both hold. Immutability wins because it is what lets a
  version snapshot reference an asset without copying the file. The checksum
  keeps its column and gets a non-unique index so the upload UI can *warn*
  ("bạn đã tải tệp này lên rồi") and so integrity can be re-verified against R2 —
  but it never blocks a write.
- `uploaded_by ON DELETE RESTRICT`: an asset referenced by a frozen test version
  must not lose its provenance.
- `deleted_at` soft delete per §13.2 — history matters here because a published
  version may reference the row. `DELETE /teacher/media/:id` (§15) returns `409`
  when `test_version_questions` still references it; only unreferenced assets
  get a `deleted_at`. **R2 object lifecycle after soft delete is deliberately
  out of scope for v1** — the object stays. See [`40-open-items.md`](Plan-40-Open-Items).

### `00082`–`00084` — the library's fields (T-R4.17a, D-29)

Three files on a populated table. Every new column is nullable with no
default, so the v0.9.0 binary's insert, which names none of them, keeps
working during the rolling deploy. None adds an index.

```sql
-- 00082_add_media_assets_library_fields.sql
ALTER TABLE app.media_assets
  ADD COLUMN display_name text,
  ADD COLUMN default_max_plays smallint,
  ADD COLUMN replaced_by uuid,
  ADD CONSTRAINT media_assets_display_name_check
    CHECK (char_length(display_name) BETWEEN 1 AND 200 AND display_name ~ '\S'),
  ADD CONSTRAINT media_assets_default_max_plays_check
    CHECK (default_max_plays IS NULL
           OR (default_max_plays BETWEEN 0 AND 3 AND kind = 'audio')),
  ADD CONSTRAINT media_assets_replaced_by_fkey
    FOREIGN KEY (replaced_by) REFERENCES app.media_assets(id) ON DELETE SET NULL,
  ADD CONSTRAINT media_assets_replaced_by_check CHECK (replaced_by <> id);

-- 00083_add_media_assets_dimensions.sql
ALTER TABLE app.media_assets
  ADD COLUMN width integer,
  ADD COLUMN height integer,
  ADD CONSTRAINT media_assets_dimensions_paired CHECK ((width IS NULL) = (height IS NULL)),
  ADD CONSTRAINT media_assets_dimensions_positive CHECK (width > 0 AND height > 0),
  ADD CONSTRAINT media_assets_dimensions_image_only CHECK (width IS NULL OR kind = 'image');

-- 00084_widen_media_assets_audio_bytes.sql
ALTER TABLE app.media_assets
  ADD CONSTRAINT media_assets_bytes_by_kind
    CHECK (bytes > 0 AND bytes <= CASE WHEN kind = 'audio' THEN 52428800 ELSE 10485760 END)
    NOT VALID;
ALTER TABLE app.media_assets VALIDATE CONSTRAINT media_assets_bytes_by_kind;
ALTER TABLE app.media_assets DROP CONSTRAINT media_assets_bytes_check;
```

- **`display_name`** is the name the library shows; NULL means the original
  filename, which never changes. The server stores it trimmed, so
  `media_assets_display_name_check` asks for 1 to 200 characters and one that
  is not white space. Readers select
  `coalesce(display_name, original_filename)`.
- **`default_max_plays`** is the play limit a new question starts from: NULL
  is "not set" and leaves the editor's own default, 0 is unlimited, 1 to 3 a
  limit. `media_assets_default_max_plays_check` keeps it off an image, as
  `questions_audio_policy_iff_audio` keeps an audio policy off a question
  without audio. Nothing in the server applies it to a question: the editor
  reads it (T-R4.65).
- **`replaced_by`** names the file that took this one's place. T-R4.17b
  writes it; T-R4.17a only reads it. **The library is the rows with
  `deleted_at IS NULL AND replaced_by IS NULL`**, one predicate
  (`media/repositories/list.go`, `library`) under the list, its total, the
  facets, the usage and the quota sum. `Get`, `Readable`, `ReferencesFor`,
  `LockForVersionUse` and `SoftDelete` do not ask it, so a replaced file keeps
  serving the published versions and the other owners' rows that still point
  at it. `ON DELETE SET NULL`: removing the newer row returns the older one to
  the library. `media_assets_replaced_by_check` refuses a file replaced by
  itself. No index on the column: a row is hard-deleted only by a test, and
  the release adds no index to a populated table.
  Replacement uses the existing 00082–00084 fields and constraints; T-R4.17b
  adds no migration or index. It locks owner-eligible groups and current
  questions in sorted order, then the old asset and its owner's existing quota
  advisory lock. After waiting it rechecks owner, library eligibility, kind,
  name and play limit; an owner change aborts rather than acquiring another
  owner's locks. It inserts with explicit locked owner and acting uploader,
  repoints only the retained current graph and audits the counts. Published
  versions, import review JSON, foreign bindings and test timestamps stay
  unchanged. Its repository entry accepts a concrete pool and owns the outer
  transaction; raw/acquired connections, wrappers and nested transactions are
  refused before mutation.
- **`width` and `height`** are an image's pixels, read from its header at
  upload (`platform/probe/image.go`). Both are NULL for audio, for an image
  whose header could not be read, and for every row stored before 00083:
  there is no backfill. Three checks, so a violation names its rule: both or
  neither, positive, images only.
- **The size limit depends on the kind.** 00010's unnamed column CHECK, which
  PostgreSQL named `media_assets_bytes_check`, held every file to 10 MiB.
  `media_assets_bytes_by_kind` allows audio 52428800 bytes (50 MiB) and an
  image 10485760 (DG-63). It is added `NOT VALID` and validated before the
  old constraint is dropped, so no moment has neither rule. Down re-adds the
  old CHECK `NOT VALID`: audio above 10 MiB may exist by then, and the
  constraint still binds every row written afterwards.
- **`questionCount` is computed, not stored.** A file is used by a question
  that is not deleted and attaches it (`questions.media_asset_id`), and by
  every member of a group whose `group_recordings` or `group_stimulus_assets`
  name it, each question once and whoever owns it. A member cannot be
  soft-deleted (`questions_context_complete`, 00035), so every member is live.
  The `unused` filter and the facet of that name are `NOT EXISTS` over the
  same subquery (`questionsUsing`), so a tab and a card cannot disagree. A
  published version and a group without members add nothing: such a file is
  "not used" and its delete is still refused.
- **The search** is
  `app.immutable_unaccent(lower(coalesce(display_name, '') || ' ' || original_filename)) LIKE '%' || app.immutable_unaccent(lower($n)) || '%' ESCAPE '\'`,
  the term through `db.EscapeLike`. No index: the rows are one owner's,
  behind `media_assets_owner_idx`.
- **The quota** is checked inside the insert's transaction, under an
  advisory lock keyed by the owner (§28).

---

## 7. Question bank

Normalized, not `jsonb` (§13.3). Options and blanks are reordered by the builder,
edited individually, and graded against.

### `00011_create_questions.sql`

```sql
CREATE TABLE app.questions (
  id                          uuid PRIMARY KEY DEFAULT uuidv7(),
  type                        app.question_type NOT NULL,
  prompt                      text NOT NULL CHECK (prompt <> ''),
  media_asset_id              uuid,
  media_asset_kind            app.media_kind,                       -- [D-05]
  audio_max_plays             integer CHECK (audio_max_plays IS NULL
                                             OR audio_max_plays > 0),
  audio_allow_seek            boolean,                              -- [D-04]
  audio_show_transcript_after boolean,                              -- [D-04]
  transcript                  text,
  points                      numeric(8,2) NOT NULL
                                CHECK (points > 0 AND points <= 999999.99),
  explanation                 text,
  sample_answer               text,
  tags                        text[] NOT NULL DEFAULT '{}',
  created_by                  uuid NOT NULL
                                REFERENCES app.users(id) ON DELETE RESTRICT,
  created_at                  timestamptz NOT NULL DEFAULT now(),
  updated_at                  timestamptz NOT NULL DEFAULT now(),
  deleted_at                  timestamptz,

  FOREIGN KEY (media_asset_id, media_asset_kind)
    REFERENCES app.media_assets (id, kind) ON DELETE RESTRICT,

  CONSTRAINT questions_media_pair_complete
    CHECK ((media_asset_id IS NULL) = (media_asset_kind IS NULL)),
  CONSTRAINT questions_audio_policy_iff_audio
    CHECK ((media_asset_kind IS NOT DISTINCT FROM 'audio'::app.media_kind)
           = (audio_allow_seek IS NOT NULL
              AND audio_show_transcript_after IS NOT NULL)),
  CONSTRAINT questions_transcript_iff_audio
    CHECK (transcript IS NULL
           OR media_asset_kind IS NOT DISTINCT FROM 'audio'::app.media_kind),
  CONSTRAINT questions_sample_answer_only_short_answer
    CHECK (sample_answer IS NULL OR type = 'short_answer')
);

CREATE TRIGGER questions_set_updated_at BEFORE UPDATE ON app.questions
  FOR EACH ROW EXECUTE FUNCTION app.set_updated_at();
```

Indexes:

```sql
CREATE INDEX questions_tags_idx
  ON app.questions USING gin (tags) WHERE deleted_at IS NULL;
CREATE INDEX questions_prompt_fts_idx
  ON app.questions USING gin (to_tsvector('simple', prompt)) WHERE deleted_at IS NULL;
CREATE INDEX questions_prompt_trgm_idx
  ON app.questions USING gin (app.immutable_unaccent(lower(prompt)) gin_trgm_ops)
  WHERE deleted_at IS NULL;
CREATE INDEX questions_media_idx
  ON app.questions (media_asset_id) WHERE media_asset_id IS NOT NULL;
-- Answers "which BANK questions use this asset". The delete-blocking check in
-- §8 is a different query, against `test_version_questions`, served by
-- `tvq_media_idx` in 00017 -- both indexes are wanted, for different questions.
CREATE INDEX questions_type_id_idx
  ON app.questions (type, id DESC) WHERE deleted_at IS NULL;
```

- **`audio_max_plays` needed a second constraint, added in `00014`.** The
  biconditional below covers `audio_allow_seek` and `audio_show_transcript_after`
  and does not mention `audio_max_plays`. Leaving it out of the right-hand side
  is right — `maxPlays` is `[integer, 'null']` with null meaning unlimited, so a
  NULL on an audio question is a value, not an absence, and requiring it would
  forbid "unlimited". But the other direction was missing: on a question with no
  media the left side is false, which the biconditional satisfies as soon as one
  of the two booleans is NULL, leaving `audio_max_plays` unconstrained. A
  `short_answer` question with `audio_max_plays = 3` satisfied every CHECK on
  the table. `questions_max_plays_only_with_audio` closes it, one-directional
  like `questions_transcript_iff_audio` beside it.

- **Audio policy columns are nullable [D-04].** §13.3 declares them
  `NOT NULL DEFAULT`, which cannot express §7's `audio?: AudioPolicy` — "present
  iff `media.kind === 'audio'`". With `NOT NULL DEFAULT false`, every text
  question carries a meaningless `audio_allow_seek`, and the API layer has to
  decide when to suppress it. Nullable plus a biconditional `CHECK` makes the
  database the one that knows. Defaults from §11.1 (`maxPlays` 2, `allowSeek`
  false, `showTranscriptAfterSubmit` true, and `allowPause` true, the fourth
  control, added by `00114` in §44) move to the application, which is
  where they belong — they are authoring defaults, not storage defaults.
- `questions_sample_answer_only_short_answer` encodes §7's "`short_answer`;
  ADMIN ONLY". The column-list discipline in §11 of this document is what keeps
  it out of student payloads; this constraint keeps it from being *set* on a
  question type where the grading UI would never show it.
- **All bank indexes are partial on `deleted_at IS NULL` [D-12].** Every bank
  query filters deleted rows, so the predicate is free and the index stays
  smaller — directly from the indexing reference's partial-index guidance.
- **`questions_prompt_trgm_idx` is an addition [D-11].** §13.3 gives only
  `to_tsvector('simple', prompt)`. `'simple'` does no stemming and no diacritic
  folding, so in a Vietnamese-first product a search for `nghe` will not match
  `nghé`, and `phat am` will not match `phát âm`.

  **`pg_trgm` alone does not fix this** — an earlier draft of this document
  claimed it did, and that was wrong. Verified on 18.6: `'nghé' ILIKE '%nghe%'`
  is **false**, and `similarity('nghé','nghe')` is only 0.43. Trigram matching is
  case-insensitive but not accent-insensitive.

  So the index folds accents explicitly, through `app.immutable_unaccent`.
  Queries must use the **identical** expression or the planner will not match the
  index:

  ```sql
  WHERE app.immutable_unaccent(lower(prompt))
        LIKE '%' || app.immutable_unaccent(lower($1)) || '%'
  ```

  Verified that the wrapper folds Vietnamese correctly, including the `Đ`/`đ`
  stroke that plain Unicode decomposition misses: `Đường` → `duong`,
  `tiếng Việt` → `tieng viet`.

  Both indexes are kept: `@@` against the tsvector for word queries, trigram for
  substring and accent-insensitive matching. `to_tsvector(regconfig, text)` with
  a literal config is `IMMUTABLE`, so that expression index is legal as written;
  the one-argument form is `STABLE` and would be rejected.
- A **stored** `tsvector` generated column would be the indexing reference's
  preferred shape, but it buys little here (prompts are short, the table is
  small) and it would foreclose adding `unaccent`, which is not `IMMUTABLE`
  without a wrapper. Expression index for now; revisit only if search gets slow.
- `questions_type_id_idx` serves §8's type filter plus keyset pagination in one
  index (`uuidv7()` PKs make `id DESC` a valid time order, §13.8). Tag filtering
  goes through the GIN index; combining the two is a bitmap AND, which is correct.

### `00012_create_question_options.sql`

```sql
CREATE TABLE app.question_options (
  id          uuid PRIMARY KEY DEFAULT uuidv7(),
  question_id uuid NOT NULL REFERENCES app.questions(id) ON DELETE CASCADE,
  ordinal     smallint NOT NULL CHECK (ordinal >= 0),
  text        text NOT NULL CHECK (text <> ''),
  is_correct  boolean NOT NULL DEFAULT false,

  CONSTRAINT question_options_ordinal_key UNIQUE (question_id, ordinal)
    DEFERRABLE INITIALLY IMMEDIATE                                   -- [D-13]
);
```

- `ON DELETE CASCADE`: an option is a true owned child (§13.2).
- No separate `(question_id)` index — the `UNIQUE (question_id, ordinal)` prefix
  serves every lookup, and adding one would be the redundancy the indexing
  reference warns about.
- **`DEFERRABLE INITIALLY IMMEDIATE` [D-13].** The builder reorders options by
  drag-and-drop (§8).

  **Corrected against 18.6 in T-2.5.** This paragraph used to say that rewriting
  ordinals 0,1,2 → 1,2,0 in one `UPDATE` transiently violates uniqueness. It does
  not: Postgres checks a unique constraint at **end of statement**, so a
  set-based permutation is accepted with no deferral at all. What genuinely needs
  deferral is the **multi-statement** reorder — the shape a real one takes, since
  the client sends a list of `(id, ordinal)` pairs and the server writes them one
  row at a time, colliding with rows that have not moved yet. D-13 is right; this
  justification for it was not. `server/internal/db/reorder_test.go` pins both
  halves so the claim cannot rot again.

  Deferrable lets the reorder transaction issue
  `SET CONSTRAINTS app.question_options_ordinal_key DEFERRED` and write the new
  ordinals directly, instead of the two-phase negative-offset trick. Applied to
  every ordinal-unique on a draft-editable table: `question_options`,
  `question_blanks`, `test_sections`, `test_section_questions`. **Not** applied to
  the `test_version_*` tables, which are written once and never reordered.

  **Used by a question save from the H-05 change on.** `updateQuestion` keeps an
  option's and a blank's id: a row the write names by an id the question holds is
  updated in place, with its new ordinal written under
  `SET CONSTRAINTS app.question_options_ordinal_key DEFERRED` (blanks:
  `app.question_blanks_ordinal_key`) one statement at a time, then checked with
  `IMMEDIATE`; a row sent without an id, or with one the question does not hold,
  is inserted; a row not sent is deleted. `question_blanks_gap_key` is not
  deferrable, so a kept blank whose `gap_id` changes has it set to `NULL` first,
  which lets two blanks swap gaps. An AI check's held finding names an option or
  blank by id and so still matches after the teacher saves the question.

### `00013_create_question_blanks.sql`

§13.3 says only "`question_blanks` and `question_blank_answers` mirror this".

```sql
CREATE TABLE app.question_blanks (
  id             uuid PRIMARY KEY DEFAULT uuidv7(),
  question_id    uuid NOT NULL REFERENCES app.questions(id) ON DELETE CASCADE,
  ordinal        smallint NOT NULL CHECK (ordinal >= 1),
  case_sensitive boolean NOT NULL DEFAULT false,

  CONSTRAINT question_blanks_ordinal_key UNIQUE (question_id, ordinal)
    DEFERRABLE INITIALLY IMMEDIATE
);

CREATE TABLE app.question_blank_answers (
  id       uuid PRIMARY KEY DEFAULT uuidv7(),
  blank_id uuid NOT NULL REFERENCES app.question_blanks(id) ON DELETE CASCADE,
  answer   text NOT NULL CHECK (answer <> ''),

  UNIQUE (blank_id, answer)
);
```

- **`ordinal >= 1`, not `>= 0`.** Blanks are addressed from the prompt Markdown by
  a 1-indexed placeholder (`{{1}}`, `{{2}}` — the default in [`40-open-items.md`](Plan-40-Open-Items)),
  so a 0-ordinal blank would be unreachable. §7's `blanks[].ordinal` is silent on
  the base; this pins it.
- `UNIQUE (blank_id, answer)` is exact, not `lower(answer)` — `case_sensitive`
  blanks legitimately want `Cat` and `cat` as distinct accepted answers.
  Case-insensitive matching happens at grading time against `case_sensitive`.
- Publish validation (§8) enforces "≥1 accepted answer per blank" and that the
  prompt's placeholder set equals the blank ordinal set. Neither is expressible
  as a `CHECK` — both span tables — so both live in T-2.10 with tests.

---

## 8. Tests, drafts, and versions

§13.3 jumps from `tests` straight to the version tables, leaving the **draft**
structure the builder autosaves into (§8, debounced 1.5s) undefined. Three
draft tables are added [D-14].

### `00015_create_tests.sql`

```sql
CREATE TABLE app.tests (
  id              uuid PRIMARY KEY DEFAULT uuidv7(),
  title           text NOT NULL CHECK (length(title) BETWEEN 1 AND 200),
  description     text,
  status          app.test_status NOT NULL DEFAULT 'draft',
  current_version integer NOT NULL DEFAULT 0 CHECK (current_version >= 0),
  created_by      uuid NOT NULL REFERENCES app.users(id) ON DELETE RESTRICT,
  created_at      timestamptz NOT NULL DEFAULT now(),
  updated_at      timestamptz NOT NULL DEFAULT now(),
  deleted_at      timestamptz,

  CONSTRAINT tests_published_has_version
    CHECK (status = 'draft' OR current_version > 0)
);

CREATE INDEX tests_status_id_idx
  ON app.tests (status, id DESC) WHERE deleted_at IS NULL;

CREATE TRIGGER tests_set_updated_at BEFORE UPDATE ON app.tests
  FOR EACH ROW EXECUTE FUNCTION app.set_updated_at();
```

`tests_published_has_version` makes §7's `currentVersion` honest: a test cannot
be `published` or `archived` with no snapshot behind it.

### `00015` (cont.) — draft structure [D-14]

```sql
CREATE TABLE app.test_sections (
  id           uuid PRIMARY KEY DEFAULT uuidv7(),
  test_id      uuid NOT NULL REFERENCES app.tests(id) ON DELETE CASCADE,
  ordinal      smallint NOT NULL CHECK (ordinal >= 0),
  title        text NOT NULL CHECK (title <> ''),
  instructions text,

  CONSTRAINT test_sections_ordinal_key UNIQUE (test_id, ordinal)
    DEFERRABLE INITIALLY IMMEDIATE
);

CREATE TABLE app.test_section_questions (
  id              uuid PRIMARY KEY DEFAULT uuidv7(),
  test_section_id uuid NOT NULL REFERENCES app.test_sections(id) ON DELETE CASCADE,
  ordinal         smallint NOT NULL CHECK (ordinal >= 0),
  question_id     uuid NOT NULL REFERENCES app.questions(id) ON DELETE RESTRICT,

  CONSTRAINT test_section_questions_ordinal_key UNIQUE (test_section_id, ordinal)
    DEFERRABLE INITIALLY IMMEDIATE,
  CONSTRAINT test_section_questions_no_dupes UNIQUE (test_section_id, question_id)
);

CREATE INDEX test_section_questions_question_idx
  ON app.test_section_questions (question_id);
```

- `question_id ON DELETE RESTRICT`, not `CASCADE`: a draft references a bank
  question, it does not own it. Questions are soft-deleted anyway (§13.2), so the
  restriction fires only on a hard purge — which is exactly when someone should
  be told a draft still uses it.
- `test_section_questions_question_idx` exists because of that `RESTRICT`. The
  schema-design reference is explicit: Postgres does not index FK columns, and
  without one, a parent delete scans and locks the child table. It also serves
  §8's "where used" on the question bank.

### `00016_create_test_versions.sql`

Immutable snapshot root. No `updated_at`, no soft delete — a published version
is a historical fact.

```sql
CREATE TABLE app.test_versions (
  id           uuid PRIMARY KEY DEFAULT uuidv7(),
  test_id      uuid NOT NULL REFERENCES app.tests(id) ON DELETE RESTRICT,
  version      integer NOT NULL CHECK (version > 0),
  total_points numeric(8,2) NOT NULL CHECK (total_points > 0),
  published_at timestamptz NOT NULL DEFAULT now(),
  published_by uuid NOT NULL REFERENCES app.users(id) ON DELETE RESTRICT,

  UNIQUE (test_id, version),
  CONSTRAINT test_versions_id_test_key UNIQUE (id, test_id)          -- [D-17]
);

CREATE TABLE app.test_version_sections (
  id              uuid PRIMARY KEY DEFAULT uuidv7(),
  test_version_id uuid NOT NULL
                    REFERENCES app.test_versions(id) ON DELETE CASCADE,
  ordinal         smallint NOT NULL CHECK (ordinal >= 0),
  title           text NOT NULL,
  instructions    text,

  UNIQUE (test_version_id, ordinal)
);
```

- **`test_id ON DELETE RESTRICT`** on `test_versions`, against §13.2's
  "`CASCADE` only for true owned children". A version *is* owned by a test, but
  attempts reference versions with `RESTRICT`, so cascading here would only ever
  produce a constraint violation two levels down with a confusing message.
  `RESTRICT` fails at the right place. Tests are soft-deleted regardless.
- **`UNIQUE (id, test_id)` [D-17]** is the composite-FK target that lets
  `assignments` prove its `test_version_id` actually belongs to its `test_id`
  (§9 below). Same technique as `media_assets`.
- `total_points` is stored, not derived. §7 calls it "server-computed"; computing
  it once at publish and freezing it means the score denominator on a two-year-old
  attempt cannot drift.

### `00017_create_test_version_content.sql`

```sql
CREATE TABLE app.test_version_questions (
  id                          uuid PRIMARY KEY DEFAULT uuidv7(),
  test_version_section_id     uuid NOT NULL
    REFERENCES app.test_version_sections(id) ON DELETE CASCADE,
  ordinal                     smallint NOT NULL CHECK (ordinal >= 0),
  source_question_id          uuid
    REFERENCES app.questions(id) ON DELETE SET NULL,                 -- [D-07]
  type                        app.question_type NOT NULL,
  prompt                      text NOT NULL,
  media_asset_id              uuid,
  media_asset_kind            app.media_kind,
  audio_max_plays             integer CHECK (audio_max_plays IS NULL
                                             OR audio_max_plays > 0),
  audio_allow_seek            boolean,
  audio_show_transcript_after boolean,
  transcript                  text,
  points                      numeric(8,2) NOT NULL CHECK (points > 0),
  explanation                 text,
  sample_answer               text,

  UNIQUE (test_version_section_id, ordinal),
  FOREIGN KEY (media_asset_id, media_asset_kind)
    REFERENCES app.media_assets (id, kind) ON DELETE RESTRICT,
  CONSTRAINT tvq_media_pair_complete
    CHECK ((media_asset_id IS NULL) = (media_asset_kind IS NULL)),
  CONSTRAINT tvq_audio_policy_iff_audio
    CHECK ((media_asset_kind IS NOT DISTINCT FROM 'audio'::app.media_kind)
           = (audio_allow_seek IS NOT NULL
              AND audio_show_transcript_after IS NOT NULL))
);

CREATE INDEX tvq_media_idx
  ON app.test_version_questions (media_asset_id) WHERE media_asset_id IS NOT NULL;
CREATE INDEX tvq_source_idx
  ON app.test_version_questions (source_question_id)
  WHERE source_question_id IS NOT NULL;
```

```sql
CREATE TABLE app.test_version_options (
  id                       uuid PRIMARY KEY DEFAULT uuidv7(),
  test_version_question_id uuid NOT NULL
    REFERENCES app.test_version_questions(id) ON DELETE CASCADE,
  ordinal                  smallint NOT NULL CHECK (ordinal >= 0),
  text                     text NOT NULL,
  is_correct               boolean NOT NULL DEFAULT false,
  UNIQUE (test_version_question_id, ordinal)
);

CREATE TABLE app.test_version_blanks (
  id                       uuid PRIMARY KEY DEFAULT uuidv7(),
  test_version_question_id uuid NOT NULL
    REFERENCES app.test_version_questions(id) ON DELETE CASCADE,
  ordinal                  smallint NOT NULL CHECK (ordinal >= 1),
  case_sensitive           boolean NOT NULL DEFAULT false,
  UNIQUE (test_version_question_id, ordinal)
);

CREATE TABLE app.test_version_blank_answers (
  id                     uuid PRIMARY KEY DEFAULT uuidv7(),
  test_version_blank_id  uuid NOT NULL
    REFERENCES app.test_version_blanks(id) ON DELETE CASCADE,
  answer                 text NOT NULL,
  UNIQUE (test_version_blank_id, answer)
);
```

- **`tvq_media_idx` is load-bearing, not decorative.** It is the index behind
  §15's `DELETE /teacher/media/:id → 409 if referenced by a published version` and
  behind §8's "Delete blocked if referenced". Without it that check is a full
  scan of every version question on every delete attempt.
- **`source_question_id ON DELETE SET NULL` [D-07]**, deviating from the
  `RESTRICT` default in §13.2. §13.3 wants `source_question_id` to "preserve the
  bank link without coupling to it" — `RESTRICT` is coupling: it would let a
  three-year-old frozen version veto a bank cleanup forever. The column is
  nullable and purely informational (it powers "which bank question did this come
  from"); losing it degrades a link, not the attempt.
- No `is_correct` or `accepted_answers` ever leaves these tables toward a student.
  See §11.
- The snapshot is normalized rather than `jsonb`, per §13.3 and Thuong's
  decision. [`00-overview.md`](Plan-00-Overview) §5 records the alternative that was considered.

---

## 9. Assignments

§13.3 references `app.assignments(id)` but never defines the table. Full DDL,
with §7's nested objects flattened — three booleans and four policy fields do
not earn separate tables, and flattening keeps the monitor query a single row
read.

### `00018_create_assignments.sql`

```sql
CREATE TABLE app.assignments (
  id               uuid PRIMARY KEY DEFAULT uuidv7(),
  test_id          uuid NOT NULL,
  test_version_id  uuid NOT NULL,
  opens_at         timestamptz NOT NULL,
  closes_at        timestamptz NOT NULL,
  closed_at        timestamptz,                                      -- [D-18]
  duration_minutes integer NOT NULL CHECK (duration_minutes BETWEEN 1 AND 600),
  max_attempts     smallint NOT NULL DEFAULT 1 CHECK (max_attempts > 0),
  shuffle_questions boolean NOT NULL DEFAULT false,
  shuffle_options   boolean NOT NULL DEFAULT false,

  review_show_score            boolean NOT NULL DEFAULT true,
  review_show_correct_answers  boolean NOT NULL DEFAULT false,
  review_show_explanations     boolean NOT NULL DEFAULT false,

  integrity_require_fullscreen boolean NOT NULL DEFAULT false,
  integrity_block_copy_paste   boolean NOT NULL DEFAULT true,
  integrity_max_focus_loss     integer NOT NULL DEFAULT 0
                                 CHECK (integrity_max_focus_loss >= 0),
  integrity_on_limit_exceeded  app.integrity_action NOT NULL DEFAULT 'flag',
  integrity_min_away_ms        integer NOT NULL DEFAULT 3000
                                 CHECK (integrity_min_away_ms >= 0),

  created_by       uuid NOT NULL REFERENCES app.users(id) ON DELETE RESTRICT,
  created_at       timestamptz NOT NULL DEFAULT now(),
  updated_at       timestamptz NOT NULL DEFAULT now(),

  FOREIGN KEY (test_version_id, test_id)
    REFERENCES app.test_versions (id, test_id) ON DELETE RESTRICT,   -- [D-17]
  CHECK (closes_at > opens_at),
  CHECK (closed_at IS NULL OR closed_at >= opens_at)
);

CREATE INDEX assignments_window_idx ON app.assignments (opens_at, closes_at);
CREATE INDEX assignments_version_idx ON app.assignments (test_version_id);

CREATE TRIGGER assignments_set_updated_at BEFORE UPDATE ON app.assignments
  FOR EACH ROW EXECUTE FUNCTION app.set_updated_at();
```

- **The integrity defaults are §10.3 verbatim** — `requireFullscreen: false`,
  `blockCopyPaste: true`, `maxFocusLoss: 0`, `onLimitExceeded: 'flag'`. They live
  in the DDL so a new assignment is conservative even if a handler forgets.
  `integrity_min_away_ms` defaults to §10.1's 3000.
- **There is no `status` column [D-18].** §7 types it, but it is a pure function
  of `opens_at`, `closes_at` and `closed_at`, and storing it would require a
  scheduler to flip rows at two timestamps per assignment — a cron job, a missed
  tick, and a stale-status bug class, all for a value the API can compute in the
  projection. `closed_at` exists so the admin can close early, which is the one
  thing the window cannot express.
- **The composite FK [D-17]** proves `test_version_id` belongs to `test_id`.
  Without it, an assignment could reference version 3 of test A while claiming
  test B, and every downstream join would silently produce the wrong paper.
- **`test_version_id` is immutable once an attempt exists.** This is enforced in
  the application (T-3.2), not the schema: re-pointing an assignment with zero
  attempts to a corrected version is a legitimate workflow, and a constraint
  strong enough to stop the dangerous case would also forbid the safe one.
  Existing attempts always carry their own `test_version_id` regardless (§10).
- `assignments_window_idx` serves §9's due/upcoming/completed partitioning.

### `00019_create_assignment_targets.sql`

§7's `targets: { classIds, studentIds }` — two link tables, not an array column.
Arrays would make "which assignments is this student eligible for" a GIN
containment query against a growing list instead of an index scan, and would
lose referential integrity to a deleted class.

```sql
CREATE TABLE app.assignment_classes (
  assignment_id uuid NOT NULL REFERENCES app.assignments(id) ON DELETE CASCADE,
  class_id      uuid NOT NULL REFERENCES app.classes(id) ON DELETE RESTRICT,
  PRIMARY KEY (assignment_id, class_id)
);
CREATE INDEX assignment_classes_class_idx ON app.assignment_classes (class_id);

CREATE TABLE app.assignment_students (
  assignment_id uuid NOT NULL REFERENCES app.assignments(id) ON DELETE CASCADE,
  user_id       uuid NOT NULL REFERENCES app.users(id) ON DELETE RESTRICT,
  PRIMARY KEY (assignment_id, user_id)
);
CREATE INDEX assignment_students_user_idx ON app.assignment_students (user_id);
```

- `assignment_id CASCADE` (owned child), target `RESTRICT` (referenced entity).
  Deleting a class that is still targeted should fail loudly, not silently
  un-assign a test.
- Both reverse indexes are required: `/app/assignments` (§9) resolves
  "assignments for this student" from both directions in one query.
- **Removing a student from a class does not revoke an in-flight attempt.** §6.4
  says attempts are retained. Eligibility is evaluated at attempt *creation*;
  after that the attempt stands on its own.

---

## 10. Attempts

The hot path. Everything here is read on every autosave.

### `00020_create_attempts.sql`

```sql
CREATE TABLE app.attempts (
  id                uuid PRIMARY KEY DEFAULT uuidv7(),
  assignment_id     uuid NOT NULL REFERENCES app.assignments(id) ON DELETE RESTRICT,
  test_version_id   uuid NOT NULL REFERENCES app.test_versions(id) ON DELETE RESTRICT,
  student_id        uuid NOT NULL REFERENCES app.users(id) ON DELETE RESTRICT,
  attempt_no        smallint NOT NULL CHECK (attempt_no > 0),
  status            app.attempt_status NOT NULL DEFAULT 'in_progress',
  session_id        uuid NOT NULL,                     -- takeover detection
  shuffle_seed      bigint NOT NULL,                                 -- [D-02]
  beacon_token_hash bytea NOT NULL CHECK (length(beacon_token_hash) = 32),  -- [D-03]
  started_at        timestamptz NOT NULL DEFAULT now(),
  deadline_at       timestamptz NOT NULL,              -- authoritative
  submitted_at      timestamptz,
  graded_at         timestamptz,
  score_earned      numeric(8,2) CHECK (score_earned IS NULL OR score_earned >= 0),
  score_total       numeric(8,2) CHECK (score_total  IS NULL OR score_total  > 0),
  focus_loss_count  integer NOT NULL DEFAULT 0 CHECK (focus_loss_count >= 0),
  flagged           boolean NOT NULL DEFAULT false,
  void_reason       text,

  UNIQUE (assignment_id, student_id, attempt_no),
  CHECK (deadline_at > started_at),
  CONSTRAINT attempts_live_not_submitted
    CHECK (status <> 'in_progress' OR submitted_at IS NULL),
  CONSTRAINT attempts_graded_has_timestamp
    CHECK (status <> 'graded' OR graded_at IS NOT NULL),
  CONSTRAINT attempts_void_has_reason
    CHECK ((status = 'voided') = (void_reason IS NOT NULL))
);
```

Indexes:

```sql
CREATE UNIQUE INDEX attempts_one_live
  ON app.attempts (assignment_id, student_id) WHERE status = 'in_progress';
CREATE INDEX attempts_assignment_status_idx ON app.attempts (assignment_id, status);
CREATE INDEX attempts_student_started_idx   ON app.attempts (student_id, started_at DESC);
CREATE INDEX attempts_version_idx           ON app.attempts (test_version_id);
CREATE INDEX attempts_grading_queue_idx
  ON app.attempts (submitted_at) WHERE status = 'submitted';
CREATE INDEX attempts_flagged_idx
  ON app.attempts (id) WHERE flagged;
```

- **`shuffle_seed` is new and non-optional [D-02].** §7 has
  `shuffleQuestions`/`shuffleOptions` on the assignment, and §14's E2E 2 requires
  answers to survive a mid-test reload. If the order is regenerated per request,
  a reload reshuffles and every stored answer binds to the wrong option — silent,
  and it corrupts the grade rather than crashing. The seed is drawn once at
  attempt creation and the ordering is a pure function of `(seed, question_id)`,
  so client, server, and the grading pass all derive the same order.
- **`beacon_token_hash` is new [D-03].** `navigator.sendBeacon` (§10.6) cannot set
  an `Authorization` header, and the 15-minute access token (§5.2) is normally
  expired by the `pagehide` of a 60-minute test. See [`00-overview.md`](Plan-00-Overview) §4.3.
  Stored hashed for the same reason refresh tokens are.
- **All three FKs are `RESTRICT`.** An attempt is evidence. Deleting an
  assignment, a version, or a student must fail rather than erase a graded
  record. §6.4 already says removing a class member retains attempts.
- `attempts_one_live` is §13.3's, unchanged, and is what makes
  `POST /app/assignments/:id/attempts` (§15) safely idempotent under a
  double-tap: the second insert loses the race and the handler resumes instead.
- `attempts_grading_queue_idx` and `attempts_flagged_idx` are the two dashboard
  counts §8 needs and §15 has no endpoint for. Both are partial and therefore
  near-empty most of the time — the indexing reference's exact use case.
- No `extended_by` column: deadline extensions rewrite `deadline_at` and the
  history lives in `audit_log` (§13.4), which is where §8's "confirm + reason"
  already goes.

### `00021_create_attempt_answers.sql`

```sql
CREATE TABLE app.attempt_answers (
  attempt_id      uuid NOT NULL REFERENCES app.attempts(id) ON DELETE CASCADE,
  question_id     uuid NOT NULL
                    REFERENCES app.test_version_questions(id) ON DELETE RESTRICT,
  payload         jsonb NOT NULL CHECK (jsonb_typeof(payload) = 'object'),
  requires_manual boolean NOT NULL DEFAULT false,                    -- [D-19]
  auto_score      numeric(8,2) CHECK (auto_score   IS NULL OR auto_score   >= 0),
  manual_score    numeric(8,2) CHECK (manual_score IS NULL OR manual_score >= 0),
  final_score     numeric(8,2)
                    GENERATED ALWAYS AS (coalesce(manual_score, auto_score)) VIRTUAL,
  grader_comment  text,
  graded_by       uuid REFERENCES app.users(id) ON DELETE SET NULL,  -- [D-19]
  graded_at       timestamptz,                                       -- [D-19]
  updated_at      timestamptz NOT NULL DEFAULT now(),

  PRIMARY KEY (attempt_id, question_id),
  CONSTRAINT attempt_answers_manual_grade_paired
    CHECK ((manual_score IS NULL) = (graded_at IS NULL))
);

CREATE INDEX attempt_answers_question_idx ON app.attempt_answers (question_id);
CREATE INDEX attempt_answers_pending_idx  ON app.attempt_answers (attempt_id)
  WHERE requires_manual AND manual_score IS NULL;

CREATE TRIGGER attempt_answers_set_updated_at BEFORE UPDATE ON app.attempt_answers
  FOR EACH ROW EXECUTE FUNCTION app.set_updated_at();
```

- **`final_score` is a PG18 virtual generated column**, exactly as §13.3
  specifies — computed on read, no storage, never stale
  ([ddl-generated-columns](https://www.postgresql.org/docs/18/ddl-generated-columns.html)).
  VIRTUAL is the PG18 default; it is written explicitly anyway so the intent
  survives a reader who does not know that.

  **The constraints this imposes**, verified against 18.6 rather than recalled:

  | Operation on a virtual generated column | PG18.6 |
  |---|---|
  | `CREATE INDEX` | ❌ "indexes on virtual generated columns are not supported" |
  | `UNIQUE` | ❌ "unique constraints on virtual generated columns are not supported" |
  | `PRIMARY KEY` | ❌ "primary keys on virtual generated columns are not supported" |
  | `CREATE STATISTICS` | ❌ "statistics creation on virtual generated columns is not supported" |
  | `SET NOT NULL` | ✅ allowed |
  | `CHECK` referencing it | ✅ allowed |
  | `sum()` / aggregates | ✅ allowed |
  | Logical replication | ❌ stored only |

  None of the rejections hurt here — `final_score` is only ever summed within one
  attempt (≤ ~100 rows). But the missing index is why `pendingManual` cannot be
  derived from it, and why `requires_manual` exists. Do not add
  `ORDER BY final_score` to a cross-attempt query without reading this table.
- **`requires_manual` is new [D-19].** §7's `score.pendingManual` needs an
  indexable predicate, and `final_score IS NULL` is not one. Set at answer
  creation from the question type (`short_answer` ⇒ true) so the grading queue is
  a partial-index scan rather than a join back to `test_version_questions`.
- **`graded_by` / `graded_at` are new [D-19].** §8's grading screen records points
  and a comment; who graded and when is the minimum for a two-person future
  (§1.1's third role) and costs two columns.
- `payload jsonb` is correct here and not a violation of §13.3's "do not stuff
  options into jsonb". A student answer is a closed variant type (§7's `Answer`)
  written and read as a unit, never joined, never filtered. The zod schema is the
  contract; the `CHECK` only ensures it is an object, not a bare scalar.
- **`question_id ON DELETE RESTRICT`, referencing `test_version_questions`** — an
  answer belongs to the frozen version, never to the mutable bank. This is the
  structural half of §7's versioning invariant.
- `attempt_answers_question_idx` supports the `RESTRICT` and the per-question
  analytics the normalized snapshot exists to enable.

### `00022_create_attempt_audio_plays.sql`

```sql
CREATE TABLE app.attempt_audio_plays (
  attempt_id     uuid NOT NULL REFERENCES app.attempts(id) ON DELETE CASCADE,
  question_id    uuid NOT NULL
                   REFERENCES app.test_version_questions(id) ON DELETE RESTRICT,
  plays          integer NOT NULL DEFAULT 0 CHECK (plays >= 0),
  last_played_at timestamptz,

  PRIMARY KEY (attempt_id, question_id)
);

CREATE INDEX attempt_audio_plays_question_idx
  ON app.attempt_audio_plays (question_id);
```

Unchanged from §13.3 apart from the FK index. `plays` has **no upper bound
`CHECK` against `audio_max_plays`** — deliberately. §11.4 is explicit that
over-limit plays are reported to the teacher, never enforced retroactively, so a
constraint that rejected the write would turn a reporting signal into a 500 on a
fire-and-forget endpoint.

The increment is `INSERT … ON CONFLICT (attempt_id, question_id) DO UPDATE SET
plays = attempt_audio_plays.plays + 1, last_played_at = now() RETURNING plays` —
one statement, atomic, returns the authoritative count §11.4 requires.

### `00023_create_attempt_events.sql`

```sql
CREATE TABLE app.attempt_events (
  id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  attempt_id  uuid NOT NULL REFERENCES app.attempts(id) ON DELETE CASCADE,
  session_id  uuid NOT NULL,                                         -- [D-01]
  kind        text NOT NULL CHECK (kind <> '' AND length(kind) <= 40),
  occurred_at timestamptz NOT NULL,       -- client time, offset-corrected
  received_at timestamptz NOT NULL DEFAULT now(),
  client_seq  integer NOT NULL CHECK (client_seq >= 0),
  question_id uuid REFERENCES app.test_version_questions(id) ON DELETE SET NULL,
  meta        jsonb,

  UNIQUE (attempt_id, session_id, client_seq)                        -- [D-01]
);

CREATE INDEX attempt_events_timeline_idx
  ON app.attempt_events (attempt_id, occurred_at);
CREATE INDEX attempt_events_question_idx
  ON app.attempt_events (question_id) WHERE question_id IS NOT NULL;
```

**[D-01] is the most important deviation in this document.**

§13.3 declares `UNIQUE (attempt_id, client_seq)`. §10.6 says `clientSeq` is a
monotonic counter buffered in memory and `sessionStorage`. `sessionStorage` does
not survive a tab close, a crash, or a device change — all three of which §10.1
explicitly expects and names (`resume`, `session_takeover`). On any of them the
counter restarts at 1, every event of the resumed session collides with an
existing row, and the insert fails.

The failure is silent — §10.6 mandates fire-and-forget — and it destroys exactly
the portion of the timeline the teacher most wants: what happened *after* the
student came back. Adding `session_id` to the key scopes the sequence to the
session that generated it, which is what `clientSeq` always meant.

The server writes three kinds itself, each with a NULL `client_seq`: `start`
(once, under an attempt's first session, at `started_at`), `resume` and
`session_takeover`. `start` gives a first session a row, so a flush that names
it after another device took over is known to `Flush` (D-025). The liveness
query excludes all three; its predicate is stricter than the partial index's,
which excludes the last two, so the index still serves it and no migration
changes.

Inserts additionally use `ON CONFLICT (attempt_id, session_id, client_seq) DO
NOTHING`, so a retried `sendBeacon` (which cannot report success, and so is
retried on the next flush) cannot fail a whole batch on one duplicate row.

- `kind` is `text`, not an enum — see §2. Length-bounded so a malformed client
  cannot write an essay into an indexed-adjacent column.
- `question_id` FK with `ON DELETE SET NULL`: version questions are never
  deleted, so this never fires; it is there so "the question on screen" (§10.4)
  is a real reference rather than a loose uuid.
- `bigint IDENTITY` PK per §13.3 — narrow sequential key for an append-only log
  read only by `attempt_id`. No `UPDATE` or `DELETE` is ever issued; §11 enforces
  that with grants rather than convention.

---

## 11. Privileges and the student-payload rule

### `00009_grant_app_role.sql`

```sql
GRANT USAGE ON SCHEMA app TO quizzivy_app;

GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA app TO quizzivy_app;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA app TO quizzivy_app;

-- Custom types need their own USAGE; schema USAGE is not enough.
GRANT USAGE ON TYPE app.user_role TO quizzivy_app;   -- and the other six

-- Append-only (§13.4). audit_log exists by Phase 1; attempt_events gets the
-- same REVOKE in the migration that creates it (Phase 3).
REVOKE UPDATE, DELETE ON app.audit_log FROM quizzivy_app;

ALTER DEFAULT PRIVILEGES FOR ROLE quizzivy_migrate IN SCHEMA app
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO quizzivy_app;
ALTER DEFAULT PRIVILEGES FOR ROLE quizzivy_migrate IN SCHEMA app
  GRANT USAGE, SELECT ON SEQUENCES TO quizzivy_app;
```

Note the ordering: the blanket `GRANT … ON ALL TABLES` runs first and the two
`REVOKE`s narrow it afterwards. Reversing them silently re-grants.

§13.3 asserts that no `UPDATE` or `DELETE` is ever issued against
`attempt_events`. This makes that a privilege rather than a promise. Same for
`audit_log`: an audit trail the application can rewrite is not an audit trail.

The app role never owns anything and cannot run DDL, per §13.5.

### `00079_revoke_temporary_from_public.sql`

It revokes `TEMPORARY` on the database from `PUBLIC`, so `quizzivy_app` can
create nothing in `pg_temp`, the schema a `SECURITY DEFINER` function with a
loose `search_path` is attacked from (PR #193 closed one such hole); the
application creates no temporary object. The database's owner keeps the
privilege, so the migrate role's own temporary tables (`pg18_test.go`) still
work.

### The student-payload rule (§13.5)

`sample_answer`, `transcript`, `is_correct`, and accepted blank answers must
never reach a student response. Three layers, because one is not enough:

1. **No `SELECT *` in application code** (§13.8). Every student-facing query
   names its columns. The `test_version_options` projection for a student is
   `id, ordinal, text` — `is_correct` is not in the list and cannot be
   accidentally serialized by adding a struct field.
2. **Separate Go types.** `StudentQuestion` and `AdminQuestion` are distinct
   structs in distinct packages, not one struct with `json:"-"` tags. A forgotten
   tag is invisible; a missing field is a compile error.
3. **A test that asserts the keys are absent** from `GET /app/attempts/:id`,
   required by §13.5 and listed as E2E 9 in §14. It walks the response JSON
   recursively and fails on `isCorrect`, `sampleAnswer`, `acceptedAnswers`, or
   `transcript` at any depth — not just at the top level, which is where a
   nested-object regression would hide.

`transcript` is the one exception and only on `GET /app/attempts/:id/result`,
gated on `audio_show_transcript_after` (§11.3). It is served from the result
endpoint and never from the attempt endpoint, so the take-test payload has no
code path that could leak it.

---

## 12. Deviation register

Every departure from the §13.3 sketch, with the reason in one line. Anything not
listed here matches the spec.

| # | Deviation | Why |
|---|---|---|
| D-01 | `attempt_events`: add `session_id`, key becomes `UNIQUE (attempt_id, session_id, client_seq)`, insert `ON CONFLICT DO NOTHING` | `sessionStorage`-scoped `clientSeq` restarts at 1 on resume/takeover, silently discarding the resumed session's whole timeline (§10) |
| D-02 | `attempts`: add `shuffle_seed bigint NOT NULL` | Shuffle must be reproducible across reload and grading; §7 stores the flags but no seed, so a reload rebinds answers to the wrong options |
| D-03 | `attempts`: add `beacon_token_hash bytea NOT NULL` | `sendBeacon` cannot send `Authorization`, and the access token has usually expired by `pagehide` (§10.6) |
| D-04 | `questions` / `test_version_questions`: audio policy columns nullable + biconditional `CHECK` | §13.3's `NOT NULL DEFAULT` cannot express §7's `audio?: AudioPolicy` ("present iff `media.kind === 'audio'`") |
| D-05 | `media_assets`: add `UNIQUE (id, kind)`; referencing tables carry `media_asset_kind` and a composite FK | Makes "audio policy ⇒ audio asset" a database constraint instead of an application convention |
| D-06 | `media_assets.checksum_sha256`: plain index, never `UNIQUE` | §13.3's "dedupe" comment contradicts §11.1's immutability rule; immutability wins, checksum becomes a warning + integrity check |
| D-07 | `test_version_questions.source_question_id`: `ON DELETE SET NULL`, nullable | `RESTRICT` would let a frozen version veto bank cleanup forever; §13.3 wants the link "without coupling to it" |
| D-08 | `user_identities`: add `UNIQUE (user_id, provider)`, drop the standalone `(user_id)` index | §15's unlink endpoint assumes one Google identity per user; the composite makes the single-column index redundant |
| D-09 | `class_join_codes`: add `CHECK (expires_at > created_at)` and `CHECK (uses_count <= max_uses)` | §6.5 treats the code as a bearer secret; exhaustion must not be enforceable only in a handler |
| D-10 | Add `class_members.added_by` + `join_code_id`; `ip` columns are `inet` not `text` | §6.4 wants unexpected enrolments spottable — after a rotation, *which* code someone used is the useful fact |
| D-11 | `questions`: add `gin (app.immutable_unaccent(lower(prompt)) gin_trgm_ops)` alongside the tsvector index; requires `pg_trgm` + `unaccent` + an IMMUTABLE wrapper | `'simple'` does no diacritic folding, and `pg_trgm` alone does **not** either — `'nghé' ILIKE '%nghe%'` is false. Vietnamese-first search needs explicit accent folding (§12) |
| D-12 | All bank/test/media indexes partial on `deleted_at IS NULL` | Every query filters deleted rows, so the predicate is free and the index stays smaller |
| D-13 | Ordinal uniques on draft-editable tables are `DEFERRABLE INITIALLY IMMEDIATE` | Drag-to-reorder (§8) transiently violates uniqueness mid-transaction |
| D-14 | Add `test_sections` + `test_section_questions` | §13.3 defines no draft structure, but §8's builder autosaves one every 1.5s |
| D-15 | Add `app.integrity_action` enum | §7's `onLimitExceeded` is a closed three-value set (§13.2) |
| D-16 | `users`: `CHECK (NOT must_change_password OR password_hash IS NOT NULL)` | Encodes §5.4's "Google-only users never hit this" |
| D-17 | `test_versions`: add `UNIQUE (id, test_id)`; `assignments` uses a composite FK | Prevents an assignment referencing a version of a different test |
| D-18 | `assignments`: no `status` column; add `closed_at` | §7's status is a pure function of the window; storing it needs a scheduler and invents a stale-state bug class |
| D-19 | `attempt_answers`: add `requires_manual`, `graded_by`, `graded_at` | `final_score` is VIRTUAL and unindexable, so `pendingManual` needs a real-column predicate |
| D-20 | Add `maintenance_windows`, read-only for the app role; written only through `cmd/maintenance`, whose extensions are audited as System | §13 has no maintenance state; the API must be able to answer 503 without being able to schedule, move or cancel a window itself (T-R1.12) |
| D-21 | Reference data the app cannot run without is written by a migration, not `seed/`: the permission catalogue (`permissions`), the four built-in `roles` and their grants (`role_permissions`) | §13.7 keeps seed data out of migrations, but a production database with no roles cannot sign anyone in; plan 70 §3 (T-R2.1) |
| D-22 | `tests`, `questions`, `question_groups` and `media_assets` gain `owner_id` beside `created_by` / `uploaded_by`; `users` gains a nullable `created_by` | Ownership is who a row belongs to and provenance is who made it. R5's ownership transfer and R7's co-editing move the first and must not rewrite the second (T-R2.9). Expand half (00060 to 00063): each owner column is `NOT NULL NOT VALID`, with a fill trigger for the v0.7.0 binary. Contract half (00106, T-R4.49, §43): the constraints validated and the triggers and their functions dropped |
| D-23 | `classes.teacher_id` is backfilled from the oldest active Admin, with no `classes.created_by` | `app.classes` never recorded a creator, and the oldest active Admin is who v0.7.0 shows as every class's teacher, so no teacher changes; a class's creator from R2 on is its `class.created` audit row (Thuong, 2026-09-28; T-R2.9). Expand half (00065): `classes_teacher_id_not_null` `NOT VALID` and the trigger `classes_fill_teacher`. Contract half (00106, §43): validated, and trigger and function dropped |
| D-24 | Add the view `app.student_like_roles`, the one strict-student predicate: the built-in Student, or a custom role holding nothing but `learning.take_tests`; the other built-in roles are excluded by key | The Admin stores only its "Take tests" cell, so a predicate on grants alone would make it a student target; every student read and write, the legacy-role sync and the anonymiser use this one definition (plan 70 §4.3, T-R2.1) |
| D-25 | `users.role_id` references `app.roles` and replaces the `app.user_role` enum. Expand half (00056): added nullable, backfilled and `NOT NULL NOT VALID`, with `users_sync_legacy_role` keeping `role` in step. Contract half (00105, T-R4.49, §42): the constraint validated, and the trigger, `role`, its index and the enum dropped | §13.3's two-value enum holds no Teacher, Assistant or custom role, and v0.7.0 keeps writing `role` while both binaries run (plan 70 §3, T-R2.2) |
| D-26 | `users_last_admin`, an AFTER UPDATE OR DELETE trigger, refuses any change that leaves no active Admin; its function is `SECURITY DEFINER`, owned by `quizzivy_migrate`, with a pinned `search_path` and EXECUTE revoked from PUBLIC | The guard must hold on every path, a hand-written `UPDATE` included, and its row lock on `app.roles` needs the UPDATE privilege `00054` withholds from the app role (§30, T-R2.2) |
| D-27 | `class_join_codes` gains `code_ciphertext`, `key_id` and `lookup_scheme`: a new code is sealed with AES-256-GCM under `JOIN_CODE_KEY`, and its `code_hash` is an HMAC-SHA256 under that key's lookup key; legacy rows keep the SHA-256; from `00141` (T-R5.1) only a revoked row may lack a ciphertext | D5 has a teacher read a code back, which a hash cannot give; the key never reaches the database, so a dump can neither open a sealed code nor search the code space against its keyed hash (§33, T-R2.14a) |
| D-28 | Add `notifications` and `notification_preferences`. `notifications.params` and `target` are `jsonb`, bounded objects rather than columns, and `kind` is a checked dotted `text`, not an enum | §13.3 has no notification. Each kind carries its own few fields and every release adds kinds, so columns would be mostly NULL and an enum a migration per kind; the contract's closed `NotificationParams` and the Go type per kind are the schema. A name in `params` is a copy, not a reference: R5's anonymisation (T-R5.17a) deletes or scrubs the notifications that name an anonymised user (§34, T-R4.10a) |
| D-29 | `media_assets` gains `display_name`, `default_max_plays`, `replaced_by`, `width` and `height`, and its size limit depends on the kind: audio 50 MiB, an image 10 MiB | §13.3's row is a stored file and nothing else, and §11.1 allowed 10 MB for either kind. The deck's Media page names a file, gives it a play limit, shows an image's size and replaces a file in place (DG-63, DG-09); a replaced row stays, because published versions still point at it (§6, T-R4.17a, T-R4.17b) |
| D-30 | `users` gains nullable profile fields and bounded object `preferences` | The caller's private profile and account settings are required by T-R4.7; student-facing teacher names use the chosen display name without exposing private account fields |
| D-31 | Questions and frozen version questions gain nullable level and skill; the choice cap applies to authoring only | DG-62/DG-63 and T-R4.15 preserve historical question content while adding teacher metadata and filters |
| D-32 | `test_versions` gains a nullable `change_note`, 1 to 200 characters | The test detail's version history shows what the teacher said changed when publishing (DG-66, T-R4.16a). Nullable with no default and no backfill, so the previous release's insert keeps working and a version published before it reads NULL; the command stores NULL for a blank note, so the check never meets an empty string |
| D-33 | `questions` and `test_version_questions` gain a nullable `media_alt`, 1 to 1000 characters | The deck's builder draws "Alt text: describe the image for screen readers" under a question's image and the model had no field for it (DG-111, T-R4.62a). The bound is `ContentImage.alt`'s. It lives on the question and is frozen at publish like every other part of the question, so a later edit of the bank question never reaches a version. Nullable with no default and no backfill, so the previous release's insert keeps working and a row written before it reads NULL. No check ties it to an image in R4: the write path refuses it for any other media (a field error on `mediaAlt`) and the bank store keeps it only beside an image, and a database check would make an R3 write that swaps an image for audio fail during the rolling deploy. The rule becomes a database invariant one release later, as a contract step (§37) |
| D-34 | `assignments` gains `review_release` (`on_submit` or `after_close`, default `on_submit`) and `review_show_class_average` (default false) | The deck's Review step releases results after submitting or after the window closes, and shows the class average only on request (DG-65, T-R4.11). Constant defaults, so the previous release's insert keeps its meaning (results at once, no average) and nothing is rewritten; no fill trigger |
| D-35 | `assignments` gains a nullable `student_note`, 1 to 500 characters once trimmed of the whitespace JavaScript's `trim()` removes (the set of `shared/answered`, not `btrim`'s space alone) | The Student deck's Test intro draws a note from the teacher and the Teacher deck had no field for it (DG-71, T-R4.11). Nullable with no default, so the previous release's insert keeps working; the command trims the same set and stores NULL for a note that is blank once trimmed, so the check never meets an empty string, and a note of a tab, a newline or a no-break space is refused by the check as it is dropped by the command |
| D-36 | Add `assignment_student_overrides (assignment_id, student_id, closes_at, duration_minutes, extra_attempts, reason, created_by, created_at, updated_at)` | §13.3 has no per-student accommodation, and R4 lets a teacher give one student more time, more attempts or a reopened window without touching the assignment everyone else has (T-R4.12). A separate table, not columns on `assignments`, because the rows are per student and optional: no row is the assignment as it is. A new table adds nothing the previous release reads or writes, so the rolling deploy needs no expand step (§38) |
| D-37 | `refresh_tokens` gains a nullable `geo_label`, 1 to 80 characters | The Signed-in devices list names where a device last signed in or refreshed (T-R4.9, DG-58). A label is the edge's city and country at the request, so it is data about the request and lives beside `ip` and `user_agent` on the token row, which each rotation rewrites; a column on `users` or a table of devices would need a second writer and a second delete path. Nullable with no default, so the previous release's insert keeps working; the command stores NULL for no label, never an empty string, so the check never meets one (§39) |
| D-38 | `00103_compose_text_nfc.sql` has a Down that does nothing, where every other file's Down undoes its Up (§13, AGENTS "Migrations") | The file changes data and no schema, and nothing records which rows were decomposed before it ran, so there is nothing to restore: NFC and NFD are the same text, a rolled-back binary reads composed text exactly as it read decomposed text, and the one row it deletes (a decomposed accepted answer whose composed twin exists) was equal to the grader's eyes, so it is not brought back. A Down that decomposed every row would be wrong, since it would also decompose what was composed before. The file says so in the Down, and up/down/up still passes because the Down leaves the schema and every row as they are (§40) |
| D-39 | `classes` gains a nullable `schedule_label`, 1 to 120 characters, and a nullable `room`, 1 to 60 | The deck's class card and the student's class say when and where a class meets, and the model had no field for either (T-R4.18). Free text the teacher words, not a structured timetable, so one column each. Nullable with no default, so the previous release's insert keeps working; the commands trim and store NULL for a blank value, so the checks never meet an empty string (§41) |
| D-40 | `word_import_drafts` gains nullable `open_action_count` and `open_confirm_count`, `integer` and not negative | The history lists each import with "{n} need action" and "{n} to confirm" (T-R4.21), which are derived from the review body, and a body can be 8 MiB, so the page cannot parse one per row. The counts are written with the body in the same statement (processing result, review save, adoption), from `domain.Assess(body).Summary`. `integer` and not `smallint`, because a valid draft can exceed 32,767 derived findings and a count must not become a new authoring limit. Nullable with no default and no backfill: NULL means a draft this binary has not assessed, which is not zero, and the previous release's insert keeps working (§26) |
| D-41 | `word_import_sources.format` admits `text`, and `characters integer` (1 to 100000) is non-null exactly for a text source | A pasted test is a fourth source format, stored as a private `.txt` like any original (T-R4.55, [`17-word-import.md`](Plan-17-Word-Import) §1.41). The character count is the NFC code-point count the intake measured, so the history can say "{n} characters" without reading the object; bytes and hash cannot rebuild it. Nullable with no default, so a file insert from the previous release stays valid. `00090`'s Down restores the file-only CHECK `NOT VALID`, so retained text rows do not block it. `00091`'s Down drops the column, and its Up then refuses, atomically, while any text row is retained, because `word_import_sources_characters_format` is validated at once and no count can be rebuilt: nothing invents one (§23) |
| D-42 | `questions` and `test_version_questions` gain a nullable `audio_allow_pause`, present only with audio; `group_recordings` and `test_version_group_recordings` gain `allow_pause boolean NOT NULL DEFAULT true` | "Students can pause" is a fourth audio control, on a question's audio and on a group's recording (DG-111, DG-183, T-D4.13). The question columns are nullable and read as `COALESCE(…, true)` because the previous binary inserts those rows during the rolling deploy and writes no value, and because `questions_audio_policy_iff_audio` is a biconditional over the other two policy columns, which this one is kept out of; `questions_allow_pause_only_with_audio` and `tvq_allow_pause_only_with_audio` hold the one direction the way `questions_max_plays_only_with_audio` does. A recording always has its whole policy, so its column is NOT NULL with a constant default, which PostgreSQL stores without a rewrite. A write that leaves the field out keeps the stored value (§44), so a client that strips the key cannot switch pausing back on |
| D-43 | `media_assets` gains nullable `unreferenced_at` and `purged_at`, and the six tables that name a file get a trigger that refuses a purged one and clears the wait of a retired one | A replaced or deleted file keeps its object until seven days after nothing names it, then the sweep removes the object and marks the row; the row stays for the audit trail and the `replaced_by` chain, and the trigger is what makes "nothing can name a removed file" the database's rule and not a convention every writer must keep (F-68, §45) |
| D-44 | Add `ai_settings`, one row (a boolean primary key that only `true` satisfies), written by `00118` with the plan: a 200,000-credit pool, a 20,000-credit default allowance, a warning at 80% and requests on | The AI assistant's rules are the centre's, not a teacher's, and the app cannot run the budget without them, so the migration writes the row (D-21, D21 in plan 70 §1). The pool has one rule, pause everyone (DG-196), so there is no column for what happens when it runs out. The allowance bounds (1,000 to 10,000,000) and the warning share (1 to 99) are checks; the narrower ranges the Admin may pick (50 to 99) are the command's (§46, T-D4.31) |
| D-45 | Add `ai_credit_periods (month, pool_credits, added_credits, used_credits, reserved_credits)` with `ai_credit_periods_within_pool CHECK (used_credits + reserved_credits <= pool_credits + added_credits)` | D21: the pool is never overspent without an Admin's approval, so the hard stop is a constraint and not a check in a handler. `month` is the first day of the month in the centre's zone, enforced as a date on day 1; `pool_credits` is copied from `ai_settings` when the month's first use creates the row, so a later change of the plan never rewrites a month that has begun; `added_credits` is the Admin's approval and does not carry over (§46, T-D4.31) |
| D-46 | Add `ai_teacher_credits (month, user_id, allowance_credits, granted_credits, custom, paused, used_credits, reserved_credits, warned_at)` with `ai_teacher_credits_within_allowance CHECK (used_credits + reserved_credits <= allowance_credits)` and `ai_teacher_credits_user_idx (user_id, month DESC)` | The same constraint for a teacher's allowance. Three columns go beyond the task's list because the model needs them: `granted_credits` keeps what approved requests added to this month apart from the teacher's own allowance, so a change of the default rule and a new month treat it right; `warned_at` makes the warning at `warn_percent` once a month a fact of the row and not a read-then-write; and `custom` and `paused` belong to the person, so a month's first row copies them from the teacher's latest earlier row, which the index serves (§46, T-D4.31) |
| D-47 | Add `ai_reservations (id, month, user_id, feature, credits, created_at)` with a composite foreign key to `ai_teacher_credits (month, user_id)` and a `feature` slug checked by pattern, not an enum | A call holds its ceiling until it settles or is released, and a row that outlives its call is returned by the sweep after ten minutes. The foreign key is `RESTRICT` on purpose: deleting a teacher's month while a call holds credits would strand them in the pool for ever. `feature` is a slug for the reason `notifications.kind` is (D-28): a feature added by a release adds no migration |
| D-48 | Add `ai_usage_ledger`, append-only: `UPDATE` and `DELETE` are revoked from the app role in the file that creates it | One row per settled call with the actor, the feature, the tier, the four token counts the provider reported, the credits charged and the provider's request id, so a month's invoice reconciles with the pool. A ledger the application can rewrite proves nothing, which is why `audit_log` and `attempt_events` are the same (D-01, §11). `user_id` is `ON DELETE SET NULL`, run by the table's owner, so a row outlives its actor |
| D-49 | Add `ai_credit_requests`, with a partial unique index `ai_credit_requests_one_pending_idx (user_id, month) WHERE status = 'pending'` | At most one request per teacher per month is waiting (DG-200), which the index makes a fact of the data and not a race between two clicks. `decided_by` is `ON DELETE SET NULL` and is NULL when the console decided, which the audit row says. It is the one foreign key left unindexed on purpose: the table gains a row per request, and removing an Admin scans a few hundred |
| D-50 | `questions` gains a nullable `copied_from_id`, a self-reference `ON DELETE SET NULL`, and a partial index on the copies | A member copy of a bank question names the question it was made from, so that dragging an unedited copy out of its group (E1, [`74e-e1-group-move.md`](Plan-74e-E1-Group-Move), "After release") puts the original back and no second bank question is left. The link is informational, like `test_version_questions.source_question_id` (D-07): it is cleared when the copy leaves its group and becomes an independent question, and `SET NULL` means a deleted origin never waits on a copy. Nullable with no default and no backfill, so the v0.11.6 binary's insert, which names no such column, keeps working; a copy it wrote reads NULL and is never restored. The REFERENCES is inline in the `ADD COLUMN`, so PostgreSQL skips the validation scan of a column it is adding. The index is partial because almost every question is not a copy, and `ON DELETE SET NULL` updates the copies by equality, which implies its predicate. See §48 |
| D-51 | Add `email_outbox`, one row per message to send, with a partial index on the pending rows | A message is written in the transaction that decided to send it, so a rolled-back decision sends nothing, and the API and the worker both drain the table (T-R5.2). `template` is a checked slug and not an enum, as `notifications.kind` is (D-28), because the template list is Go's and R7 adds templates without a migration. `to_address` is a copy, since `to_user_id` is `ON DELETE SET NULL` and an unsent message must outlive its user's row. `secret_ciphertext` holds a set-password token sealed under `SECRETS_KEY` with the row id as associated data, and is cleared in the statement that marks the row sent or failed. `dedupe_key` is a plain unique column: a second message with the same key is not written. `attempts` is bounded at 10 to match the dispatcher. See §49 |
| D-52 | `users` gains four nullable columns, `last_active_at`, `last_sign_in_at`, `last_sign_in_method` (CHECK in `password`, `google`, `set_password_link`) and `password_changed_at`; a new `user_activity_days (user_id, day)` records the local days a user was active | DG-54: the Students list's "Last active" and "Not signed in", the Settings "Changed …" line and R5's daily chart need facts the schema did not keep (the Students list used the last attempt). All four are nullable with no default, so the v0.10.0 binary's insert, which names none, keeps working; NULL `last_sign_in_at` is "never signed in". The migration backfills `last_sign_in_at` and `last_active_at` with the newest of the user's refresh token `issued_at`, attempt `started_at` and audit entry as actor, with the `updated_at` trigger off, so an account used before R5 does not read "Not signed in"; the method and `password_changed_at` stay NULL because nothing records them. The day table is keyed by the pair, indexed on `day` for range reads, and cascades with the user; a day is the local date in `APP_TIMEZONE`. See §50 |
| D-53 | `organization_settings` is a singleton keyed by `id boolean PRIMARY KEY DEFAULT true CHECK (id)`, written by the migration, and the app role has neither `INSERT` nor `DELETE` on it | The centre has exactly one settings document, and the front door and sign-in cannot run without it, so it is reference data the migration owns (D-21) and not a seed. A boolean key that only `true` satisfies makes a second row impossible without a trigger, and revoking the two statements means the application can only change the row, never lose it or add a rival. Every optional text is nullable and every bound is a CHECK, so the database refuses what the application would have refused. `CHECK (google_sign_in OR password_sign_in)` is the last line of the rule that keeps a way in. See §51 |
| D-54 | Add `data_exports`, one row for each request, with a partial unique index `data_exports_active_idx ON ((true)) WHERE status IN ('queued','running')` | At most one export is queued or running in the whole centre (T-R5.15): a full export of personal data is heavy and two Admins asking at once must not both build a ZIP, so the index makes "one at a time" a fact of the data and `409 EXPORT_IN_PROGRESS` its report. It is also the worker's queue, which holds one row at most. `status` is a checked text, not an enum, as `notifications.kind` is (D-28). `attempts` counts claims so an export a dying worker keeps re-claiming is failed after the third. `error_code` is a short code and never a message, so nothing about the data reaches the table. `requested_by` is `ON DELETE CASCADE`: an export of a deleted account has no reader. `data_exports_ready_has_file` ties `ready` to its key, size and expiry. See §52 |
| D-55 | Add `set_password_tokens`, one row per set-password link, with a full index on `user_id` and the 24-hour bound as a `CHECK` | A link is the credential of an account that has none yet (T-R5.3, D15), so the database holds only the SHA-256 of a 256-bit token (`token_hash bytea`, 32 bytes, unique), never the token, which waits sealed in `email_outbox` until the message is sent (D-51). `expires_at <= created_at + interval '24 hours'` is the database's own last line against a longer-lived link; the application writes `created_at` itself, from the clock it computes `expires_at` with, truncated to the microsecond, so the bound holds exactly. `used_at` and `revoked_at` are separate because the claim is one `UPDATE … SET used_at … WHERE used_at IS NULL AND revoked_at IS NULL AND expires_at > $now`, which two submits of one link race for and one wins, while a newer link, a password set and a disable revoke by `revoked_at`; the lookup reads all three alike. `user_id` cascades, since a link without its account is meaningless; `created_by` is provenance (an Admin, the account itself, or NULL for a job) and `SET NULL`s, so a deleted account's issuer leaves rows nobody can use. **Deviation from the plan:** T-R5.3 asked for a *partial* index on `(user_id) WHERE used_at IS NULL AND revoked_at IS NULL`. The index is full instead, because `ON DELETE CASCADE` from `users` must find rows of every state and a partial index would leave a delete of a user scanning the table; the unused-link reads (revoke-and-replace) still use it, over a handful of rows per account. See §53 |
| D-56 | Add `user_import_jobs`, one row for each Admin's import of accounts from a file, with `UNIQUE (created_by, request_id)` and a partial index on the open jobs | The API reads and judges the file and the worker creates the accounts (T-R5.14), so a job is both the request and the worker's queue: `user_import_jobs_open_idx (created_at) WHERE status IN ('queued','running')` holds the rows the worker may take and nothing else. `(created_by, request_id)` is unique so a retried request returns the job it stored the first time, and the caller's `requestId` is held for as long as the dialog is open. `total_rows` is the rows stored (1 to 2,000): the rows that passed every rule, including those whose address already belonged to an account, which are stored settled as skipped; a refused row is only counted in `invalid_count`, so the file's text does not outlive the request. `created_count + skipped_count` may not pass `total_rows`, and a `done` job has settled every row (`user_import_jobs_done_settled`). `attempts` (0 to 3) counts claims, and `error_code` is a short code and never a message, so nothing about the file reaches the table (`failed` has one and no other status does). `default_role_id` is kept because the worker re-checks the importer's right to every role of the job when it runs; it is `RESTRICT` and roles are never deleted. `created_by` is `ON DELETE CASCADE`: the job of a deleted account has no reader. `sheet_expires_at` and `sheet_downloaded_at` exist only for `delivery = 'sheet'`. See §54 |
| D-57 | Add `user_import_rows`, the rows of a job that passed, with `PRIMARY KEY (job_id, ordinal)` and a sealed password that only a created row may hold | `ordinal` counts the stored rows from 0 (not the file's lines) and is also a row's place in the hand-out sheet. `full_name` and `email` are kept as the file spelled them, trimmed and composed (NFC), and the account takes the same. `outcome` is `pending` until the worker settles the row as `created` (`user_id` is the account) or `skipped_exists`. `secret_ciphertext` holds the temporary password of a row created for a sheet, sealed under `SECRETS_KEY` with the job id and ordinal as associated data; `user_import_rows_secret_only_when_created` makes a password exist only beside the account it opens, and the transaction that hands the sheet out erases it. `user_id` and `class_id` are `ON DELETE SET NULL`, so a row outlives the account and the class it created or named, each with a partial index for the cascade. The housekeeping step `import_sheets` erases the ciphertexts of a sheet nobody downloaded within its 24 hours (D-038); a download and a failure erase them at once. The rows keep names and addresses until the housekeeping step `import_jobs` removes the job 30 days after it finished, the rows by the cascade. That cascade and the `SET NULL` of a class or user delete visit the same rows in different orders and can deadlock, a known limit (D-044). See §54 |
| D-58 | Add `users_search_trgm_idx`, a gin `gin_trgm_ops` index on `app.immutable_unaccent(lower(full_name \|\| ' ' \|\| email))`, built `CONCURRENTLY` | The Users search of the Admin console (`listUsers`, `q`, T-R5.9a) is a `LIKE '%…%'` over that expression, which no b-tree serves, and it runs up to three times a request (the count, the facets, a sparse page). §13.6 held an index back until there was evidence; QC measured 99 ms with no filter, 400 ms for `q=nghe` and about 1 s for a search that finds nothing at 100,000 accounts (1.3 to 5 s at 500,000), and an index over this expression took them to 71 ms and 4 ms once the table is analysed (QC-N-5). Creating an index never wakes autovacuum, and without statistics for the expression the page of a search that finds nothing walks `users_pkey` backwards (346 ms at 100,000, 3.8 s at 500,000), so the file ends with `ANALYZE app.users` (QC-N-13). The expression is `repositories.UserSearchText`, shared by the query and the test; `users_search_index_test.go` EXPLAINs it and the count, page and facets statements the directory sends, so a change to the constant, to the index, or to the clause the directory builds fails it (QC-N-14). The index reads `full_name` and `email` only, so an update of any other column stays heap-only; it adds a gin pending-list entry for each insert and each rename. A query of one or two characters has no trigram and still scans. Changing the `unaccent` dictionary needs a `REINDEX`, as for every index on `app.immutable_unaccent` (00001). The file is `NO TRANSACTION` and drops any invalid leftover first, as 00133 does |
| D-59 | Add `avatar_sweeps`, one row for each anonymised account whose profile photo objects the housekeeping removed, `user_id` the primary key and `ON DELETE CASCADE`, and the app role holds `SELECT` and `INSERT` only | Anonymisation (T-R5.17a) runs as the maintenance role, which holds no storage credential, so it clears `users.avatar_key` and leaves the objects under `avatars/{user_id}/`; the API's daily housekeeping deletes them (T-R5.16, D-050). Nothing else records which anonymised accounts still have objects, so without a mark every run would list every anonymised account's prefix for ever, and listing the whole `avatars/` prefix instead would read every live photo daily and lose its place on a restart. The row is written only once the prefix is empty, so a failed list or delete leaves the account due for the next run, and an account is listed once. It is a table of its own, not a column on `users`: the maintenance guard (D-042) pins what an anonymised row holds, and the mark is the API's state, not the account's. `REVOKE UPDATE, DELETE` makes a mark permanent for the application; it goes only with its account. No index beyond the key: the pick reads `users` by the anonymised shape and anti-joins this table, and D-050 names the revisit at about 100,000 anonymised accounts. See §56 |
| D-60 | A third role, `quizzivy_maintenance`, created outside migrations (§1); `00139` grants it table by table and column by column only what `cmd/maintenance`'s commands read and write: `INSERT` alone on `audit_log`, `DELETE` only where a command deletes, nothing on a sequence or on `ai_usage_ledger`, `USAGE` on schemas `app` and `public` and `CREATE` on neither. The file fails when the role is missing, and adds `users_maintenance_guard`, a `BEFORE UPDATE` trigger on `users` fired only for this role, which refuses (`42501`) an update that does not leave the row anonymised | §13.5 had two roles, and before R5 `MAINTENANCE_DATABASE_URL` named the owner or another privileged role. The retention sweep runs unattended from a nightly workflow (T-R5.17a, D16), so its credential holds the least the commands need, and a grant nothing uses is a fault too: `privileges_test.go` compares the role's effective column privileges with its own list of them, which §55's table mirrors, in both directions. There is no conditional grant, so a database that migrates has the role. The `UPDATE` on the login columns that anonymising needs is also what a leaked credential would use to take an account over, so the guard pins the anonymised shape (D-042). It reads no ownership: by direct SQL the role can still anonymise any account but the last active Admin, a teacher's included, and only the sweep and `anonymize-user` skip owners (D-045). See §55 |
| D-61 | An answer the retention sweep removes keeps its `attempt_answers` row, with `payload` replaced by the marker `{"removed": true}` (`retention.RemovedAnswer`); no column is added | Only the response goes: `auto_score`, `manual_score`, the grader's comment and the grader stay, so no result or average moves (plan 75, "Removing answers keeps scores and comments"). The marker is a JSON object, which the existing `jsonb_typeof(payload) = 'object'` check accepts, so neither T-R5.17a nor T-R5.17b needed a migration. It has no `type`, so no real answer shape can be mistaken for it and `answered.SaysSomething` counts it as saying nothing. Every reader goes through one test: `attempts/domain.AnswerRemoved` in Go, and an equality with `retention.RemovedAnswer` in SQL, where `answered.AwaitsGrade` drops it from every count of answers awaiting a mark (`attempt_answers_pending_idx` still serves them, the marker filtering the rows it returns), a grade naming one is refused whole (`409 ANSWER_REMOVED`), the sweep and the settings page's impact count skip a row already removed, and the data export's `removed` column reports it. See §55 |
| D-62 | `app.question_type` gains `tfng`, `matching` and `essay` (`00145`), and that file's Down leaves the three values in place, refusing while any question or version question uses one | PostgreSQL cannot drop an enum value, and rebuilding the type fails, because `ALTER COLUMN … TYPE` re-parses every CHECK that compares `type` and each fails with `operator does not exist`. An unused value is harmless, so the Down still undoes everything an older binary could notice; a full reset drops the type with `00002`. Enum values rather than text, because the column is already the enum and every query, index (`questions_type_id_idx`) and CHECK compares it as one (§58) |
| D-63 | `questions` and `test_version_questions` gain nullable `select_count smallint` (a multiple choice only, 2 to 7) and `max_words smallint` (a short answer only, 1 to 100) | "Choose exactly N" and the word limit are rules of the question (T-R6.1a, plan 76): NULL keeps every existing question's rule, and the frozen copy carries both because marking and the engine read the version, never the bank. Seven is the 8-option cap (DG-63) less one. The word limit is advice: the server stores whatever was typed. Each Down refuses while a row in either table has a value, since the rule cannot be rebuilt once the column goes (§58) |
| D-64 | Two CHECKs that list types widen: `questions_sample_answer_only_short_answer` becomes `questions_sample_answer_only_written` (a short answer or an essay, `00148`), and `questions_context_option_order` lets a `tfng` or `matching` group member keep a `fixed` order (`00149`) | The grader reads an essay's sample answer beside the student's text, as a short answer's; a True / False / Not given question's options are never shuffled and matching's choices keep the order their keys name, so `shuffle` would record an order nobody applies (T-R6.1a, QC-R6M-3). Each Down refuses while a row uses what it allowed and otherwise restores the original rule (§58) |
| D-65 | Add `question_rubric_criteria` and its frozen copy `test_version_rubric_criteria` (up to six labels per question, 1 to 80 characters), the copy with `UPDATE` revoked from the app role | An essay's band is the mean of its criteria's bands when it has criteria (DG-61, interim): criteria are per question, not a centre-wide model, until the design team draws one. The copy carries `UNIQUE (test_version_question_id, id)`, so a grade's composite FK can name only a criterion of the question it grades (§59) |
| D-66 | Matching reuses `question_options` as its choice list, none marked correct, and adds `question_match_items` and `test_version_match_items`, each item keyed to one option by a composite FK `(question_id, correct_option_id)` onto a plain unique index `(question_id, id)` built `CONCURRENTLY` (`00151`); both question tables gain `match_allow_reuse`, present exactly on a matching question | The choices are already options in every path (authoring, duplicate, publish, the student projection), and the composite key keeps an item from pointing into another question. The FK is `NO ACTION`, checked at the end of the statement, so a purge that cascades to options and items together passes whatever order the cascade takes. The index is not attached as a constraint, so dropping a constraint can never take it (§59) |
| D-67 | `attempt_answers` gains `band numeric(3,1)` (3 to 9 in half steps, only beside a `manual_score`), and `attempt_answer_criteria` holds a band per rubric criterion | An essay is graded on a band and the band is converted to points, `manual_score = round(band × points ÷ 9, 2)`, so `final_score` and every total stay points; the band is stored beside them because the result and the grading screen show it and the points cannot give it back. Criteria rows are replaced on a regrade, as `manual_score` is (§59) |
| D-68 | `attempt_answer_criteria`'s criterion FK is composite, `(question_id, criterion_id)` onto `test_version_rubric_criteria (test_version_question_id, id)`, where plan 76 named `criterion_id` alone | The single-column FK would accept a grade that names another question's criterion; the composite one refuses it in the database, and its index follows the FK (§59). Chosen by the R6 migrations thread (T-R6.1b) |
| D-69 | Media named inside a prompt or an explanation gets reference rows, `question_media_references` and the frozen `test_version_question_media_references` (`00154`), rather than the readers scanning `prompt_content` and `explanation_content` | "Used in", the delete refusal, the unreferenced sweep, staff readability and student reach all ask whether an asset is in use; a row with a composite FK onto `media_assets (id, kind)` and `RESTRICT` answers that in the database, and `field` keeps a prompt's media (signed while the paper is sat) apart from an explanation's (signed only through the gated result) (§60, D-064) |
| D-70 | `refresh_tokens` gains `audience text NOT NULL DEFAULT 'any'`, checked against `any`, `student` and `staff` | A session belongs to the web host it was opened at (spec §5.8, web#51): the student host and the staff host share the API host, so the server keeps their sessions apart, and a token must be refused under the other host's cookie. The audience is a property of the session, so it lives on the token row and is copied to each successor, like `family_id`; a column on `users` could not hold two sessions of one account at two hosts. A constant default adds it without rewriting the table and keeps the previous release's insert working; every session that existed reads `any`, the audience of an origin that is neither host |
| D-71 | `leads` holds personal data outside `users`: the name and the phone number of someone who has no account, given through the landing site's consultation form | A request for a call back is not an account, and making one for it would give a stranger a row in `users` and a place in every list of people. The row holds only what the form asked for, with the consent it carried (`privacy_notice_version`, `consented_at`) and how the centre handled it; no IP address and nothing about the device. It is kept 12 months (D18): the retention sweep deletes it as `quizzivy_maintenance`, which is granted `SELECT (id, created_at)` and `DELETE` and cannot read a name or a number, and an Admin deletes one sooner on request. The audit rows of an update and a delete hold the status change and the id only, because the audit log outlives the request |
| D-72 | `content_shares` names its resource through one typed nullable FK per kind (`test_id`, `question_set_id`), plus `kind` and three CHECKs, not a polymorphic `resource_id` (`00160`, §62) | Real foreign keys and cascades (D-05, D-17): a grant cannot outlive or misname its resource, and R10 widens the table with `word_list_id` and `course_id` by replacing the three CHECKs |
| D-73 | A grant stores no owner | The owner is always the resource's current owner, so a grant cannot disagree with it, and R5's transfer moves every grant without a write |
| D-74 | `tests.updated_by` and `questions.updated_by` (`00161`) are left unfilled for the R6 binary, with no fill trigger | During the rolling deploy the old binary writes NULL, which a stale-write answer reads as nobody named; nothing else reads the column. A row R7 wrote and v0.13 then updates keeps the R7 writer; §62 gives the clean-up after a rollback |
| D-75 | `messages` is append-only for `quizzivy_app` (UPDATE and DELETE revoked), beside `attempt_events` and `audit_log`. Only D16's anonymisation deletes, as `quizzivy_maintenance` | The log of teacher–student contact protects both sides, and most students are minors. A message nobody can edit is the record, so posts are not audited (D17) |
| D-76 | `messaging_ties` keeps a pair after the `class_members` row is deleted, instead of a `left_at` on `class_members` | Every membership read would otherwise have to filter `left_at`. A staff member may write first to a former student (the owner, 2026-11-13; O-R7.8) |
| D-77 | `quizzivy_maintenance` reads the messaging tables by column, never a body, a file name or a storage key | 00139's least-privilege rule, and D17: contents stay with their two participants |
| D-78 | `00167` adds two deferred fill triggers for `messaging_ties`, although plan 77 says R7 needs none; `00179` (R8, T-R8.2b) dropped them and their functions, and the table stays (§63, §68) | The R6 binary serves between the migration and the swap and writes no tie, and `messaging-peer` reads only ties, conversations and `created_by`, so a student R6 enrolled in that window would be unreachable |
| D-79 | `email_suppressions` is keyed by the address, with no foreign key to `users`, and holds only an address an outbox row or an account already has (`00172`, §65) | Resend reports an address, not an account. A user whose email changes is no longer suppressed, which is how an Admin lifts a suppression today (O-R7.3); an address Quizzivy never held is not stored |
| D-80 | `quizzivy_maintenance` may queue one email, the credit decision of a request it decided, and nothing else (`00173`, §66) | The owner's decision of 2026-11-16 (O-R7.19): the console's approve and decline email the teacher as the Admin operation does. A guard trigger ties each row to a decided request, its teacher's own address and the decision's own dedupe key, so a leaked credential can mail no one else, take no other email's key and spend no budget |
| D-81 | `00174`'s Down refuses while a flexible assignment exists, and drops `attempts.active_ms` and `active_reported_at` without a check (§67) | The v0.14.0 binary would read a flexible assignment as strict: it would apply the leaving rule its teacher turned off and time each new attempt from its start, while each attempt in progress kept its deadline at the close. The mode cannot be rebuilt once the column goes, so the Down refuses as `00147`'s does for a word limit. Time on the paper is display only, so losing it refuses nothing |
| D-82 | A weekly series' occurrences are not stored. `class_session_series` holds the pattern, occurrences are computed for the range a screen asks for, and `class_sessions` holds only one-offs, per-date changes and occurrences with attendance (`00176`, `00177`, §68) | Reads never write. Editing a series changes every future occurrence without rewriting stored rows, and past attendance stays on its date. Materialising on read was rejected: it writes on GET and leaves stale rows behind every series edit (DG-92) |
| D-83 | A session's id in the API is opaque text, `{seriesId}.{yyyymmdd}` for an occurrence and the row's uuid for a one-off, not a column. `series_date` keeps the occurrence's original date when it moves, and `UNIQUE (series_id, series_date)` names it | An occurrence's id is the same whether or not its row exists yet, so a client can link, edit or take attendance on it before the row is made; the write that needs the row creates it in the same transaction |
| D-84 | Terms never overlapping is an exclusion constraint, `terms_no_overlap EXCLUDE USING gist (daterange(starts_on, ends_on, '[]') WITH &&)` (`00175`), not a check in Go | Two admins saving at once cannot both win, and the API maps the `23P01` to `TERM_OVERLAPS` with no pre-check. Range types carry their own GiST operator class, so no `btree_gist` extension is needed |
| D-85 | A class's sessions and series `CASCADE` with the class, and a mark is `RESTRICT` on its session, so a class with attendance is never hard-deleted (`00177`, `00178`) | Attendance is a record R9's gradebook and reports read, as attempts are, so it holds the class (409 `referencedBy: attendance`); a timetable without marks is the class's own data and goes with it |
| D-86 | A colleague thread is `kind = 'colleague'` with its own ordered pair, `colleague_low_id < colleague_high_id`, one thread per pair by a partial unique index; `00180`'s Down refuses while one exists (§69) | Two staff members in `staff_id` and `student_id` would make every read of the student side wrong for them, and the order turns "one thread per pair" into a plain unique index the first post can target. The v0.15.0 binary cannot read a colleague row and the pair cannot be rebuilt once the columns go, so the Down refuses as `00174`'s does for a flexible assignment |
| D-87 | `assignments` gains `gradebook_category` (`test` or `homework`, default `test`) and `gradebook_weight` (`smallint`, 0 to 100, default 10); a category's share of a term is derived from the weights and never stored (`00181`, §70) | Storing both the per-assignment weights and the category percentages would let them disagree; the deck's header totals are exactly the sum of its column weights. The constant defaults turn every existing assignment into "test, weight 10", whose equal weights reproduce the plain average teachers saw before R9, without a rewrite, and the v0.15.x binary's insert writes them during the rolling deploy, so no fill trigger is needed. The Down drops both columns and refuses nothing: a weight is a teacher's setting, not a student's result |
| D-88 | A picture sent in a message gets a preview the server makes, stored beside the file and recorded on its row (`preview_key`, `preview_width`, `preview_height`, `preview_tried`); the app role may update those four columns alone (`00182`, §71) | The browser cannot read a presigned object's pixels without CORS and would download up to 20 MiB per bubble; a size on the row lets the thread reserve the box before the picture loads, and `preview_tried` lets a backfill reach every older picture exactly once |
| D-89 | `word_reviews` keeps each student's current state with each word, one row per pair, and no log of reviews (`00186`, §72) | The scheduler needs only the last review, and a log would grow with every card of every session to answer no question the product asks. The day a student practised is kept apart, in `practice_days` (`00187`), so resetting or deleting a word takes back no streak |
| D-90 | `00188`'s Down keeps the value `video` in `app.media_kind`, and refuses while a row uses it (§73) | PostgreSQL cannot drop an enum value, and rebuilding the type would rewrite `media_assets` and every composite key onto its `(id, kind)`. An unused value is harmless, and `ADD VALUE IF NOT EXISTS` lets the next Up pass |
| D-91 | A test lesson reaches a class as an ordinary assignment that names the lesson, `assignments.course_lesson_id`, one per lesson and teacher (`00195`, `00196`, §74) | Grading, the gradebook, reports and the integrity rules already work on assignments, and a second way to sit a test would have to repeat them all. The key is `SET NULL`: a deleted lesson never takes a student's attempts with it |
| D-92 | `lesson_progress` is append-only for `quizzivy_app`, and names no class (`00194`, §74) | Nothing in the product takes a finished lesson back, so the grant says so, as it does for `attempt_events`. A student in two classes with one course finishes a lesson once. A test lesson has no row: its attempt is the record |
| D-93 | `course_lessons` keeps `published_at`, set exactly while the lesson is published (`00192`, §74) | A lesson published late must not lock again what a student had already reached (Quizzivy/web#239), and without the moment it was published the late lesson cannot be told from one the student skipped |

---

_Part 1 of 4 of [20 — Data Model](Plan-20-Data-Model) · [Next](Plan-20-Data-Model-Part-2)_


---
<sub>Generated from [`docs/plan/20-data-model.md`](https://github.com/Quizzivy/docs/blob/develop/docs/plan/20-data-model.md) in Quizzivy/docs. Edit that file in its repository; changes made on this page are overwritten.</sub>
<!-- generated by scripts/wiki/build.py; edit the source file in the repository -->
