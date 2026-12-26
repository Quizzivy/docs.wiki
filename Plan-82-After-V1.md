# After v1.0: the pilot, the owner's view, and running the service

Written on 2026-12-23, when the owner asked what should be improved once the plan's releases are
done: the non-functional side, the features, notifications, how the Landing's words and pictures are
changed, how the centre's settings are used, and whether more than one centre is supported.

It was made by reading the code on `develop` (api 4b96ed76, web 893d0ee6), the deferred lists of the
plan files, and Zalo's and the law's own pages. Nothing here is a promise of a date. **v1.0.0
([`81-r11.md`](Plan-81-R11)) comes first**; its open tasks are in Quizzivy/docs#86.

Each task below is an issue on the board with what a person sees today, the evidence, a done-when
list and what the owner has to decide. Tasks whose detail is about security, the law or production
are in the private `infra` repository.

## What the study found

### The centre's settings

Admin › System settings › Organization is one row, `app.organization_settings`. The migration keeps
it at one, and the app role may neither add nor delete a row.

| Setting | Where it is used |
|---|---|
| Name | the sign-in, error and maintenance pages; the heading of every email when there is no short name; the Admin overview |
| Short name | emails only. The hint says the browser tab too, which is not so |
| Logos | the sign-in, error and maintenance pages |
| Front desk phone and hours | "Forgot password" |
| Website, contact email, address | nothing prints them; `GET /public/organization` sends them |
| Sign-in methods, Google domains, join codes, forced password change | sign-in and join, checked by the API |
| Retention | the nightly sweep |
| Limits and warning level | seats, storage, import and email budgets; "Plan & usage" and the Admin overview |
| Consultation recipients | the email for each request from the Landing |

A field left empty falls back to the web build's `VITE_ORG_*` value.

### The Landing's words and pictures

quizzivy.com is a static site of its own (`web/dist-landing`). It asks the API for nothing when it is
opened, so it stays up when the app is down, and it is changed in three places today:

| What | Where | How it reaches the site |
|---|---|---|
| Centre name, phone, email, address | GitHub variables `VITE_ORG_*` of the web repository | run the Deploy workflow |
| Every sentence, in Vietnamese and English | `web/src/features/landing/locales/{vi,en}.json` | a pull request and a release |
| Photo and drawings | `web/src/features/landing/assets/` | a pull request and a release |

An Admin can change none of it, and the first row is a second copy of the settings above, which had
drifted from them when this was written. T-V11.6 makes the settings the one source; T-V11.7 gives an
Admin a page for the rest.

### More than one centre

Not supported, on purpose: spec §1.3 lists it as a non-goal. No table has a centre's key (106 tables),
an email is unique across the database, and roles, terms, limits and AI credits belong to the
installation. The recommendation is one stack per centre when a second centre asks, and not a shared
database (T-DEC.1). Nothing in the product's copy names the present centre, and it should stay so.

### Notifications

Twenty kinds exist, in the app and partly by email, with switches for five groups of a teacher's and
four of a student's. The web asks for news once a minute while a page is open. There is no push, no
installable app, no SMS and no Zalo. Three things stand out:

- A session that is cancelled or moved tells nobody (T-V11.4).
- Notices that come with time are written only when their reader's app asks for them, and the
  teacher's console never asks, so "about to close" does not reach the bell (T-V11.5).
- With the page closed, only email is left (T-V11.15).

### The non-functional side

Already good, and needing no task: point-in-time recovery of the database, a deploy that holds
requests for about two seconds, nightly query budgets, and CI in three to seven minutes. The gaps are
one copy of the media files, logs that a deploy throws away, failures nobody is told about, no
staging, and no check on iPhone.

## Order

1. **v1.0.0**, as planned.
2. **v1.1, the pilot.** One real class for two weeks (T-V11.1), with what it needs before it starts:
   late answers, session changes, the notification faults and the iPhone pass. The rest of v1.1 is
   ordered again after the pilot.
3. **v1.2, the owner and the parents.**
4. **Running the service** goes on beside them; T-OPS.1 to T-OPS.3 do not wait.

The names v1.1 and v1.2 are groups of tasks, not release numbers: v1.2.0 carried T-OPS.2 and
T-OPS.3.

### v1.1 — the pilot and what a real class needs

