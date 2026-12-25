# 40 — Open items

Questions only Thuong can answer. Each is tagged **BLOCKING** or
**NON-BLOCKING** with the phase it blocks.

Every item has a stated default, so work never stalls waiting for an answer. If
no answer arrives, the default is what gets built — silence is consent. The two
exceptions are marked *no default*; those genuinely cannot proceed.

Four decisions were already taken during planning and are recorded in
[`00-overview.md`](Plan-00-Overview) rather than here: deployment topology, version snapshot shape,
audio probe implementation, and build order.

Phase R (the redesign) records its decisions in [`70-redesign-overview.md`](Plan-70-Redesign-Overview) §1 and its design
questions in [`docs/design/gaps.md`](Design-Gaps); the questions that came up during a release moved here at that
release's docs task.

---

## State at v1.0 (2026-12-24)

Every item below was read against the code for T-R11.14. Where an entry's own text is older than
this table, the table is current. A task named here is in [82-after-v1.md](Plan-82-After-V1).

**Waiting for Thuong, with a task that carries it**

| Item | The question | Where it goes |
|---|---|---|
| O-R4.1 | A listening file over five minutes | T-V11.8 (Quizzivy/api#187). WAV stays out: nobody has asked |
| O-R4.12 | Signing in without an email address | T-V11.11 (Quizzivy/api#189) |
| O-R7.5, O-R8.3 | Assistants in a class | T-V12.8 (Quizzivy/api#201); v1.0 hides the role (70 §2 rule 9) |
| O-R7.12 | Whether erasing a person also frees their suppressed address | T-V11.13 (Quizzivy/api#190) |
| O-R8.1 | Excused absences | T-V12.3 (Quizzivy/api#195) |
| O-R11.1, O-R11.3 | The legal review of the privacy notice, and a notice for learners' accounts | T-V11.10 (Quizzivy/infra#47) |
| O-R11.2, O-R11.7 | Quotes, and the centre's own photo, on the Landing | T-V11.7 (Quizzivy/web#271) |
| O-R11.4 | The Landing's contact details from the Admin settings | T-V11.6 (Quizzivy/web#270) |
| O-24 (D-07), O-R5.1, O-R7.1 | How large the import and the email budget must be | figures from the pilot, T-V11.1 (Quizzivy/infra#46) |

**Drawn by the deck and not in v1.0.** D1 says that everything drawn is built, so each of these is an
exception to it that only Thuong can grant. They are listed for that, and none has a task.

| Item | What is missing |
|---|---|
| O-R4.13 | Importing questions into the bank from a file |
| O-R4.14 | The import's saved profiles, Word template, audio slot, Move / Split / Merge, "Create another test from this file", "Delete import" |
| O-R7.3 | Telling an Admin that a person's email address no longer takes mail |

**Built as the default, and still Thuong's to change:** O-04 to O-09, O-26, O-R4.4, O-R4.5, O-R4.7,
O-R4.20, O-R4.21, O-R4.23, O-R5.6, O-R5.8, O-R6.1, O-R6.5, O-R6.7 to O-R6.9, O-R7.4, O-R7.6, O-R7.10,
O-R7.14 to O-R7.18, O-R7.20, O-R8.2, O-R8.4, O-R8.5, O-R8.7, O-R8.8, O-F2.2, O-F2.3, O-R10.1 to
O-R10.4, O-R11.5. None stops v1.0.

**For the design team, built from the nearest parts meanwhile:** O-R5.3, O-R6.2 to O-R6.4, O-R6.6,
O-R7.7, O-R8.6, O-R8.10, O-F2.1.

**Wording to put right in the contract, no behaviour:** O-R5.13 (`JoinCode.legacy`, always false),
O-R7.11, O-R8.9. They ride with the next change to `api/openapi.yaml` in those places.

**Decided or closed:** O-10 to O-15, O-17, O-20, O-23, O-25, O-27, O-28, O-29, O-30, O-R4.2, O-R4.3, O-R4.6,
O-R4.8 to O-R4.11, O-R4.15 to O-R4.19, O-R4.22, O-R5.2, O-R5.4, O-R5.5, O-R5.7, O-R5.9 to O-R5.12,
O-R6.10, O-R7.2, O-R7.8, O-R7.9, O-R7.13, O-R7.19, O-R8.11, O-R9.1 to O-R9.4, O-R11.6.

---

## BLOCKING


### O-14 — DNS records for quizzivy.com · before first deploy — **RESOLVED**
**Resolved:** production serves the SPA on `my.quizzivy.com` (students) and
`portal.quizzivy.com` (teachers and admins) since the owner's decision of
2026-11-13 (spec §5.8, web#51; `app.quizzivy.com` before that) and the API on
`api.quizzivy.com` ([`docs/setup/dns.md`](Setup-DNS), [`docs/setup/deploy.md`](Setup-Deploy)). `quizzivy.com` is the landing
site (R11, D10), and `www` answers 301 to it. The text below is the question as it was asked.

**Default:** `app.quizzivy.com` for the SPA, `api.quizzivy.com` for the API, as
already written throughout the plan. See [`docs/setup/dns.md`](Setup-DNS).

The domain is bought but no records exist yet. **This does not block Phase 0 or
Phase 1** — local development runs entirely on `localhost`, and the Google client
already has the localhost redirect registered and verified. It blocks the first
real deploy.

Two things to get right when you do set it up, both of which break quietly
rather than loudly:

- Both hosts must stay under `quizzivy.com`. That is what makes them same-*site*
  and therefore what makes §5.2's `SameSite=Lax` refresh cookie work at all
  (R-07). A split across two registrable domains kills sessions with no error.
- ~~The Google OAuth client needs the production origin.~~ **Done and verified
  2026-08-28**: `https://app.quizzivy.com/auth/google/callback` is registered,
  confirmed by probing Google's token endpoint (returns `invalid_grant`, not
  `redirect_uri_mismatch`).
- The domain is **not on Cloudflare yet** — nameservers are still
  `ns1–ns4.zonedns.vn` and no records exist. Moving them is step 0 in
  [`docs/setup/dns.md`](Setup-DNS) and takes up to 24h, so it is worth starting before the
  hosting question is settled.
- The records themselves are blocked on O-16.

Using the apex `quizzivy.com` for the SPA instead of `app.` is equally valid and
equally same-site. The plan says `app.` so the apex stays free for a landing
page later; say so if you would rather have it the other way, since changing it
after students have bookmarks is unpleasant.

---

### O-13 — GIS `initCodeClient` or our own authorization request · Phase 1 — **RESOLVED**
**Resolved: B, own the authorization request** (see "Answered during planning" below,
[`00-overview.md`](Plan-00-Overview) §5, and AGENTS.md "Verified platform facts"). The options as they were put:

| Option | What | Trade-off |
|---|---|---|
| **A** | GIS `initCodeClient`, no PKCE | Keeps §2. Drops §5.3's PKCE. The code passes through browser JS, so an XSS could steal it — though redeeming it still needs the client secret, which never leaves the backend. |
| **B** | Own the authorization request | Keeps §5.3. Deviates from §2. ~40 lines: verifier, S256 challenge, `state`, popup, callback. |

**Recommended: B.** PKCE is cheap to do properly, it is what §5.3 asked for, and
it drops a dependency on undocumented GIS behaviour. We render our own button
either way — §12 dictates charcoal, not Google's default styling.

Not urgent: [`docs/setup/google-oauth.md`](Setup-Google-OAuth) registers both the JavaScript origins
(A needs them) and the redirect URIs (B needs them), so T-0.2 is not blocked by
this. **Decide before T-1.5.**

If you pick A, `api/openapi.yaml` needs `codeVerifier` made optional on
`POST /auth/google`, and §5.3 should be corrected to stop claiming PKCE.

---


### O-04 — `fill_blank` placeholder syntax · Phase 2
**Default:** `{{1}}`, `{{2}}` … in the Markdown prompt, **1-indexed**, matched to
`question_blanks.ordinal`. A `{{n}}` with no corresponding blank, or a blank with
no placeholder, is a publish-time validation error (T-2.10).

§7 defines `blanks[].ordinal` and keys answers by blank ID, but nothing says how
a blank is *marked in the prompt*. This is the single largest surface the spec
leaves to invention: it determines the editor UX, the renderer, and the shape of
the validation.

`{{n}}` was chosen because it does not collide with Markdown syntax, survives
`rehype-sanitize`, and is typeable without a toolbar. Alternatives worth a
sentence if you disagree: `___` runs (ambiguous with Markdown horizontal rules
and unordered by nature), or `[[1]]` (collides with wiki-link plugins).

Changing this after Phase 2 means migrating stored prompts, so it is worth thirty
seconds now.

---

### O-05 — Assignment closes while an attempt is in flight · Phase 3
**Default:** `deadline_at` wins — the student finishes. `deadline_at` is computed
at attempt creation as `min(now() + duration, closes_at)`, so an attempt started
ten minutes before the window closes gets ten minutes, not the full duration.

§7 has both `window.closesAt` and `durationMinutes` and never says which
dominates. The default is the conservative reading: a student who started legally
is never cut off mid-sentence by a window boundary they cannot see, but neither
can starting one minute before close buy a full hour.

The alternative — full duration regardless of `closes_at` — is defensible and is
one line in T-3.4. Say so if you prefer it; the tests encode whichever is chosen.

---

## NON-BLOCKING

### O-06 — `max_uses` default for join codes · Phase 1
**Default:** **40**, changed from §6.1's `null = unlimited`.

§6.1 defaults `max_uses` to unlimited, which means a forwarded code works
indefinitely until it expires or is rotated. Forwarding — not brute force — is
the realistic threat (R-02), and a use cap is the mitigation that costs nothing
and needs no new state machine, which is precisely what §17.2 declines to build.

40 is chosen as roughly double a class, so a legitimate cohort never hits it.
Adjust to taste; the teacher sets another number per code, 1 to 1,000 (O-R4.11).

---

### O-07 — `minAwayMs` default · Phase 3
**Default:** 3000ms, as §10.1 states.

Flagged only because it is the number most likely to be wrong in practice, and it
is trivially tunable once you have seen a real integrity timeline. A 3-second
threshold treats a notification banner as innocent and a quick glance elsewhere
as a strike. If Phase 4's timelines are noisy, raise it.

---

### O-08 — Attempt reset semantics · Phase 4
**Default:** reset **voids** the existing attempt (`status = 'voided'` with the
reason) and permits a new one at `attempt_no + 1`. Nothing is deleted.

§8 lists "reset" alongside extend and void without defining it. The default
follows §6.4's principle that attempts are retained, and keeps the audit trail
whole. The alternative — delete and let the student start over cleanly — loses
the record of what happened, which is the opposite of what §13.4 asks for.

---

### O-09 — `multiple_choice` scoring · Phase 3
**Default:** all-or-nothing. Every correct option selected and no incorrect one,
or zero points.

§7 gives `multiple_choice` a `points` value and an option list with `isCorrect`
flags, but never states the rule. Partial credit is a real pedagogical choice —
some teachers want *n* correct out of *m* to earn a proportion — and it changes
the grading code, the result display, and what "correct" means in the review UI.

All-or-nothing is the simpler default and the more common one for language
testing. Worth a sentence if you disagree, because retrofitting partial credit
after Phase 4 touches three layers.

---

### O-17 — `fill_blank` scoring with more than one blank · Phase 3 — **RESOLVED**
**Resolved 2026-09-01: per blank.** Each blank earns its share of the question's
points. Thuong's call, following the design deck.

I shipped all-or-nothing first, reasoning from O-09's rule for the other
multi-part type and recording the disagreement here. That was the wrong place to
look: S-05 already answers it, on the question itself, in the line the student
reads before answering —

> 2 điểm · mỗi chỗ trống 1 điểm

An all-or-nothing rule would have made that sentence a lie, and the sentence is
the part they see. Worth remembering as a research failure rather than a
judgement one: the answer existed in the deck and I searched the spec and this
file for it.

The share is computed off the total (`points × matched ÷ blanks`) rather than
accumulated per blank, so a question that divides unevenly still adds up. Three
blanks worth two points would otherwise round to 0.67 each and pay 2.01 for a
perfect answer — more than the question is worth, on the commonest answer there
is.

Diacritics are still not folded, and that remains closed. "ha noi" is not
"Hà Nội" the way "hanoi " is "Hanoi".

---

### O-20 — Offset pagination for admin lists · Phase 3 — **RESOLVED**

**Decided 2026-09-03 by Thuong.** §13.8 says keyset everywhere, and every admin
list shipped that way with a "Xem thêm" button. The teacher wants numbered
pages -- shadcn's Pagination, "trang 3 / 26", a URL that can be shared -- and
numbered pages need `total` and a jump to page N, which keyset cannot give.

**Resolution:** every admin list (`tests`, `questions`, `media`, `assignments`,
`attempts`, `students`, `classes`, class members) takes `page` + `limit` and
answers `{ items, page, pageSize, total }`. Server-side that is `OFFSET` plus
a `count(*)` with the same WHERE. §13.8's concern -- an insert landing
mid-pagination shifting a page by one row -- is real and accepted at this
scale (§1.3: one teacher, ~50 students); a duplicated row on page turn costs
less than a grid that cannot jump. [`20-data-model.md`](Plan-20-Data-Model) §12 keeps the keyset
indexes; they still serve the `ORDER BY id DESC`.

**Consequence:** [`docs/quizzivy-spec-v0.3.md`](Spec-v0-3) §13.8 is overridden for lists.
The student's own lists (`/app/*`) are unpaged and unaffected.

### O-10 — Diacritic-insensitive search scope · Phase 5
**Default:** accent-insensitive **matching** ships in Phase 2. Accent-aware
**ranking** is deferred to P1.

This item originally said `pg_trgm` handled matching on its own. It does not —
verified on 18.6, `'nghé' ILIKE '%nghe%'` is false. D-11 now folds accents
explicitly via `app.immutable_unaccent`, which costs one extension, one wrapper
function and one index, so matching is in v1 rather than deferred.

What stays deferred is ranking: ordering results by relevance would want a
stored `tsvector` generated column over the unaccented text. That is real work
for a bank of a few hundred questions where every result fits on one screen.
Revisit when the bank is large enough that ordering matters.

One operational note that comes with the wrapper: it is marked `IMMUTABLE` as an
assertion, not a fact. If the `unaccent` dictionary is ever changed, every index
built on it must be `REINDEX`ed.

---

### O-11 — Gitflow overhead · any phase
**Default:** follow gitflow as instructed. `develop` + `main`, `feature/*` per
task, `release/phase-<n>` per phase.

Raised once and not again. For one developer deploying to one environment, the
`develop`/`main` split doubles merge overhead without buying isolation, and
`release/*` branches are ceremony around a decision that is already recorded in
`docs/plan/`. What it *does* buy is a clean, taggable phase boundary, which pairs
well with §16's "each phase ends deployable".

If it becomes friction, the smaller change is to keep `main` + `feature/*` and
tag phase completions, dropping `develop` and `release/*`. Say the word.

---

### O-15 — React Router v8 is out; §2 says v7 · any phase
**Default:** pinned to **v7.18.2**, as §2 names. Not upgraded silently.

`pnpm add react-router` now resolves to 8.3.0. §2 fixes the stack "unless Thuong
approves a change", so the install was pinned back to v7. Nothing in the plan
needs v8, and the router is small enough that upgrading later is cheap — the
sooner it happens the cheaper, though, since Phase 3's take-test engine is the
part that would make a migration awkward.

Worth deciding before Phase 3 rather than after.

---

### O-24 — Word import in production · before its pilot (W-22)
**Decided 2026-09-25: on,** for `.docx` and text-layer PDF. The previous host's
config ran the worker as its own process group ([`17-word-import.md`](Plan-17-Word-Import) §1.40).
Until then the default was off: that config set no `IMPORT_*`, and the web
showed no way in (#138). (The previous host and database were retired on
2026-11-16; production moved to a VPS on 2026-11-12.)

What turning it on needed, and where each stands:

- **Storage.** A private R2 bucket for imports, and an R2 token that reaches it.
  This is an account action.
- **Cost.** A second machine on the previous host for the worker. Since #143
  the worker sleeps until woken, so the previous database's compute could still
  suspend while it ran.
- **W-21 gates.** W-21 is in [`17-word-import.md`](Plan-17-Word-Import) §6, and decisions D-07 and
  D-08 are in §10:
  - D-07, capacity: still open. The quotas and concurrency ship at their
    development defaults until real use is measured.
  - D-08, retention: decided and built (30/7/60 days, [`17-word-import.md`](Plan-17-Word-Import)
    §1.38).
- **Storage support.** R2 rejects full-object SHA-256 checksums, so the import
  store checks the digest itself and sends it as metadata with Content-MD5.
  `make verify-r2-imports` proves the bucket accepts that. It passed on
  2026-09-26, once the token listed `quizzivy-imports`.

PDF needs nothing more: the worker reads it in its own WebAssembly sandbox
(D-10, [`17-word-import.md`](Plan-17-Word-Import) §1.39), sized into the worker's 1 GB Machine.

`.doc` stays off either way. Its converter needs a Docker daemon, the production
image has none, and hosting one means a separate privileged Machine. The steps
are in [`docs/setup/word-import-worker.md`](Setup-Word-Import-Worker) § Production. `deployment_test.go` keeps
the processing switch and the worker process together, and on the previous host
the deploy preflight refused the switch as a secret.

**On the VPS** the worker is a container of its own beside the API, and the import's settings are in
Quizzivy/infra (`vps/compose.yaml`, `vps/app.env`). D-07 is the one part still open.

---

### O-25 — A malformed option id in an autosave · any phase — **RESOLVED**
**Resolved:** kept, as the default said. The owner chose it on 2026-11-14, in
the triage of the open issues, and Quizzivy/api#8 was closed. The text below is
the question as it was asked.

**Default:** keep it. A student mid-test never loses a batch because one entry
is malformed, and the web app cannot send one.

What happens: `saveAnswers` accepts a choice answer whose option id is not a
uuid, answers 200, saves the rest of the batch and drops that answer. The server
logs a warning with the dropped question ids
(`server/internal/modules/attempts/http/attempts.go`, "autosave dropped answers
not on the paper"); the client is not told.
`TestTheValidatorRefusesNoIdTheDecoderAccepts`
(`server/internal/core/router/tests/validate_test.go`) pins it.

Accepted with it: a malformed uuid inside an answer names no field in a refusal,
because it is not refused (the rest of issue 280's gap).

The alternatives, for when he answers:

- Refuse the request, with a `uuid` format validator in
  `platform/httpx/validate.go`. One bad id then refuses the whole batch.
- Keep 200 and report the dropped ids, which is a contract change to the
  response.

Issue #307.

---

### O-26 — A tab another device took over, after a reload · round 5
**Default:** stay read-only until the student continues there. This default is
built by the merged session-claim fixes; it is not an owner decision.

What happens: each tab names its held session on every attempt read. A tab
naming an old session gets 200 with `superseded: true`, its own session id and
an empty beacon token, without changing the attempt. Reload or refetch keeps
it read-only; it ignores local drafts and removes one only if its session
wrote it. A tab holding no session gets the current one.

Accepted with that last default: two tabs of one browser can share a session.
A read naming no session still replaces the attempt's beacon token, so the
holding tab's closing events can be refused. The superseded read fixes this
only for a tab that names an old session.

The alternatives, for when the owner answers:

- Return 409 to a superseded reader, or always resume on a read. The latter
  makes GET write, rotates sessions on reload, and needs draft handling first.
- Require a tab holding no session to obtain one by a recorded resume before
  writing. This ends both remaining costs but changes engine load, its mocked
  tests, and records a resume whenever an attempt is reopened by its address.

Issue #337; round 5 questions 1 and 1b.

---

### O-27 — When a session counts as still open · round 5 — **RESOLVED**
**Resolved (D-003, 2026-10-14):** a tab that holds the live attempt's session
never takes over from itself. "Tiếp tục làm bài" in such a tab reads the attempt
with its held session and resumes nothing; only a tab holding none calls the
resume. The server's two-minute rule is unchanged, and no farewell rule,
`engine_leave` kind, shorter window or heartbeat is built. The timeline label
for `session_takeover` is "Vào lại bài ở thẻ hoặc thiết bị khác" / "Resumed in
another tab or device". When that read answers `superseded`, Continue
resumes, which takes the attempt back and records the takeover.

The rest of this entry is the question as it stood.

**Default (superseded):** nothing is built until the owner answers. The candidate is that a
session which said it was leaving, and has not returned, is no longer live.

What happens today: any ordinary event received within two minutes makes the
session live, including `page_hide`. Continuing elsewhere can therefore report
"resumed from another device" after an intentional Leave.

The candidate reads the latest event by received time, then sequence, and
recognises `page_hide` or a new Leave event as farewell. Its cost: farewell
alone misreads reload or back-forward restoration as a tab that left. The
engine must also record an arrival on mount and restored `pageshow`, deliver
it immediately with the bearer token, and add event labels in both languages.
There remains a short farewell-to-arrival interval in which another Continue
is recorded as resume.

Three integration cases must prove the change: farewell then Continue within
two minutes is resume without takeover; ordinary events without farewell still
produce takeover; farewell then reload arrival then Continue elsewhere still
produces takeover. The lead also observes one live case.

The sub-question is whether Leave needs a new kind. Default: `engine_leave`,
"Rời khỏi bài làm" / "Left the test", because the page was not closed. This
is a candidate, not a merged signal or an approved owner decision.

The alternatives are a shorter live window, a heartbeat, or treating a
session-naming read as liveness. The last requires GET to stamp a new column
and a migration; none is built here.

Issue #341; round 5 question 2.

---

### O-28 — A play that never started is counted · round 5 — **RESOLVED**
**Resolved (D-002, 2026-10-14):** a play is counted once `play()` resolves. One the
browser refuses (`NotAllowedError`) or that is paused before it starts
(`AbortError`) spends nothing on the client and sends no request, so no
compensation, receipts table or migration is needed. The call to `play()` stays
in the click's own tick (§11.3).

The rest of this entry is the question as it stood.

**Default (superseded):** keep counting; no compensation is built. This awaits the owner.

What happens: a play refused by the browser or paused before it starts can
already have spent a server play. The player stays enabled at the limit; the
teacher can see an extra count beside the reported block.

The alternative is an idempotent compensation for a refused start: a play id,
a receipts table and migration, a server call, and a client able to claim a
block it did not have. D4's separate T-D4.8 proposal stops a resume spending a
play; it runs after v0.10.0 and does not resolve this default now.

Issue #339, count only; round 5 question 3.

---

### O-29 — A paper the server has called out of time · round 5 — **RESOLVED**
**Resolved with T-V11.2 (2026-12-25):** the default stays, and nothing is lost by it: the
answers the server refused go to it as late at once, beside the marks, and the hand-in follows
at the device's recorded deadline (spec §9).

What happens: a deadline refusal from a save or play rearms the deadline
submission even if another refusal follows. It does not replace a closed or
superseded lock. Submission failures can still retry.

The alternative is immediate submission after the server refusal. It covers a
device clock set back, but rewrites the six existing time-up cases and makes
the time-up bar transient online.

Issue #353; round 5 question 5.

---

### O-30 — May a superseded tab or an ended attempt play question audio? · round 5 — **RESOLVED**
**Resolved (D-005, 2026-10-14):** no new grant. A question's play goes through the
same write lock as an answer and a shared recording's play: a session that is not
current answers `409 SESSION_SUPERSEDED`, an attempt not in progress
`409 ATTEMPT_CLOSED`, and a play past the deadline `409 DEADLINE_PASSED`. None is
counted and the client does not retry. Review playback after submit stays
unlimited and uncounted. Issue #370, step 2.

The request's `sessionId` is optional for one release, so an older client keeps
counting; a play without it is checked for status and deadline only. A later
release can make it required.

---

### O-12 — Dark mode · post-v1 — **RESOLVED**
**Resolved:** dark mode shipped in R1 (v0.7.0): the deck's tokens in both themes, the
`quizzivy.theme` preference, and `web/public/boot.js` applying the theme before paint. The
token discipline below is what made it cheap.

**Default:** not in v1, per §12. Theming goes through CSS variables and Tailwind
tokens from T-0.9, so it can be added later without touching components.

Listed only so the token discipline in T-0.9 is understood as load-bearing rather
than stylistic. Hard-coding a zinc value anywhere is what would make this
expensive later.

---

## Phase R — R4's open items (v0.10.0)

R4's questions, moved here from [`74-r4.md`](Plan-74-R4) "Open items" at the release
(T-R4.50). Each default is what v0.10.0 ships; an answer that differs becomes a
task in the release it names. The design departures behind them are in
[`docs/design/gaps.md`](Design-Gaps).

### O-R4.1 — Audio length and WAV · R6
**Default:** every screen states DG-63's limits: MP3 or M4A, 50 MiB, five
minutes; GIF is not taken for an image. The deck's "MP3 or WAV" is written
"MP3 or M4A". A listening section longer than five minutes, and WAV, wait for
this answer before the duration cap moves (spec §11.1).

---

### O-R4.2 — Images and audio inside a prompt or an explanation · R6
**Default:** not built in R4 (DG-109). The editor has no Image or Audio button
and refuses a pasted or dropped file. Building it needs a contract change,
asset references in the publish snapshot and in media replace and delete,
signed URLs in the student payload, and a rule for limiting inline audio.
**Built in R6** (D-064, O-R6.10).

---

### O-R4.3 — A pasted image is left out, not refused · R4 (built)
**Default:** built (DG-115, T-R4.63). An image inside copied content is left
out and counted in the paste preview; every other refusal of spec §7.1 stays.
The alternative keeps the refusal and drops the "left out" line.

---

### O-R4.4 — "Choose from Media" lists the caller's own files · R7
**Default:** the caller's own files, under "Files you uploaded." (DG-112, DG-90).
Files other teachers share wait for R7's sharing to cover media, and for a
drawing. R7 does not share media (O-R7.7), so the default stands.

---

### O-R4.5 — Rich text for options · any release
**Default:** prompts and explanations are rich for every teacher since R4, and
`VITE_RICH_QUESTION_EDITOR` is gone (T-R4.64d). Options stay plain inputs, as
the deck draws them, and `VITE_RICH_OPTION_EDITOR` stays off. Thuong decides
whether rich options are ever turned on.

---

### O-R4.6 — What the Markdown mode is · R4 (built)
**Default:** built (DG-110). The mode is the stored form, nothing converts
without the teacher's confirmation, and Markdown reads tables and
strikethrough and no other GFM syntax, for the teacher and the student.

---

### O-R4.7 — The bank's question editor was not redrawn · D4 or later
**Default:** the bank's editor page uses the builder's 2026-10-04 drawing of
the form inside the page's own frame (DG-108, T-R4.33). A later export that
redraws the screen is followed.

---

### O-R4.8 — "Students can pause", "Matching" and "Not given" · R6
**Default:** none has a model (DG-111, DG-113). "Students can pause" is not
built in R4 (D4 builds it as `allowPause`: T-D4.13, DG-183) and the two
existing playback switches stay; "Matching" and the "Include “Not given”"
switch arrive in R6 with their question types. **All three are built.**

---

### O-R4.9 — Alt text belongs to the question · R4 (built)
**Default:** built (DG-111, T-R4.62): one nullable column on the question and its
snapshot, so two questions that share an image describe it in their own words.
The alternative is alt text on the media file, set once in the library.

---

### O-R4.10 — The import review's editor · R4 (built)
**Default:** built (DG-114, T-R4.38): the review keeps gaps, the stored content
and the read-only view, and has no Markdown mode. The deck draws the opposite
on each point, in a prototype that saves plain text.

---

### O-R4.11 — Join codes without a use limit · R4 (built)
**Default:** O-06 holds: Maximum uses is 1 to 1,000, 40 by default, and the
request field is not nullable. The deck's "Leave empty for no limit" is not
built.

---

### O-R4.12 — Username sign-in · R5 or later
**Default:** sign-in is by email (spec §5), so Add student asks for Email where
the deck asks for "Username or email".

---

### O-R4.13 — Question import in the bank · R5 or R6
**Default:** the bank's Import button stays absent. The deck's dialog (CSV,
XLSX, `.quizzivy`, a tag for every question, "Skip questions that already
exist") and `POST /teacher/questions/import` go to R5 after T-R5.13 brings
XLSX, or R6 after T-R6.3 so the importer knows every type. Otherwise Thuong
records a D1 exception in 70 and a DG entry. **Not built in either; v1.0 ships without it.**

---

### O-R4.14 — Import controls without a backend · R6 or R11
**Default:** absent in R4 (DG-67): saved profiles, source conventions, the Word
template and the audio slot, "Create another test from this file", "Delete
import", "Process again" after a cancel, Move / Split / Merge and the
processing history. Their backend and UI go to R6 beside T-R6.13 or to R11's
reconciliation, or Thuong lists them as an approved post-1.0 exception in 70 §2.
[`18-word-import-ux.md`](Plan-18-Word-Import-UX) §12 has the kept and gated table. **None is built; v1.0 ships without them.**

---

### O-R4.15 — The note to students · R4 (built)
**Default:** built (T-R4.11, T-R4.26, T-R4.27b): `assignments.student_note` and a
plain "Note to students (optional)" field, which the Teacher deck does not
draw and the Student deck's Test intro shows.

---

### O-R4.16 — Wave 2's defaults (2026-10-04) · R4 (built)
**Default:** built, each where the plan and the deck left a choice.
- A paste that carries a file beside HTML text (an Excel or Word selection) is
  previewed, and Ctrl+Shift+V inserts its plain text (T-R4.63).
- A rotated legacy code answers through today's paths: "revoked" where self-join
  is open, an unknown code where it is closed or the class archived (T-R4.22).
- The stepper's value can be typed, so a 47-minute limit stays possible
  (T-R4.2c).
- "nghe" and "nghé", and "London" and "london" under Match case, can both be
  accepted answers, because the server grades them as different (T-R4.2c,
  T-R4.66).
- An import in review that names a replaced file keeps the old file and binds
  it at commit (T-R4.17b).
- A class still unrotated after its one retry waits for the next API start-up,
  so the release check re-runs the count query after the deploy (T-R4.22).
- A draft whose group graph cannot be read answers `unpublishedChanges` null,
  and the builder shows no banner for it (T-R4.16).

---

### O-R4.17 — The Admin's own-row lists · R5
**Default:** in the teacher workspace an Admin's six content lists hold only
their own rows (DG-53, T-R4.54); everything stays reachable by id and, from R5,
in the Admin console. An Admin who opens another teacher's draft by id cannot
add a question to it, because a draft accepts only its owner's questions.
Thuong may prefer an "All teachers" filter, which is a deck change.
**Decided 2026-12-16** with O-R5.5: "Own data only".

---

### O-R4.18 — Student activity · R5
**Default:** "Not signed in", a true "Last active" and the password's "Last
changed" line wait for R5's activity tracking (DG-54). **Built in R5.**

---

### O-R4.19 — What a paste keeps of automatic numbering · R4 (T-R4.51)
**Default:** nothing changes: the paste page's tips ask for typed numbers and
letters. Whether the plain-text clipboard of Word and Google Docs keeps
auto-numbered questions and option letters decides how well a pasted test is
recognised; T-R4.51 records it with real documents.

---

### O-R4.20 — Remove and Move on Students, with one class filtered · any release
**Default:** built (T-R4.40): Remove from class and Move act on every class the
selected students are in, and the confirmation names those classes. The
alternative acts only on the class the Class facet filters to when exactly one
is chosen.

---

### O-R4.21 — A refresh whose answer never arrives · any release
**Default:** no change to §5.2 (F-66, 2026-10-12). A token rotation that commits while the browser
is closing or the network drops leaves the browser with the old token; its next refresh is reuse,
and the session ends: a forced sign-in, rare and self-healing. Options, in order of cost:
- `keepalive: true` on the refresh request, once a check in Chrome, Safari and Firefox shows the new
  cookie is stored after the page has gone;
- count the families revoked for reuse whose successor was never presented, to see how often it
  happens;
- a reuse interval of a few seconds, which changes §5.2 and would also close F-49's cross-tab race.

[`docs/plan/30-risks.md`](Plan-30-Risks) R-06 records the residual.

---

### O-R4.22 — The `/admin` alias · R5
**Default:** kept in v0.10.0. Removing it (T-R3.3) needs seven days of production
`legacy_admin_path` logs read first. R5 removes it when it gives `/admin` to the Admin console,
as T-R5.36 ([`75-r5.md`](Plan-75-R5)), before T-R5.11's `/admin/classes`.
**Resolved:** removed in T-R5.36 (#749) after a production read of 0 `legacy_admin_path` lines in
the seven days to 2026-10-19, with a `livez` control search matching across the same days.

---

### O-R4.23 — A student can read their attempt's flag through the API · R5
**Default:** unchanged. `attempt.integrity.flagged` is in the student's attempt and result payloads
since v0.9.0 and carries a teacher's manual flag too. The student screens never show it. R5
decides whether the student payload drops it. **R5 did not take it up, and v1.0 still sends it.** What
it tells a student who reads the network traffic is that the attempt was flagged, by the count they
were shown or by the teacher's hand; never the teacher's note.

---

## Phase R — R5's open items (v0.12.0)

R5's questions, moved here from [`75-r5.md`](Plan-75-R5) "Open items" at the release
(T-R5.32). Each default is what v0.12.0 ships unless the entry says otherwise;
an answer that differs becomes a task in the release it names.

### O-R5.1 — Resend plan and the daily budget · before the first import by email
**Default:** Resend's free tier, 100 emails a day and 3,000 a month. `EMAIL_DAILY_LIMIT` is 100
(its default) and moves the excess to the next local midnight in `APP_TIMEZONE`
([`docs/setup/operations.md`](Setup-Operations), "Outgoing email"). Thuong decides whether to upgrade before the first
class-sized import by email, and raises `EMAIL_DAILY_LIMIT` with the plan.

---

### O-R5.2 — Bounces and complaints · R7
**Default:** no Resend webhook in R5. A hard bounce shows only as a failed outbox row
(`last_error_code`) and in the dispatcher's log. R7 adds Resend's signed webhook
(`POST /public/email-events`, `RESEND_WEBHOOK_SECRET`) and `app.email_suppressions`, which the
dispatcher skips ([`70-redesign-overview.md`](Plan-70-Redesign-Overview) D9).
**Built in R7** (T-R7.15): the dispatcher closes a due row to a listed address as failed with
`SUPPRESSED`. What is still open is O-R7.3 and O-R7.12.

---

### O-R5.3 — "Send the link to" on Export all data · design
**Default:** built read-only with the requester's own address (`ExportDataDialog`): a notice about
a full export of personal data has no reason to go anywhere else. The deck draws an editable
field; the design team is asked to redraw it.

---

### O-R5.4 — Enforcing a temporary password on the server · decided 2026-10-14 (D-011)
**Decided:** built as the default. While `must_change_password` is set, `RequirePermission` answers
`403 PASSWORD_CHANGE_REQUIRED` to every operation but `getCurrentUser`, `changePassword`, `logout`
and `refreshSession`; the flag rides in the cached principal. The web client sends that code to
`/change-password` in every workspace, never to the 403 page, and the change needs no current
password while the flag is set. Open operations are untouched. A session in flight sees the 403
once and is routed; the release notes say so.

---

### O-R5.5 — An Admin's Students and Classes lists in the teacher workspace · any release
**Default:** unchanged in v0.12.0. Content lists show the caller's own rows for everyone (DG-53,
O-R4.17), while Students and Classes keep their `scope.all` lists now that the console's Users and
Classes exist ([`70-redesign-overview.md`](Plan-70-Redesign-Overview) §4.1). Narrowing them to the Admin's own rows is Thuong's
call.

**Decided (Thuong, 2026-12-16): "Own data only".** He saw another teacher's class in his Grading,
Gradebook and Reports while his Assignments list held none of its work. Every list and aggregate of
the teacher workspace now holds the classes the caller teaches, the Admin included; one class,
assignment or attempt named by id keeps `scope.all`, and the centre-wide lists stay in the Admin
console (Quizzivy/api#127).

---

### O-R5.6 — Self-join by an Admin who takes tests · any release
**Default, not built in v0.12.0:** refuse the self-join on the server through
`app.student_like_roles` in the enrol path, and hide the student app's join links for a user who
is not a strict student. Today turning on the Admin's Take tests (DG-51) opens the student app,
and `joinClass`, which needs only `learning.take_tests`, accepts the Admin. Rosters, resets and
assignment targets never treat the Admin as a student, and JoinPage still says joining is for
students ([`72-r2.md`](Plan-72-R2) open items, T-R2.17). Thuong decides.

---

### O-R5.7 — The paused-control sweep · R6 (D-029)
**Default:** one sweep after R5, as the first R6 task that touches one of the listed features or a
task of its own at R6's start, whichever comes first. A focusable control paused with
`aria-disabled` and faded by `opacity` draws its focus ring at 2.0 to 2.6:1 against the 3:1 the
repo requires. R5 fixed the shared pieces its screens reuse (`FormDialog`'s submit, `DirtyBar`,
`BulkActions`' deck bar, the join-code controls) and holds the rest with
`web/tests/units/styles/paused-opacity.test.ts`, whose baseline is the list: the count per file is
exact, the failure names `file:line`, and the scan (`tests/support/pausedOpacity.ts`) reads the
variant's usual spellings and a plain `opacity-*` or `style` opacity on an element that declares
`aria-disabled`. It does not see a class held in a constant, a template, `cva`, a spread or an
ancestor, nor a quoted attribute value, so review still applies. Each touched screen is compared
with the deck at five widths in both themes. The take-test engine and the audio player
(`AudioPlayer.tsx`, `QuestionBody.tsx`, the navigator) go in a separate PR, with the audio canary
and the engine's unit tests run before and after.
**Status (R6-00, 2026-10-21):** the screens are swept: `Button` and `Switch` carry the paused look, every
screen site fades its colours, paused labels hold 3:1 (`tokens.test.ts`), forced colours show `GrayText`, and
the scan reads class strings only, lets `opacity-100` and a child's opacity through, reads props objects and
spreads, and follows a constant in scope one hop; an ancestor's opacity stays out of its reach. The engine PR then swept the audio player (its fill fades instead); the navigator and `QuestionBody.tsx`
pause with the native `disabled` only. The baseline is empty, so the ratchet is now a ban. **Closed.**

---

### O-R5.8 — Closing overdue attempts nobody monitors · R5 (T-R5.17a), any release
**Default:** no closer job (D-035, 2026-10-15). The retention sweep never removes the answers of an
attempt still in progress, however overdue, because closing it scores it from the stored answers
and a payload already replaced by `{"removed": true}` would be scored blank for good. An overdue
attempt is closed lazily, when a teacher's monitor reads its assignment (`DueAttempts`), so one on
an assignment nobody monitors keeps its answers and blocks its student's anonymisation. The
sweep's JSON report counts them as `overdueInProgress` (in progress, deadline and assignment close
both before the answers cutoff); it is not in `getRetentionImpact`. A job that closes such
attempts (scoring them first, as the monitor does) is the owner's decision once the figure is not
zero on a real installation. Not a gate for v0.12.0.

---

### O-R5.9 — A retention-only database role for the nightly workflow · R5 (T-R5.17a), any release
**Since the move to the VPS** the sweep is no workflow: a timer on the box runs it in a container of
its own, and the role's connection string is in the box's configuration, not in GitHub
(Quizzivy/infra, `docs/vps.md`). The two paths a second role would have narrowed are gone, so the
follow-up below is closed. What follows is the decision as it was taken.

**Default:** one operator role, `quizzivy_maintenance`, as T-R5.17a specified, made unable to take an
account over (D-042, 2026-10-15). The GitHub environment secret `MAINTENANCE_DATABASE_URL` is that role,
which every `cmd/maintenance` command uses. QC took a disabled Admin over with it (QC-RS-4), so 00139 carries
a `BEFORE UPDATE` trigger on `app.users` that refuses, for this role alone, any update that does not leave the
row anonymised; with it the role can set no email, no password hash and re-enable no account. The database
refuses to anonymise only the last active Admin; the sweep and `anonymize-user` also skip owners of classes or
content and accounts with an attempt in progress, which direct SQL with the credential does not (QC-RS-17: the
owner chose on 2026-10-16 not to enforce the owner rule in the trigger). What a leak still costs (answers and
emails read, exam windows and AI credits moved, join codes and sessions rewritten, any account but the last
active Admin anonymised, a teacher's included) is written in [`docs/setup/operations.md`](Setup-Operations), with the environment's default-branch restriction as a
precondition to verify, no required reviewers (they would hold the scheduled run), and the rotation step.
**Follow-up, not a gate:** a second role holding only what `retention-sweep` reads and writes (`UPDATE (payload)`
on answers, `DELETE` on events, the accounts step's columns, `INSERT` on the audit log), created by
`provision-db.sh` and given by its own migration, with the workflow using it and the operator's machine keeping
the wider role. Do it if the workflow ever runs another command, a second consumer holds the connection string,
or the nightly gains a write the trigger cannot pin. The repository's deploy credential already reaches the
application's own database URL, so the second role would shrink the Actions-supply-chain and log-leak paths
only.

---

### O-R5.10 — Students the source of a transfer created · decided 2026-10-18 (D-051)
**Decided:** they stay, reported as `leftBehind.students` (#718 QC-TC-2). `users.created_by` on a
student is provenance as well as reach (`visibility.StudentIDs`), and the transfer never rewrites who
made a row. The transfer moves classes and assignments, so the recipient reaches every student in a
moved class or on a moved assignment; the result counts, inside the transaction, the student-like
accounts the source created that the recipient still does not reach, the audit row records them as
`studentsLeft`, and the Admin who ran the transfer adds them to a class. Moving `created_by` would
lock student rows after the two accounts, which can cycle with a users write that locks every active
Admin and the target in id order now that an Admin can be the recipient; it is its own task if the
owner asks for it.

---

### O-R5.11 — A recipient that cannot edit what it receives · decided 2026-10-18 (D-052)
**Decided:** the recipient needs `workspace.teacher` only, as the task specifies (#718 QC-TC-3). A
role that opens the teacher workspace without `teaching.classes.write` or `content.tests.write` (the
built-in Assistant, a custom role) can receive classes and tests that only an Admin can then edit.
Parking content with a reader until a new teacher arrives is legitimate and recoverable, and a map of
kinds to keys would be a second copy of the catalogue. T-R5.22b's dialog warns before the Admin
confirms, naming the kinds the recipient cannot edit.

---

### O-R5.12 — Adding several class members at once · decided 2026-10-19 (D-054)
**Decided:** `addClassMember` stays single. No R5 screen adds members in bulk, so T-R5.11 did not
build `userIds`. The first screen that adds several members at once builds the batch, as its own
operation if its response differs from the single add's.

### O-R5.13 — What the legacy join codes leave behind · post-R5 cleanup (D-058)
**Decided:** T-R5.1 removed the legacy lookup and the start-up rotation, and kept two things.
`JoinCode.legacy` stays in the contract, always false, and is not marked deprecated, because
the generated marker would fail staticcheck's SA1019 where the server sets it. Remove it in a
contract change after R5. The `join_codes.rotated` notification kind stays while stored rows
still render. Remove it once the notification prune has deleted the last row of that kind.

### O-R6.1 — Should a student see marks before the teacher presses Finish grading? · owner (D-071)
**Today:** marks show as they land. Once the result is released and the score is shown, a student
sees `earned`, each question's score and, on an all-essay paper, the band, while `pendingManual`
counts the questions still to grade. Finish grading changes none of them.
**Open:** whether any mark should wait for Finish grading. It is one switch over `earned`, the
per-question scores and the band together. Gating the band alone would hide nothing, because
`earned` on an all-essay paper is the bands converted to points. Changing it also changes
production behaviour that predates R6, so it is the owner's call. Raised as QC-R6RS-4; T-R6.8b
keeps today's behaviour (D-071).

R6's other open items, moved here from [`76-r6.md`](Plan-76-R6) "Open items" by T-R6.15. Each default is what
v0.13.0 ships; an answer that differs becomes a task in the release it names. The design
departures behind them are in [`docs/design/gaps.md`](Design-Gaps).

### O-R6.2 — The undrawn authoring panels · design team (DG-60, DG-113, DG-228)
**Default (built):** "Choose N", the word limit, the essay with its rubric, and matching's reuse
switch are built from deck primitives and listed in DG-228. Two points differ from the builder's
drawing and follow [`76-r6.md`](Plan-76-R6): `tfng` stays its own stored type behind the drawn switch, and
matching keeps 12 choices and 20 items where the deck stops at ten of each.
**Open:** the design team draws the panels and confirms both limits.

### O-R6.3 — Matching on the Student page · design team (DG-194)
**Default (built, D-063):** one key style, derived from the authored order (choices i, ii, iii …,
items A, B, C …). The deck's three key styles and the nouns "pick the {pick} for each {what}"
have no model and are not built.
**Open:** whether teachers need another key style, and where its nouns would come from.

### O-R6.4 — A per-question hint line and an image caption · design team (DG-189)
**Default:** not built; neither has a field.

### O-R6.5 — The rubric model · Thuong or the design team (DG-61)
**Default (built, interim):** criteria per essay, at most six, frozen at publish; the band is
their mean rounded half up to 0.5.
**Open:** confirm the model, or name a weighted or fixed-criteria one.

### O-R6.6 — The essay grading scale · design team (DG-86)
**Default (built):** thirteen values, 3 to 9 in half steps, where the deck draws nine from 3 to 8.
**Open:** the design team redraws the score row.

### O-R6.7 — Topic tiles · Thuong or the design team (DG-85)
**Default (built):** a paper with one part and one skill shows no tiles; nothing models a topic.
**Proposed interim rule:** a tile per question tag shared by two or more scored questions, which
needs publish to freeze tags with the question. Thuong or the design team decides.

### O-R6.8 — YES / NO / NOT GIVEN · any release
**Default:** not built. It would need a label set on `tfng`; teachers use TFNG meanwhile.

### O-R6.9 — Essays in the Word import · any release
**Default:** a writing prompt ("Write at least 150 words") is not recognised as an essay; the
teacher changes the type in review.

### O-R6.10 — Inline media in passages, and a second recording in one question · not planned (DG-109)
**Default:** images and audio in a prompt or an explanation ship in R6 (D-064). Inline media in
passages stays out of scope, and a second recording in one question outside a group would
need a per-node play count, which is attempts work and not planned.


---

## Phase R — R7's open items (v0.14.0)

R7's questions. O-R7.1 to O-R7.8 are [`77-r7.md`](Plan-77-R7)'s "Open items"; O-R7.9 to O-R7.20 are what the
task PRs left open (Quizzivy/api#49 to #64, Quizzivy/web#130 to #137, Quizzivy/sdk#27 to #29), moved
here by T-R7.25. Each default is what v0.14.0 ships unless the entry says otherwise; an answer that
differs becomes a task in the release it names. The design departures behind them are in
[`docs/design/gaps.md`](Design-Gaps) (DG-90, DG-91, DG-96).

### O-R7.1 — Resend plan and volume · before the deploy
**Default:** every event's email is on. Due-soon reminders go to each student at 24 hours and 1 hour
before their close, so a class of 30 costs about 60 emails per assignment, before results, messages,
teachers' emails and the AI assistant's three. Notification emails share `EMAIL_DAILY_LIMIT` (100 by
O-R5.1) with invites, set-password links and exports: account mail that is due goes first, but no
share of the budget is kept for it, so a reset link written late on a busy day can wait until
midnight and fail if it expires first. The release checklist measures what the last 30 days would
have sent on a copy of the production database. **Open:** Thuong confirms the Resend plan covers it,
or `NOTIFY_EMAIL_EVENTS` is narrowed before the deploy (the student's 1-hour reminder first).

### O-R7.2 — Message retention · decided 2026-11-13 (DG-96)
**Decided:** messages are kept while both accounts exist, and D16's anonymisation deletes an
account's direct conversations (T-R7.12). Admin › Data & privacy says so in one read-only row
(T-R7.22). A retention choice, a select like the card's other rows, is not planned and would need a
design row first.

### O-R7.3 — Showing a suppressed address · design (DG-96)
**Default (built):** T-R7.15 stops mail to an address that hard-bounced or complained and logs it by
domain. Since T-OPS.3 (Quizzivy/infra#42) the Admin Overview counts the addresses whose newest message
of the last seven days did not arrive, names the newest and opens its account; the account's own sheet
still says nothing, and a teacher cannot tell that a student's reminders no longer arrive.
An Admin lifts a suppression by changing the user's email, or an operator deletes the row
(`DELETE FROM app.email_suppressions WHERE address = lower('<address>')`) once the address's owner
asks for mail again; a complaint means they marked a message as spam. **Open:** `deck/proposals/R7 Email Status.dc.html` draws a
warning callout in the Admin user sheet; it needs one field on the Admin's user read, which R7 does
not add. Thuong approves the page, and a later release builds it.

### O-R7.4 — Edit grantees adding questions to a set · DG-90
**Default (built):** an edit grantee changes a set's questions and removes items, but does not add
them; the owner adds. DG-90 is asked.

### O-R7.5 — Class staff in Messages · when class staff ships (D14, DG-04)
**Default:** a class's staff in R7 is its teacher. When assistants attach per class, they join
channel posting and direct-message eligibility (T-V12.8).

### O-R7.6 — Auditing message activity · Thuong
**Default (built):** no audit row for posts, reads or attachment uploads, because ids alone would
show audit readers who wrote to whom, past D16's deletion of the thread (D17, data model D-75).
**Open:** Thuong confirms, or asks for id-only rows with that trade-off accepted.

### O-R7.7 — Shared files in "Choose from Media" · design team (DG-112, DG-90)
**Default (built):** R7 does not share media; the media dialogs list the caller's own files. A
file bound in shared content is readable to whoever reads that content (T-R7.7), which is not the
same as a shared library (O-R7.15).

### O-R7.8 — Remembering a former student · decided 2026-11-13, built
**Built:** `messaging_ties` (data model §63, D-76) keeps who has taught whom from R7 on, filled at
migration from today's members and from the audit rows of students who joined with a code. A student
staff added and removed before R7 cannot be found as former. The student's side stays as the owner
decided: a student writes first only to the teacher of a class they are in now and that is not
archived (2026-11-17); a thread that exists stays open to both after the student leaves or the
class is archived.

### O-R7.9 — The switches saved before R7 · before the deploy
**Default (built):** `00171` gives every switch saved before R7 the deck's email (data model §64),
because R4's page saved `email = false` with every row although nobody chose it. A teacher who once
adjusted any switch therefore starts receiving flagged, message and weekly emails, like a teacher
who never did. **Open:** if Thuong wants pre-R7 teachers to keep email off, `00171` is dropped
before the release.

### O-R7.10 — The scheduler's dedupe keys · plan amendment
**Default (built):** `email:due:{assignment}:{student}:{24h|1h}:{closesUnix}`,
`email:closing:{assignment}:{teacher}:{closesUnix}`, `email:ready:{attempt}` and
`email:weekly:{teacher}:{isoWeek}` (data model §49), where plan 77's T-R7.14 names `due:…`,
`closing:…`, `result:…` and `weekly:…`. Naming the close lets an extended or reopened assignment
remind again, and sharing grading's result key sends a paper one email. **Open:** Thuong agrees, and
the plan's box reads as built.

### O-R7.11 — A renewed message item and the 180 days · contract wording
**Default (built):** a message item takes a new `id` and `created_at` at each message (data model
§34), so its 180 days start again. The contract's `listNotifications` still says a notification
"first written more than 180 days ago" is deleted. `NotificationKind` already says a message item is
renewed, so the sentence holds from a client's side. **Open:** one sdk commit to say it outright.

### O-R7.12 — A suppressed address after anonymisation · Thuong
**Default (built):** a suppression is kept for good; D16's anonymisation does not remove it
(`quizzivy_maintenance` holds nothing on `email_suppressions`). The address is personal data, and
keeping it means a new account later made with that address still gets no mail. **Open:** whether
anonymisation should delete it, which needs a grant for the maintenance role and a step in
`core/maintenance/anonymize.go`.

### O-R7.13 — Question sets in an account's owned content · contract
**Default (built):** `AdminUserDetail.ownedContent` and `USER_OWNS_CONTENT`'s details have no
`questionSets` count, though the server's guard counts a live set: a role change away from the
teacher workspace is refused for an account that owns one, even an empty one, and the refusal can
list every count as 0. **Built since:** the contract counts question sets, word lists and courses in
both.

### O-R7.14 — Question-set grants to colleagues who cannot write questions · access table
**Default (built):** a set grant reaches anyone whose role opens the teacher workspace, but every
set operation, and `listQuestions?setId=`, needs `content.questions.write`; without it the set
answers 404 as one the caller cannot read. The share dialog still offers sets to such colleagues
(a grading-only custom role, say). **Open:** whether the directory leaves them out for a set, or the
dialog says why.

### O-R7.15 — A grantee keeps the owner's file through a copy · accepted
**Default (built):** a file is readable to anyone who reads content that binds it, a share
included (`media/repositories.Readable`, T-R7.7). Make a copy keeps the files the copy binds, so
after a revoke the colleague still reads, and can bind elsewhere, any of the owner's files a copy
they made holds. Deleting such a file is refused with `MEDIA_IN_USE_ELSEWHERE {count}`, naming
nothing of the copy. **Open:** Thuong accepts it, or a copy duplicates the files it binds.

### O-R7.16 — The weekly summary's average percent · Thuong
**Default (built):** no average. `summary.weekly`'s params carry `count`, `toGrade`, `flagged` and
`classNames`, `NotificationParams` is closed, and T-R7.13's guard forbids a score in any notification
email's params. **Open:** either the contract gains `averagePercent` for staff-only templates (an sdk
change and a guard exemption), or plan 77's box drops the figure.

### O-R7.17 — Which released results are emailed · Thuong
**Default (built):** a result email goes for a paper with status `graded`, which only a teacher's
Finish grading sets. R4's in-app "result ready" at an after-close release counts every paper handed
in with no answer awaiting a mark, so a fully auto-marked paper gets the bell item at the close and no
email. **Open:** whether the email follows R4's rule; the scheduler's release read and `Mail.Ready`
widen together.

### O-R7.18 — Message attachments: the stored name and an Admin's download · Thuong
**Default (built):** a file's stored name ends in an extension of its sniffed type (`report` holding a
PDF becomes `report.pdf`, `bai-tap.exe` becomes `bai-tap.exe.pdf`), and an Admin whose scope reaches a
class downloads its channel's files, as they read the channel; never a direct message's. **Open:**
Thuong keeps both, or asks for the uploader's name as sent and no Admin download of channel files.
Before the release a DOCX, a DOC and a DOCM saved by Word or LibreOffice are attached once: the tests'
Office fixtures are generated.

### O-R7.19 — The maintenance console's AI decisions by email · decided 2026-11-16, built
**Built:** the owner chose to grant it ("Cấp quyền gửi email"). `cmd/maintenance ai-credits approve`
and `decline` with `-apply` email the teacher as the Admin operation does (T-R7.23). `00173` lets
`quizzivy_maintenance` queue that one email and nothing else, under a guard trigger (data model §66,
D-80), and the email dispatcher runs at least once a minute so the row goes within about a minute.

### O-R7.20 — Bulk Message for a role that only reads students · Thuong
**Default (built):** the Students page shows checkboxes only with Move, Reset or
`people.users.manage`, so a role that reaches Messages and only reads students (the Assistant) has
Send message in the row menu and no bulk Message, though the deck draws it with no gate. Kept so the
Assistant's list stays plain (#285). **Open:** whether `canMessage` alone opens checkboxes.

---

## Phase R — R8's open items (v0.15.0)

R8's questions. O-R8.1 to O-R8.6 are [`78-r8.md`](Plan-78-R8)'s "Open items"; O-R8.7 to O-R8.11 are what the
task PRs left open (Quizzivy/api#80 to #90, Quizzivy/web#160 to #168, Quizzivy/sdk#35), moved here by T-R8.17. Each default is what v0.15.0 ships unless the
entry says otherwise; an answer that differs becomes a task in the release it names. The design
departures behind them are in [`docs/design/gaps.md`](Design-Gaps) (DG-92, DG-93, DG-198).

### O-R8.1 — Excused absences · Thuong (DG-92)
**Default (built):** present, late and absent, plus unmarked, which is no row. An `excused` status
would change the rate's formula and R9's gradebook, and the table refuses it
(`attendance_marks_status_check`, data model §68).

### O-R8.2 — Holidays and term breaks · design
**Default (built):** nothing cancels a range of dates at once; a teacher cancels each date
separately in the session popover. A holiday calendar needs a design row first.

### O-R8.3 — Assistants taking attendance · when class staff ships (D14, DG-04)
**Default (built):** the Assistant role holds `teaching.attendance`, but has no class until class
staff ships, so teachers and admins take attendance (T-V12.8).

### O-R8.4 — A class's time zone · any release
**Default (built):** a series keeps the zone of the teacher who created it, and a class has no zone of
its own. That is correct while every centre is in one zone.

### O-R8.5 — Session reminders · design
**Default:** the deck draws no "class starts soon" notification, so none is built.

### O-R8.6 — Today's later sessions on the Attendance page · design team
**Default (built):** the sessions list holds started sessions only (`startsAt ≤ now`), so the
Attendance page's Today card lists the sessions that have started today, and its empty line reads
"Hôm nay chưa có lớp nào bắt đầu." / "No classes have started today." where v2 draws "No classes
today." with "Not taken yet" rows. A save is taken from 15 minutes before a session starts, so a
register opened from the Calendar in that window works before the session appears in the list.

### O-R8.7 — The register list's cost over years · any release
**Default (built):** `listAttendanceSessions` counts `notMarked` over every started session in scope,
whatever the page, so it expands each series from its first date to now: five queries at most, and
memory linear in the sessions the scope has ever had (about 3,000 for a teacher with ten classes
meeting twice a week for three years, 30,000 for an Admin at 100 classes). **Next step, if it
grows:** count `notMarked` in SQL with `generate_series` and page by walking back from `before`.

### O-R8.8 — Attendance in the weekly summary · Thuong
**Default (built):** the email gains a line per active class from last week's marked sessions
("{class}: attendance 92% across 3 sessions"), with no cap on the number of lines. The in-app
`summary.weekly` item is unchanged, because its params are the contract's. The summary's "active"
rule is unchanged too: a teacher whose week had no paper handed in and no flag gets no summary, even
with sessions marked. **Open:** whether the in-app item and that rule should count attendance.

### O-R8.9 — An end before a series' first date · contract wording
**Default (built):** `endSessionSeries` removes a series only when it has not begun and `lastDate` is
before its first date, refuses a `lastDate` before yesterday or after the current end with `400`
naming `lastDate`, and answers `409 SESSION_HAS_ATTENDANCE` when a later occurrence has a mark (api#83).
The contract's description still says only that a `lastDate` before `startsOn` removes the series.
**Open:** an sdk PR rewords the description; the behaviour does not change.

### O-R8.10 — Design-system gaps found in R8 · design team
**Default (built):** the screens use the nearest token or component: no muted `Badge` variant (the
Terms list's Past pill is `secondary`), `RowMenu` has one size (30px on a phone where the deck draws
40), there is no joined button group (the Calendar's week controls are drawn from tokens), no 3px
radius (`radius-sm`, 6px), and no clearable radiogroup (the register's `StatusRadio` is drawn from
`Segmented`'s track); the class tab's count is the system's 20px `count-brand` badge where the deck
draws 18px, and the status chips are `Badge dot`, whose dot takes the ink colour. [`gaps.md`](Design-Gaps) lists
each under DG-92 or DG-93. **Open:** whether the design system gains each, or the deck is redrawn.

### O-R8.11 — A deadlock in the seat and teacher-limit path · Quizzivy/api#89
**Closed 2026-11-24.** CI met `40P01` in `TestEveryWayToTakeASeatOrATeacherPlaceStopsAtTheLimit`
(identity, `limits_guard_db_test.go`) on api#88, whose diff cannot reach identity. It was a test's
fixture and not the product: the fixture and those of two other packages took the same locks in
opposite orders. Quizzivy/api#104 takes them all or none, and `TestTheGuardWorldNeverDeadlocksWithAFixtureThatHoldsWhatItWants`
holds it. No lock-order cycle was found in the product's own paths.

## Phase F — F2's open items (v0.15.x)

What F2's web pull requests left open (Quizzivy/web#178 to #180), moved here by T-F2.10. Each
default is what F2 ships; the design departures behind them are rows of DG-233 in
[`docs/design/gaps.md`](Design-Gaps).

### O-F2.1 — Design-system gaps found in F2 · design team
**Default (built):** the picker's option row is `PersonOption`, lifted out of the share dialog's
`PeoplePicker` into `components/shared` as the F2 page's handoff asks, and both pickers draw it.
The "Quizzivy" design system has no copy of `PersonOption`, `SearchInput` or `DialogShell`, and
`ThreadDetails`' rows are text only (no link or download row), which is why "Tệp đã chia sẻ" is
drawn as text. **Open:** whether the design system gains each.

### O-F2.2 — Two empty sentences the F2 page does not draw · Thuong
**Default (built):** New message with a filter that lists no one and no search reads "Không có học
viên nào ở đây." / "No students here.", and with no colleague "Chưa có đồng nghiệp nào để nhắn
tin." / "No colleagues to message yet." (`messages.picker.noStudents`,
`messages.picker.noColleagues`, web#178). **Open:** the owner's wording.

### O-F2.3 — A colleague thread's files in Details · contract
**Default (built):** Details lists "Tệp đã chia sẻ" from the messages the thread has loaded, so a
long thread's oldest files appear only after "Xem tin nhắn cũ hơn" (web#179). **Next step, if
asked:** a contract operation listing a thread's files.

## Phase R — R9's open items (v0.16.0)

R9's questions, [`79-r9.md`](Plan-79-R9)'s "Open items", moved here by T-R9.12. The owner kept every default on
2026-12-16 ("duyệt", in the hosting session; recorded on Quizzivy/web#81 and in
[`docs/design/gaps.md`](Design-Gaps) by Quizzivy/web#184), so each is decided and built as its default. The design
departures behind them are DG-70, DG-83, DG-93 and DG-97 in [`docs/design/gaps.md`](Design-Gaps).

### O-R9.1 — A missing cell once the window has closed · decided 2026-12-16, built
**Decided: the default.** The deck leaves missing and pending cells out of the Final, which is the
weighted mean of the graded cells renormalised over their weights, and R9 builds that (spec §8). A
teacher may expect a skipped test to pull the grade down; the Reports watch list ("Bỏ lỡ {n} bài
giao", two or more in the range) is where a skipped test surfaces instead.

### O-R9.2 — Course test lessons in Insights · decided 2026-12-16
**Decided: the default.** R10 delivers course tests as assignments and keeps them out of the
gradebook and Reports ([`80-r10.md`](Plan-80-R10)) until a teacher asks.

### O-R9.3 — "Grammar & vocab" as one tile · decided 2026-12-16, built (DG-97)
**Decided: separately everywhere.** The deck's student Grades draws one combined "Grammar & vocab"
tile, while Reports shows the skills apart. R9 shows each skill on its own on both: Grades has the
average, then a tile per skill with a shown score. The question for the design team is DG-97.

### O-R9.4 — The palette omits Reports · decided 2026-12-16, built (DG-97, DG-36)
**Decided: follow the deck.** The deck's command palette lists Gradebook but not Reports,
Attendance or Shared with me, and the product's palette does the same (`paletteResults.ts`). The
question goes to the design team with DG-36, through DG-97.

## Phase R — R10's open items (v0.17.0)

R10's questions, [`80-r10.md`](Plan-80-R10)'s "Open items", moved here by T-R10.20. Each is built as its default.
Thuong was told on 2026-12-18 that the defaults go on unless he says otherwise, and has not answered.

### O-R10.1 — Video limits
**Default (built):** MP4 only, at most 95 MiB and 30 minutes, one upload at a time. The 95 MiB comes
from the 100 MB a request body may have on Cloudflare's Free plan in front of `api.quizzivy.com`, and
holds about 13 minutes of 720p at 1 Mbit/s. Longer lessons need a direct upload to R2, an upload host
that Cloudflare does not proxy, or a plan with a larger limit. Each changes the edge, the cost or the
security posture.

### O-R10.2 — Course test lessons in the Gradebook
**Default (built):** they are left out of the Gradebook, Reports and the student's Grades, as O-R9.2
decided. They stay in Grading, because someone has to grade them.

### O-R10.3 — Listening scripts
**Default (built):** a listening lesson has its text and no separate script. A script that a teacher
can reveal needs a name that does not collide with E2E 9's `transcript` key, a review rule and a
change to the leak tests.

### O-R10.4 — Levels as ranges
**Default (built):** a word list and a course have one level or none. The deck's course cards show
"B1–B2", which its own dialogs cannot enter.

## Phase R — R11's open items (v1.0.0)

R11's questions, [`81-r11.md`](Plan-81-R11)'s "Open items", moved here by T-R11.14. Most were met when the Landing was
built, ahead of v1.0, in November 2026.

### O-R11.1 — Legal review of the privacy notice · T-V11.10
Still open: no review has happened. The notice
that was built (2026-11-15) is the drawn one (Quizzivy/web#77): it names consent under Law
No. 91/2025/QH15, in force since 2026-01-01 and read in law firms' summaries, not in the text,
where [`81-r11.md`](Plan-81-R11) named Decree 13/2023/ND-CP; it says requests are kept on Quizzivy's server in
Ho Chi Minh City, with encrypted backups at Cloudflare and email through Resend, where [`81-r11.md`](Plan-81-R11)
listed the previous host and database, Cloudflare and Resend; and it promises no time to answer
a request. Its version is `2026-11`, the only value the contract accepts, in effect from 2026-11-15
(`PRIVACY_NOTICE` in `web/src/features/landing/site.ts`). Whether the backups and the email, handled abroad, need a
cross-border transfer dossier, and the final wording, are Thuong's call with whoever advises the
centre. A changed notice is a new version: a new value in the contract's `PrivacyNoticeVersion`
and in `PRIVACY_NOTICE`.

### O-R11.2 — Testimonials · T-V11.7
No quote ships without the person's recorded consent. Default: the
section is hidden until Thuong supplies consented quotes.

### O-R11.3 — A privacy notice for learner accounts · T-V11.10
D18 covers leads. Accounts, attempts and
integrity events have their own story (NFR-P04, P05). Default: `/privacy` covers the site and the
form; a notice for accounts is on the post-1.0 list.

### O-R11.4 — Contact details on the Landing come from the build · T-V11.6
Editing them in Organization
settings does not change the Landing until the next build. Default: accept; a static file
regenerated on save is a post-1.0 option that still keeps the Landing off the API. The
Landing's phone is R1's front-desk phone (`VITE_ORG_FRONT_DESK_PHONE`); a separate sales number
would be one more `VITE_ORG_*` value. Default: the front-desk phone.

### O-R11.5 — Lead deletion depends on the sweep's switch · any release
D18's 12-month deletion runs in R5's
`retention-sweep`, whose scheduled runs apply only while `RETENTION_SWEEP_ENABLED` is `true`
(D16). Pausing the sweep also pauses lead deletion. Default: keep D16's single switch, and the
release checklist verifies it is `true`. Running the lead step regardless of the switch would
change D16 and is Thuong's call.

### O-R11.6 — The Landing's 200 KB cap · decided 2026-11-15, built
**Decided 2026-11-15: "Project riêng".** In the one-build
shape [`81-r11.md`](Plan-81-R11) decided, opening the Landing downloaded 326 KiB of JavaScript, gzip, in 58
files: 275 KiB is what every page of the build loads first, the app's entry graph (the
Vietnamese strings are 77 KiB of that). The locale split of T-R11.12a would have taken about
77 KiB off and left it over the cap; a tiny entry that picks the app or the site by host would
have met it and broken the `router-chunks` canary, which holds the splash and the system pages
in the entry. The owner chose a build output and a Pages project of its own. As built the
Landing's first load is 146 KiB, and `tests/integration/landing-bundle.test.ts` fails a build
that goes over 200 KB or that pulls the app in.

### O-R11.7 — The photo at the top · T-V11.7
The built page uses the drawing's stock photo (StockSnap,
CC0) and unDraw's illustrations, recorded in `web/src/features/landing/assets/CREDITS.md`. The
centre's own photo takes the photo's place once there is one, with that person's agreement
(the Landing's question Q3).

---

## Answered during planning

For the record, so a later session does not reopen them:

| Question | Answer | Where |
|---|---|---|
| Deployment topology | `api.quizzivy.com` + `app.quizzivy.com` | [`00-overview.md`](Plan-00-Overview) §4.1 |
| Version snapshot shape | Fully normalized, per §13.3 | [`00-overview.md`](Plan-00-Overview) §5 |
| Audio duration probe | Pure-Go, no ffprobe | [`00-overview.md`](Plan-00-Overview) §5, T-2.2 |
| Frontend/backend order | Contract-first OpenAPI, both generated | [`00-overview.md`](Plan-00-Overview) §2 |
| §17.1 Google-only self-join | Keep. Agreed; §6.3's reasoning holds | critique |
| §17.2 No approval queue | Keep, but change the `max_uses` default | O-06, R-02 |
| §17.3 mp3/m4a only | Keep. The probe was the real decision | T-2.2 |
| Google supports PKCE? | Yes — `S256`, verified from discovery. The gap is the GIS wrapper | O-13 |
| **O-13** GIS vs PKCE | **Own the authorization request.** Keeps §5.3's PKCE; approved deviation from §2 | [`00-overview.md`](Plan-00-Overview) §5 |
| **O-01** real domain | **`quizzivy.com`**, bought. `app.` + `api.` subdomains | [`00-overview.md`](Plan-00-Overview) §4.1 |
| **O-02** Google OAuth client | **Done and verified** — `make verify-google` passes | T-0.2 |
| **O-03** R2 credentials | **Done and verified** — `make verify-r2` passes | T-0.3 |
| **O-16** API hosting | **A VPS in Ho Chi Minh City** since 2026-11-12, with PostgreSQL 18 on the box. SPA: Cloudflare Pages. Before that the previous host in Singapore, always warm, and the previous managed database there (PG 18.6) | [`docs/setup/dns.md`](Setup-DNS) |

### O-23 — Retention and requested anonymization · resolved 2026-09-22 · **superseded 2026-09-26**

Superseded by Phase R decision D16 ([`70-redesign-overview.md`](Plan-70-Redesign-Overview) §1): the Admin
console's retention settings drive a nightly `cmd/maintenance` sweep under its
own database role, audited as System, and "delete disabled accounts after"
anonymises by the method below. Until R5 ships those settings, the rules below
still apply.


Thuong approved thirteen-month integrity retention, retained audit logs, manual
student anonymization and no automatic erasure of disabled accounts. Retention
requires both assignment closure and server receipt to be older than the UTC
cutoff; client event timestamps never authorize deletion. Structured identity is
removed while stable IDs preserve historical records. Free text, prior audit
entries and backups remain subject to separate review. Implementation:
`cmd/maintenance`, migration `00029_index_integrity_retention.sql`, and
[`docs/setup/operations.md`](Setup-Operations). No public erase endpoint or API-role deletion grant
is introduced; production execution remains explicit.


---
<sub>Generated from [`docs/plan/40-open-items.md`](https://github.com/Quizzivy/docs/blob/develop/docs/plan/40-open-items.md) in Quizzivy/docs. Edit that file in its repository; changes made on this page are overwritten.</sub>
<!-- generated by scripts/wiki/build.py; edit the source file in the repository -->
