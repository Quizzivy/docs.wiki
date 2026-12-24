_Section of [Quizzivy — Frontend Portal & Data Model Specification](Spec-v0-3) · [Previous](Spec-05-Auth) · [Next](Spec-07-Domain-Model)_

## 6. Class join codes (self-signup)

### 6.1 Model

A join code belongs to a class and is a **bearer secret**: whoever holds it can enrol. Treat it accordingly.

- Format: 8 characters from an unambiguous alphabet `ABCDEFGHJKLMNPQRSTUVWXYZ23456789` (no `0/O`, `1/I`). Displayed grouped `XXXX-XXXX`; accepted with or without the dash, case-insensitive.
- Generated from a CSPRNG. Never sequential, never derived from the class ID.
- Per-code controls: `expires_at` (default 30 days, counted to 23:59:59 of the last day in the issuer's calendar zone), `max_uses` (default null = unlimited), `uses_count`, `revoked_at`.
- One **active** code per class at a time. Rotating issues a new code and revokes the old one; previously enrolled students are unaffected.
- Stored encrypted, so it can be read back for its teacher and for admins (D5), and found by a keyed hash (§6.5). A code issued from v0.8.0 on is sealed under the server's `JOIN_CODE_KEY`, which the database never holds (§13.3). A code issued before v0.8.0 was held only as its SHA-256: it redeemed but could not be read back. v0.10.0 replaced every such code that was neither revoked nor expired, once, when the API started: `jobs.RotateLegacyJoinCodes`, which `Serve` runs beside the prunes and nothing else runs, under a two-minute budget and never on a timer. Each class is its own transaction, taking advisory lock `(73819, 41)`, then the class row, then re-reading the class's active code, so machines that start together rotate a class once and a second run finds nothing; a class that lost a deadlock is tried once more after the others, and a class the run could not reach waits for the next start-up. The sealed code keeps the old one's expiry, use cap (a stored NULL stays NULL), use count and creator, so a code that had reached its cap is used up again and the rotation admits no student the old code refused (F-67); it leaves the class's self-join setting as it is, and is audited as the System (`class.join_code_rotated`, reason `legacy_rotation`, hints only, never a code). Archived classes are rotated too. Each class's teacher is told once in the app (`join_codes.rotated`, with how many of their classes and the first five names); the old code then answers as any replaced code does, "revoked" where self-join is open and as an unknown code where it is closed or the class archived. R5 removed the job and the scheme-1 lookup (T-R5.1): a code is found only by its keyed hash, a revoked or expired scheme-1 row answers as an unknown code, and the database refuses a code that is neither revoked nor sealed (`class_join_codes_live_encrypted`; [`docs/setup/operations.md`](Setup-Operations), "Legacy join codes").
- The key is standard base64 of exactly 32 random bytes, kept in the server's secrets file (`app.secrets.env` on the VPS) with an offline copy. The API refuses to start without it and never logs it. HKDF-SHA256 derives three values from it, each under its own label: the AES-256-GCM key, the HMAC-SHA256 lookup key and a 16-bit key id; a key whose id derives to 0 is refused.
- Rotating the key: one deploy sets `JOIN_CODE_KEY_PREVIOUS` to the old key and `JOIN_CODE_KEY` to the new one, and codes under either key redeem and read back. `maintenance rekey-join-codes -apply` then re-seals every code under the old key with the new one, and the old key is unset ([`docs/setup/operations.md`](Setup-Operations), "Join-code key"). A lost key leaves every code sealed under it unreadable and unredeemable: rotate every class's code.

### 6.2 Student flow

```
/join                → enter code; at 8 valid characters the class is previewed inline
/join/:code          → deep link (QR / message): code prefilled and previewed
                     → preview card: class name, its schedule and room (R8), teacher,
                       "Tham gia {class}"
                     → signed out: sign in (Google → POST /auth/google {code, joinCode};
                       or password → POST /app/classes/join after sign-in)
                     → signed in: POST /app/classes/join at once
                     → Joined: "Bạn đã vào lớp {class}", "Đến lớp của tôi" → /classes
/join/:code/confirm  → redirects to /join/:code
/, /classes          → "Tham gia lớp" opens the Join dialog for a signed-in student:
                       the same field and preview, then POST /app/classes/join
```

The preview exists so the student sees **which class they are joining** before authenticating. Never create an account and enrol in one blind tap.

- **Typing.** The field uppercases, drops spaces and dashes, and shows a dash after four characters. A character the alphabet never uses (`0`, `O`, `1`, `I`) marks the field invalid and sends nothing.
- **Lookup.** One lookup runs per complete code, after a 250 ms debounce. Every failure (invalid, expired, exhausted, revoked) shows the same message, and nothing about any class reaches the page. An answer is remembered for 30 seconds, a refusal as much as a class, so retyping a code sends nothing. An edit does not abandon a lookup already out, which the server has counted. A lookup that could not be made is sent again only when the code is retyped.
- **Signed out.** The join context (code, class name, teacher) is kept for 30 minutes in `sessionStorage` across sign-in. While a class is remembered the sign-in page says under "Tiếp tục với Google" that it creates the account of someone who has none, and its last line offers "Nhập mã khác" (`/join`) in place of joining a class. A must-change-password account goes through `/change-password` first, and the join then continues.
- **In the app.** A signed-in student joins without leaving the page. "Tham gia lớp" on Classes, and on Home for a student in no class with nothing assigned, opens the Join dialog: the same field and lookup, the class found (name, and "{teacher} · {schedule} · {room}" since R8) and "Tham gia", which calls `POST /app/classes/join`. On success the class and assignment lists refetch, a toast says "Bạn đã vào lớp {class}" and the dialog closes; it waits for the class list first, for at most three seconds. A 429 shows the server's message with the wait from `Retry-After`. The typed code and the state of a join are forgotten when the dialog closes. `/join` and `/join/:code` stay for links and QR codes.
- **Already a member.** The dialog compares the preview's `classId` with the student's own classes (`GET /app/classes`): a member reads "Bạn đã ở trong lớp này rồi." and cannot join. The server checks the code's state before membership, so a member who types a dead code reads the failure message. The enrolment is idempotent: a member's join answers 200 with the class and counts no use of the code, so on `/join` it reads as joined.
- **Joining by code switched off.** While the centre has joining by code off (§5.6), `POST /join/preview`, `POST /app/classes/join` and Google sign-in with a `joinCode` answer exactly as an unknown code does, so nothing says whether a code exists. `/join` says that joining with a code is off in place of the form and forgets the remembered class, and the sign-in page neither links "Have a class code?" nor names a remembered class (T-R5.29). The teacher's side is §6.4.
- **Outcomes.** On `/join` an enrolment failure shows its message on the Joined page, with "Thử lại" (T-R11.23): it joins again at once when the request may now go through (no answer, a rate limit, a server error), and otherwise goes back to the form with the code in it. In the dialog a code that died after the preview shows the failure message, and any other failure "Không thể tham gia lớp. Vui lòng thử lại." An account that is not a student is told that joining is for student accounts.

### 6.3 Why Google-only for self-join

Self-signup with email + password requires a verified email: a message sent, a link opened, and an answer for the address that bounced or was mistyped. Google hands us a verified email for free and is one tap on a phone, which is exactly the self-join case.

So: **self-join requires Google.** Password accounts are made by staff, one at a time or by import (§5.7). When this was decided the product sent no email; it does since R5, so what password self-signup still lacks is the verification itself, an `email_verifications` table and its page. The join flow would not change. This is a scoping decision, not a permanent constraint (§17.1).

### 6.4 Teacher controls

A class's code and members are managed by its teacher (`classes.teacher_id`), and by an Admin through `scope.all` (plan 70 §4.1). Another teacher's class answers 404, as a missing class does. The code operations and member changes need `teaching.classes.write`; the member list needs `people.students.read`.

On `/teacher/classes/:id` (the v0.7.0 path `/admin/classes/:id` redirects to it):
- The join link, its label and the line under the QR name the **student host**, not the host of the page the teacher has open (§5.8): `/join` is the student host's, and a link to the staff host would be a 404.
- Show the active code in full, with copy button, QR code, expiry, and uses count. `getJoinCode` reads the code back (§6.1), so the screen shows it whenever the teacher opens it, not only once when issued. The class cards show every code from one call, `listClasses` with `withCodes=true`, which opens a code exactly when `getJoinCode` would.
- **Rotate code** (confirm dialog: "Mã cũ sẽ ngừng hoạt động ngay").
- An **archived** class takes no new code: Rotate answers `409 CLASS_ARCHIVED` and leaves its current code as it is, because nobody can join an archived class (the code answers as an unknown one). Revoking stays allowed; restoring the class lets it rotate again.
- **Disable self-join** toggle — revokes the code without issuing a new one.
- Member list shows `joined_via` (`admin` / `join_code`) and `joined_at`, so the teacher can spot unexpected enrolments.
- Remove member (revokes access; attempts are retained, not deleted).
- **While the centre has turned joining by code off (§5.6, D-023)** the card does not hide: the "Students can join" switch and New code (Create code on a class without one) stay but are disabled, with "Trung tâm đang tắt tham gia bằng mã." / "Your centre has turned off joining with a code." as their reason; an existing code stays visible and is marked inactive; Stop stays. The Classes list does the same on its cards and menu, and its page lead says teachers add students instead of promoting the code. The callout above them is a row of its own, and names the way forward: a link to `/admin/settings/sign-in` for a holder of `system.settings.write`, "Hãy hỏi quản trị viên." / "Ask your admin." for anyone else. The server's writes stay allowed, because the per-class switch is the teacher's own state under the centre's rule and the redeem paths already answer as an unknown code. The rule reaches what hands the code on (D-028): Copy code, Copy link, Download QR and the QR on the card, and Copy link and Show QR on the list's cards and in their menu, are disabled with the same reason (the code stays visible, and Stop still works); New class creates the class, still open to joining, without a code, and its toast says the centre has joining off; its hint, the empty list and a class's empty Members text speak of adding students, not of a code. While the answer has not arrived, or failed, a screen behaves as if joining were on.

### 6.5 Security requirements — non-optional

A leaked code lets a stranger into the class. Mitigations, all required:

- **Rate limit** the open operations and those that hand out a credential, and return `429` with `Retry-After`, in whole seconds rounded up, so a client that waits as long as it is told to is let in. Without this, an 8-char code space is still worth probing at scale. The budgets let a class of 40 behind one school address make three tries at each step (T-R2.15):
  - `POST /join/preview`, `POST /app/classes/join` and `POST /auth/google`: 120/min and 600/h per address; 200/h per code, from any address. Google sign-in counts a code only when the body carries a `joinCode`.
  - `POST /auth/login`: 120/min and 600/h per address; 10/min per address and email; 20/h per email. The email is the address as the sign-in finds it (D-034): the lower-cased bare address, so every spelling of one account spends one budget.
  - `POST /auth/refresh` and `POST /auth/logout`: 120/min and 1,200/h per address.
  - `POST /auth/set-password/check`: 120/min and 1,000/h per address; 20/h per token. `POST /auth/set-password`: 60/min and 600/h per address; 10/h per token. A token is counted as sent, so a wrong guess spends the budget of the string it guessed and a password that fails the rules spends the token's. A class of 40 behind one address opens its links together without meeting either limit.
  - `POST /public/leads`, the landing site's form: 3/min and 10/h per address, and a body of at most 4 KiB. A request that fills the field no person sees, or whose phone number already has two stored requests from the last 24 hours, is dropped and still answered `202 {received: true}`: a refusal there would say that the number was used before.
  - `POST /public/email-events`, Resend's webhook: 120/min per address. It answers `204` to a delivery whose signature it can check and `401` to any other, and nothing else.
  - `GET /public/status` and `GET /public/organization`: 120/min and 2,000/h per address; the logo's bytes 300/min.
  - `DELETE /auth/sessions/{familyId}`: 10/min and 60/h, and `POST /auth/sessions/revoke-others`: 5/min and 30/h, per signed-in user. Neither hands out a credential; each moves the user's session epoch and so makes every device of the user refresh (T-R4.9).
  - A code is counted after normalization, so respelling it buys no fresh allowance. Guessing stays at 600 codes an hour per address on each operation that checks one.
  - The signed-in operations that hand out a credential are limited per signed-in user, after the permission check and wherever the user connects from, so staff behind one address do not share a budget (T-R4.53): `resetStudentPassword` 5/min and 30/h, `resetStudentsPasswords` 2/min and 10/h, `createStudent` 30/min and 300/h, `createUser` 30/min and 300/h (T-R5.9a), `resetUserPassword` 5/min and 30/h, `resetUsersPasswords` 2/min and 10/h, `changeUserRole` and `disableUser` 30/min, `disableUsers` 10/min (T-R5.9b), `transferUserContent` 10/min (T-R5.10), `previewUserImport` 10/min, `createUserImport` 5/h and `downloadUserImportSheet` 5/min (T-R5.14), `rotateJoinCode` 10/min and 60/h, `getJoinCode` 60/min and 600/h, `listClasses` 60/min and 600/h (it can open every code of a page), `listAllClasses` 60/min and 600/h (the Admin's Classes, every code in full, T-R5.11), `openDocsSession` 5/min and 30/h, `requestSetPasswordLink` 3/min and 10/h. A caller with no session or without the permission is answered `401` or `403` and spends no budget.
- **Bounded bodies.** The six operations with a bucket keyed on a body field (login, Google sign-in, the preview, the in-app join and the two set-password operations) accept at most 8 KiB and answer `413` before any handler, so padding cannot hide the key from its bucket.
- **Every limit is tested, and so is every open answer.** One test drives each operation with a limit through the whole router past each of its windows, and asks again after the wait it was told; another compares every status, header and field of the thirteen open operations with `testdata/public_responses.golden`, so a field added later is seen in review (T-R11.10).
- **Constant-time comparison** on code lookup; look up by a keyed hash (HMAC-SHA256) of the normalized code, not by plaintext equality. A live code issued before v0.8.0 was found by its SHA-256 until v0.10.0's start-up rotation replaced it (§6.1); since R5 (T-R5.1) nothing is found that way, and a revoked or expired one answers `JOIN_CODE_INVALID` as an unknown code does.
- No audit row or log line carries a code, its ciphertext or its hash.
- `POST /join/preview` returns exactly five fields: the class's id, its name, the teacher's display name, its weekly `schedule` and its `room` (R8, D5). Never student names, counts, a member list or assignment titles. The id is a uuidv7: it reveals only when the class was created and grants nothing by itself. The Join dialog uses it to tell a student who is already a member (§6.2). It is an unauthenticated endpoint.
  - `schedule` and `room` are the facts a teacher prints on a flyer: the weekly pattern (`{slots: [{weekday, startTime, durationMinutes}], label}`, the class's free-text label beside slots from its active series) and the room (the class's own, else the one room its active series share), both null when the class has neither. They come from the series alone, never from `class_sessions`, so no session date, note, move or cancellation reaches the preview, and no member, session or attempt count does (DG-02).
  - They are read only after the code has passed every check. A refused code answers exactly as before, with no class text, and reads no series. The rate limits are unchanged. `TestTheSuccessBodyHasExactlyFiveKeys` (Go) and `web/tests/units/contract/openapi-contract.test.ts` (the web, which also pins `ClassSchedule` and `ScheduleSlot` to the weekly pattern) pin the five keys; the leak review is in Quizzivy/api#86, which filled them after api#80 moved that pin from three keys to five.
- Log every enrolment (`class_id`, `user_id`, `ip`, `user_agent`, `at`) to the audit table.
- Expiry defaults to 30 days precisely so an abandoned code stops working on its own.

**Deliberately not built:** an approval queue. For a small practice, rotate-and-remove is sufficient and one less state machine. Revisit if enrolment volume grows (§17.2).

---

_Section of [Quizzivy — Frontend Portal & Data Model Specification](Spec-v0-3) · [Previous](Spec-05-Auth) · [Next](Spec-07-Domain-Model)_


---
<sub>Generated from [`docs/quizzivy-spec-v0.3.md`](https://github.com/Quizzivy/docs/blob/develop/docs/quizzivy-spec-v0.3.md) in Quizzivy/docs. Edit that file in its repository; changes made on this page are overwritten.</sub>
<!-- generated by scripts/wiki/build.py; edit the source file in the repository -->