| Task | What | Priority | Size | Next step |
|---|---|---|---|---|
| T-V11.1 (Quizzivy/infra#46) | Pilot: one real class on Quizzivy for two weeks, and what we measure | P1 | S to prepare, two weeks to run | Thuong |
| T-V11.2 (Quizzivy/web#268) | Answers typed offline and sent after the deadline: keep them, tell the student, show the teacher | P1 | M | Thuong |
| T-V11.3 (Quizzivy/web#269) | iPhone and Safari: run the suite in WebKit, and walk a test through on a real phone | P1 | M | Thuong |
| T-V11.4 (Quizzivy/api#191) | Tell the class when a session is cancelled, moved or added | P1 | M | Claude |
| T-V11.5 (Quizzivy/api#192) | Notifications that promise more than they do | P1 | M | Claude |
| T-V11.6 (Quizzivy/web#270) | The Landing prints the centre's details from Admin settings, not from a second copy in GitHub | P1 | M | Thuong |
| T-V11.7 (Quizzivy/web#271) | Admin › Website: change the Landing's photo, courses, questions and quotes without a developer | P2 | L | Thuong |
| T-V11.8 (Quizzivy/api#187) | A listening file longer than five minutes | P1 | S to M | Claude |
| T-V11.9 (Quizzivy/api#188) | A student's contact record: phone, birth date, parent's name and phone | P1 | M | Thuong |
| T-V11.10 (Quizzivy/infra#47) | Learners' data: a notice, a parent's agreement for children, and the cross-border file | P1 | L | Thuong |
| T-V11.11 (Quizzivy/api#189) | Sign-in for a child who has no email address | P1 | M | Thuong |
| T-V11.12 (Quizzivy/web#272) | From a consultation request to a student in a class | P2 | M to L | Thuong |
| T-V11.13 (Quizzivy/api#190) | Give a person their data, or erase it, from the Admin console | P2 | M | Claude |
| T-V11.14 (Quizzivy/api#193) | What a student is not told today: dates moved, a test reopened, an attempt reset, a missed test | P1 | M | Claude |
| T-V11.15 (Quizzivy/web#273) | Put Quizzivy on the phone's home screen, and push notifications to it | P1 | L | Thuong |
| T-V11.16 (Quizzivy/infra#48) | Zalo: decide with numbers whether the centre writes to parents there | P2 | S then L | Thuong |
| T-V11.17 (Quizzivy/api#194) | Notices for staff: work that finished, changes others made, and an Admin's own bell | P2 | L | Claude |

**In production since v1.1.0 (2026-12-25):** T-V11.2, T-V11.4, T-V11.5, T-V11.8 and T-V11.14.

**As built, first part (2026-12-24).** T-V11.4, T-V11.5, T-V11.14 and T-V11.8, the four that waited for
no answer. The contract is Quizzivy/sdk#71 and the migrations are `00206` to `00209`
([20-data-model.md](Plan-20-Data-Model) §73 and §75); spec §11 and §15 say how they behave. What was
decided while building is on each issue. The ones that differ from what the study expected:

- "Opened" is emailed, so what the settings pages said is now true, and there are eleven switches and
  not eight.
- A student gets at most three notification emails a day; the rest come in one at 07:00.
- The box "Báo cho lớp" is ticked when a session's dialog opens, and Restore asks first so that it can
  offer it.
- One recording may be 45 minutes and 95 MB. The size is what Cloudflare lets through, and one upload
  past 50 MB runs at a time.
- A reload still forgets the place in a recording (spec §11.3), which costs a play. With a file of 40
  minutes that is dear; whether to keep the place is the owner's to say, on Quizzivy/api#187.

**As built, second part (2026-12-25).** T-V11.2, on the plan's default: a teacher may accept late
answers, one attempt at a time, with an audit entry. The contract is Quizzivy/sdk#72 and the migration
`00210` ([20-data-model.md](Plan-20-Data-Model) §76); spec §9 and §15 say how it behaves, and the reasons
are on Quizzivy/web#268. What was found while building:

- Answers were lost in three places and not one: the server refused the save, the page then cleared its
  draft, and a later visit deleted a draft whose recorded deadline had passed without asking the server,
  even when the teacher had given more time meanwhile. All three are closed.
- With the network gone at 00:00 the page went on taking answers. It no longer does.
- "Typed before the deadline" is the student's device's word. The teacher reads it as that, apart from
  what the server recorded, and an answer the device itself says was typed later is not kept.
- An independent review of the first build found what the tests had not: a device whose clock runs ahead
  was refused over and over because the refusal did not carry the server's time; a tab could remove the
  draft another tab of the same session was still to send; answers left on a tab that was taken over went
  without a word; a late answer that came second was called kept; and integrity events of a tab offline
  through the deadline were dropped. All are closed, each with a test.
- Two things it found stayed open in v1.1.0, each with its own issue, and v1.2.2 closes both: a mark given on a
  page loaded before a late answer was accepted landed on the new answer (Quizzivy/api#209), and signing out
  on a shared computer cleared the unsent answers of every student who used it (Quizzivy/web#313).
- The teachers get one notice for each attempt, in the app only: without it nobody would open a paper
  that marked itself.

### v1.2 — the owner and the parents

| Task | What | Priority | Size | Next step |
|---|---|---|---|---|
| T-V12.1 (Quizzivy/web#274) | The owner's report: results, attendance and hours taught, by class and by teacher | P2 | M | Thuong |
| T-V12.2 (Quizzivy/web#275) | A student's progress report to print or send to a parent | P2 | M to L | Thuong |
| T-V12.3 (Quizzivy/api#195) | Attendance the student can see, with an excused absence and a make-up session | P2 | M | Thuong |
| T-V12.4 (Quizzivy/api#196) | From a raw score to an IELTS or TOEIC band | P2 | M | Thuong |
| T-V12.5 (Quizzivy/infra#49) | API and web: a second step at sign-in for staff | P2 | L | Thuong |
| T-V12.6 (Quizzivy/web#276) | Practise the questions I got wrong | P2 | M | Thuong |
| T-V12.7 (Quizzivy/api#197) | Smaller pictures for phones, and media the browser may keep | P3 | M | Claude |
| T-V12.8 (Quizzivy/api#201) | An assistant in a class: class staff | P2 | L | Thuong |

### Running the service

| Task | What | Priority | Size | Next step |
|---|---|---|---|---|
| T-OPS.1 (Quizzivy/infra#40) | A second copy of the media files and the database backups, outside Cloudflare | P1 | M | Thuong |
| T-OPS.2 (Quizzivy/infra#41) | Keep the API and worker logs across a deploy | P1 | S | Claude |
| T-OPS.3 (Quizzivy/infra#42) | Alerts for the failures that are silent today: worker down, disk full, mail given up, 5xx | P1 | M | Claude |
| T-OPS.4 (Quizzivy/api#186) | A panic in one background job must not stop the API, and no query may run for ever | P2 | S | Claude |
| T-OPS.5 (Quizzivy/web#267) | Report browser crashes to our own API, so the error ID a student reads out can be found | P2 | M | Thuong |
| T-OPS.6 (Quizzivy/infra#43) | Rehearse rebuilding production on an empty box, and write down how long it takes | P2 | M | Thuong |
| T-OPS.7 (Quizzivy/infra#44) | A staging environment: the first place to see real R2, Resend and Google is production today | P2 | M to L | Thuong |
| T-OPS.8 (Quizzivy/infra#45) | Dependency and image updates arrive as pull requests | P2 | S to M | Claude |
| T-OPS.9 (Quizzivy/docs#87) | The board stopped following the issues: Project sync still writes to the deleted project | P2 | S | Thuong |
| T-OPS.10 (Quizzivy/docs#88) | One command for a release, instead of about forty steps by hand | P3 | M | Claude |

**In production since v1.2.0 (2026-12-25):** T-OPS.2 and T-OPS.3. How they work and what to do when a
mail arrives is in Quizzivy/infra, `docs/vps.md` (*Logs*) and `docs/monitoring.md`.

**In production since v1.2.1 (2026-12-26):** T-OPS.4. A background job or a request that panics is
logged and the API goes on; a request's statement has 15 seconds and a background job's five minutes.
Because the process no longer dies, the server's watch mails each place that panics.

### Decide before building

| Task | What | Priority | Size | Next step |
|---|---|---|---|---|
| T-DEC.1 (Quizzivy/docs#89) | More than one centre: decide how before anyone builds it | P3 | S to decide | Thuong |
| T-DEC.2 (Quizzivy/docs#90) | Tuition: a ledger of what is due and paid, without taking payments | P3 | L | Thuong |
| T-DEC.3 (Quizzivy/docs#91) | Homework that is not a test: hand in a photo, a file or a recording | P3 | L | Thuong |

## What the reading for v1.0 added (2026-12-24)

T-R11.14 read every open item against the code ([40-open-items.md](Plan-40-Open-Items), "State at
v1.0"). It added one task, T-V12.8: the Assistant role exists and no class can have one, because the
design never drew it (70 §2 rule 9). It also found three things the deck draws that v1.0 does not have
and that no task asks for, listed there for the owner: importing questions into the bank from a file,
the import's saved profiles and its other gated controls, and telling an Admin that an address no
longer takes mail.

The sweep of every screen (T-R11.15) left seven issues that are not part of v1.0: Quizzivy/web#284 to
Quizzivy/web#289 and Quizzivy/sdk#70. v1.2.2 closed two of them, Quizzivy/web#287 and Quizzivy/sdk#70.

## For the owner to answer first

These hold up the most work:

1. **T-V11.1** — which class takes part in the pilot, and when?
2. **T-V11.10** — who advises the centre on learners' data? It waits on an outside answer, so it starts early.
3. **T-V11.6** — the one public contact address (default: hello@quizzivy.com).
4. **T-OPS.1** — the second provider for the backups (default: Backblaze B2).
5. **T-V11.11** — do the first classes include children with no email address?

## Left out on purpose

- Native apps: T-V11.15 comes first and may be enough.
- Online payment, tax invoices and payroll.
- A chatbot for students, or an AI that marks without a teacher.
- Google Classroom, LTI and SCORM: nobody has asked.


---
<sub>Generated from [`docs/plan/82-after-v1.md`](https://github.com/Quizzivy/docs/blob/develop/docs/plan/82-after-v1.md) in Quizzivy/docs. Edit that file in its repository; changes made on this page are overwritten.</sub>
<!-- generated by scripts/wiki/build.py; edit the source file in the repository -->
