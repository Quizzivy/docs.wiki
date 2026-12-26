_Section of [Quizzivy — Frontend Portal & Data Model Specification](Spec-v0-3) · [Previous](Spec-14-Testing-and-Definition-of-Done) · [Next](Spec-16-How-It-Was-Delivered)_

## 15. API surface

Base `VITE_API_BASE_URL`, JSON, `Authorization: Bearer <access>`. The contract, `api/openapi.yaml` in `Quizzivy/sdk`, is the authority on every shape, permission and limit; this list says what each operation is for and what it refuses. A line may hold several operations of one path.

```
# public (unauthenticated — rate-limited, §6.5)
GET    /public/status                   → {maintenance: {startsAt, endsAt, active} | null, ai}
                                          same answer for everyone, Cache-Control public 30 s,
                                          120/min and 2,000/h per IP; ai is true when the AI
                                          assistant is configured, read from configuration and
                                          never from the provider
GET    /public/organization             -> {name, shortName, website, contactEmail, frontDeskPhone, frontDeskHours, address,
                                          logo {lightUrl, darkUrl}, signIn {google, password}, joinCodes}; same body for
                                          everyone, Cache-Control public 300 s, 120/min and 2,000/h per IP
GET    /public/organization/logo        ?variant=light|dark&v=<sha256> -> the logo bytes, nosniff, a PNG attachment; 404
                                          when there is none; 300/min per IP
POST   /public/leads                    the landing site's form (R11, §9.1): {fullName, phone, interests ⊆ ielts|toeic|
                                          communication|kids|business, courseFor self|child|company, callTime any|morning|
                                          afternoon|evening, locale, consent: true, privacyNoticeVersion, website?} → 202
                                          {received: true}, always the same; at most 4 KiB; 3/min and 10/h per IP;
                                          `website` is the field no person sees
POST   /join/preview                    {joinCode} → {classId, className, teacherName, schedule, room}, exactly
                                          these five keys (R8); schedule is ClassSchedule {slots, label} or null
                                          and room derived, read only for a usable code (§6.5)
POST   /auth/login                      {email,password} → {accessToken,user: CurrentUser}; 403 PASSWORD_SIGN_IN_DISABLED
                                          while the centre has password sign-in off (§5.6)
POST   /auth/google                     {code,codeVerifier,redirectUri,joinCode?} → {accessToken,user: CurrentUser}; 403
                                          GOOGLE_SIGN_IN_DISABLED | GOOGLE_DOMAIN_NOT_ALLOWED (§5.6)
POST   /auth/refresh                    (cookie) → {accessToken}
POST   /auth/set-password/check         {token} → {email,fullName,purpose: invite|reset,expiresAt}; 410
                                          SET_PASSWORD_LINK_INVALID for every link that cannot be used (§5.4);
                                          120/min and 1,000/h per address, 20/h per token
POST   /auth/set-password               {token,newPassword} → {accessToken,user: CurrentUser} and the refresh
                                          cookie; 410 SET_PASSWORD_LINK_INVALID, 422 PASSWORD_SIGN_IN_DISABLED,
                                          400 VALIDATION_FAILED on the password rules; 60/min and 600/h per
                                          address, 10/h per token
POST   /public/email-events             Resend's webhook (R7): svix-id, svix-timestamp, svix-signature headers and
                                          the event as sent → 204, or 401 for a delivery whose signature, over the
                                          body as it arrived with RESEND_WEBHOOK_SECRET, fails or is more than five
                                          minutes old; both empty, whatever the event says. A hard bounce or a
                                          complaint for an address Quizzivy holds lists it (§13.3); every other
                                          event is accepted and ignored. 501 without the secret; 413 over 64 KiB;
                                          120/min per IP, counted before the signature

# authenticated
POST   /auth/logout
GET    /auth/me                         → CurrentUser
PATCH  /auth/me                         {fullName?,displayName?|null,phone?|null,locale?,timeZone?}
                                          → CurrentUser; at least one supplied field;
                                          omitted fields unchanged; unknown zone400 VALIDATION_FAILED
PATCH  /me/preferences                 top-level UserPreferences merge → UserPreferences;
                                          nested assignmentDefaults and ai {language, tagDrafts,
                                          readStudentAnswers, readImports} replace their key, {} no-op;
                                          raw/stored UTF8 cap8192 bytes,400 on excess
GET    /me/notifications?before=&limit=&audience= → {items: [Notification], nextBefore}; the caller's own,
                                          newest first (20 by default, 50 at most), of one console's
                                          kinds when audience is teacher or student. Writes the caller's
                                          due-time notifications first, at most once in 5 minutes
POST   /me/notifications/read           {ids?, audience?} (1 to 100; absent means all; audience narrows
                                          both to that console's kinds) → 204 whatever matched
GET    /me/summary?audience=            → {unreadNotifications, unreadMessages}, the count of one console's kinds
                                          when audience is given; unreadMessages is the student's Messages (0 for
                                          staff); writes the due-time notifications first
GET    /me/notification-preferences     → the eleven switches [{event,inApp,email}] (R7: message.received and
                                          summary.weekly join R4's five; R10: practice.reminder; v1.1:
                                          assignment.opened, session.changed, content.shared)
PUT    /me/notification-preferences     the switches to store, each at most once; one left out keeps its value
                                          → every switch; a student's email is stored as their inApp
PUT    /me/avatar                      multipart file (PNG or JPEG, at most 2 MiB, each side 200–2048 px,
                                          a JPEG at most 32 scans) → CurrentUser; stored as a 256×256 PNG,
                                          EXIF orientation applied then dropped; 413 MEDIA_TOO_LARGE, 415
                                          MEDIA_TYPE_UNSUPPORTED | MEDIA_UNREADABLE | IMAGE_DIMENSIONS;
                                          10 an hour per user
DELETE /me/avatar                      → CurrentUser without avatarUrl
POST   /auth/change-password            400 VALIDATION_FAILED on the rules (§5.4), 400 PASSWORD_UNCHANGED
POST   /auth/set-password/request       → 204: emails the caller a set-password link and keeps their session;
                                          401 for a disabled account, 422 PASSWORD_SIGN_IN_DISABLED, 501 when
                                          the server cannot send one; 3/min and 10/h per user
POST   /auth/google/link                link Google to current account → CurrentUser; 403 GOOGLE_SIGN_IN_DISABLED |
                                          GOOGLE_DOMAIN_NOT_ALLOWED
DELETE /auth/google/link                409 LAST_LOGIN_METHOD if it would leave no login method, or password
                                          sign-in is off
GET    /auth/sessions                   → {items: [Session]}: the caller's live sessions, at most 100, the one the
                                          refresh cookie names first; {familyId, device|null, deviceKind, location|null,
                                          lastUsedAt, current}. Without a cookie that names one, none is current
DELETE /auth/sessions/{familyId}        → 204; 404 for another user's, revoked, expired or unknown id, 409 SESSION_IS_CURRENT
                                          for the calling session, 401 when no cookie names the caller's session;
                                          moves the session epoch; 10/min and 60/h per user
POST   /auth/sessions/revoke-others     → {revoked}; 401 as above; moves the epoch only when revoked > 0;
                                          5/min and 30/h per user

# teacher
GET    /teacher/dashboard?range=7d|14d|30d → Dashboard (default 14d; own teaching); since R5 without
                                          openAssignments, activeStudents, totalStudents, recentAttempts;
                                          today is at most 40 items, assignment opens and closes and (R8)
                                          {kind: session, at, sessionId, classId, className, room}
GET    /teacher/summary?audience=      → TeacherSummary {liveAssignments,answersToGrade,unreadNotifications,
                                          sharedWithMe,unreadMessages}; the notification count is of one console's
                                          kinds when audience is given; sharedWithMe counts live grants to the
                                          caller, unreadMessages the caller's own classes' channels and direct
                                          threads (an Admin's too), and colleague threads (F2)
GET    /teacher/tests?include=shared&status=&tag=&q=&page=&limit=
                                        include=shared adds the live tests shared with the caller, each with its
                                          access; without it the caller's own tests, an Admin's too
POST   /teacher/tests | GET /:id | PATCH /:id | DELETE /:id
                                        DELETE takes an archived test nothing references (content.tests.write; the owner's);
                                        every Test carries access (owner | edit | use; scope.all reads as owner),
                                          owner and sharedWith (0 for a reader who is neither its owner nor
                                          scope.all); 403 SHARE_READ_ONLY for a Can-use write, SHARE_OWNER_ONLY for
                                          an owner's action (archive, delete, duplicate, delete a version);
                                          STALE_WRITE names updatedBy and updatedAt in its details (R7)
POST   /teacher/tests/:id/copy          → 201 Test: the caller's own copy of the current draft, for any reader
POST   /teacher/tests/:id/question-copies {questionIds} → 201 {questionIds}: copies of questions the caller reads,
                                          into the test owner's bank, created by the caller, for a later autosave to
                                          name; Can edit, else 403 SHARE_READ_ONLY
PATCH  /teacher/tests/:id/questions/:questionId  the question body, expectedUpdatedAt? → {question, forked,
                                          testUpdatedAt}: a non-owner's edit in the test's context; a copy owned by
                                          the question's owner when anything else uses it (forked true, the test
                                          re-pointed to it), else in place; 409 STALE_WRITE
POST   /teacher/tests/:id/publish       {changeNote?} (at most 200 characters; blank or null is none) → 201 TestVersion;
                                          its number is the `nextVersion` the test reported, and the answer alone
                                          carries testUpdatedAt, the test's updatedAt after the publish, which a
                                          caller that goes on saving sends as expectedUpdatedAt or gets STALE_WRITE
GET    /teacher/tests/:id/versions      → the versions, newest first: {version, totalPoints, questionCount, audioCount,
                                          manualCount, skills, publishedAt, publishedBy, assignmentCount, changeNote}
GET    /teacher/tests/:id/versions/:version/diff?against=previous|draft|<n>
                                        → {from, to, changes}; reads only, 400 for the version itself, 404 for a missing
                                          version or another teacher's test, 422 when a group cannot be read back
POST   /teacher/tests/:id/versions/:version/current {expectedUpdatedAt} → Test: this version is the one new
                                          assignments take (content.tests.publish)
POST   /teacher/tests/:id/versions/:version/draft {expectedUpdatedAt} → Test: the draft becomes a copy of this version
                                          (content.tests.write)
DELETE /teacher/tests/:id/versions/:version  the owner's, when nothing uses it (content.tests.publish)
GET    /teacher/tests/:id/preview?version=  → the paper a student would receive, from a published version and never the
                                          draft; 409 TEST_NOT_PUBLISHED without one
POST   /teacher/tests/:id/duplicate
POST   /teacher/tests/:id/questions/move  {expectedUpdatedAt, questionId, to: {sectionId, groupId|null, index},
                                          expectedGroupRevisions: [{groupId, revision}]} (one or two, once each,
                                          exactly the groups the move touches) → {test, questionId, copied, restored, editedCopy,
                                          groups};
                                          content.tests.write, at most 4 KiB. index counts once the question has
                                          left its old place; past the end is the end. A standalone question to a
                                          group is copied (copied true, a new questionId, which remembers the bank
                                          question); a member out of a group goes back as the original when it is an
                                          unedited copy of a bank question still in the bank (restored true,
                                          questionId the original's), otherwise keeps its id (editedCopy true when it
                                          was an edited copy of a question still there); a member to another group or
                                          within one keeps its id. A move between two standalone
                                          places is updateTest's. 400 VALIDATION_FAILED with details.rule
                                          move_outline_only | move_group_section | move_revisions |
                                          move_source_ambiguous; 404 for a test, question, section or group the
                                          caller cannot reach or that is not of this test, an expectedGroupRevisions
                                          entry included, before any revision is compared; 409 STALE_WRITE (the test or
                                          a touched group is behind, or a touched group is missing from the list) |
                                          TEST_ARCHIVED | GROUP_CONFLICT; 413 over 4 KiB; 422 VALIDATION_FAILED with
                                          details.rule group_gap_bound (and stimulusId, gapId, questionId) |
                                          group_limits | group_audio_scope | group_asset | group_reference.
                                          Nothing is written on a refusal
GET    /teacher/questions?setId=&type=&tag=&tagMatch=any|all&level=&skill=&hasAudio=&q=&page=&limit=
                                        setId lists a set the caller reads, in set order, with its facets (R7;
                                          content.questions.write)
POST   /teacher/questions?forTestId= | GET /:id | PATCH /:id?setId= | DELETE /:id
                                        forTestId puts the question in the owner's bank of a test the caller may
                                          edit; setId edits in a set's context, forking as editTestQuestion does;
                                          PATCH takes expectedUpdatedAt (R7) and answers 409 STALE_WRITE naming the
                                          last writer; a reader's write outside a context is 403 SHARE_READ_ONLY
                                          or 422 EDIT_CONTEXT_REQUIRED; a question carries access and owner
                                        an audio policy carries allowPause (§11.1): optional in a request,
                                        where a create stores true and an update keeps the stored value;
                                        always sent in an answer. The group writes follow the same rule
                                        options[].id and blanks[].id: sent with an id the question holds, the row is
                                        updated in place; sent without one, or with a foreign id, it is created; not
                                        sent, it is deleted. A create ignores the ids it is sent
POST   /teacher/questions/:id/duplicate?forTestId= → 201 the copy, a new bank question no test references yet; with
                                          forTestId in the bank of that test's owner
POST   /teacher/questions/tags          {questionIds (1-200), tags (1-20)} → {updated}: adds the tags and removes none;
                                          a question that has them all is not counted
GET    /teacher/question-groups?q=&status=active|archived|all&tag=&page=&limit=   (workspace.teacher) → the bank's groups
                                          (§7.3), without members' keys or transcripts
POST   /teacher/question-groups         {bundle, ownerSectionId?, expectedTestUpdatedAt?} → 201: a group of the bank, or of a
                                          draft's section. A bank group's writes need content.questions.write and a
                                          section's content.tests.write; the other key alone is 403
GET    /teacher/question-groups/:id | PUT | DELETE   the whole group at once; a write names the revision it read (and a
                                          section's group the test's updatedAt), else 409 STALE_WRITE; a bank group is
                                          deleted only once archived
POST   /teacher/question-groups/:id/copy → an independent copy, with fresh ids, in the bank or a draft's section
PATCH  /teacher/question-groups/:id/archive {archived, expectedRevision}   a bank group only
POST   /teacher/media?defaultMaxPlays=  multipart → MediaAsset (validates mime, size, duration, quota)
GET    /teacher/media?kind=&unused=&q=&page=&limit=   rows, totalBytes, facets and usage (library, held and pending bytes) against the quota
PATCH  /teacher/media/:id               {displayName?, defaultMaxPlays?} → the library row
POST   /teacher/media/:id/replace       multipart → {asset, repointed: {questions, groups}, left: {questions, groups}, previous};
                                          415 MEDIA_KIND_MISMATCH for a file of the other kind (§11.1); 429 past ten a minute
DELETE /teacher/media/:id               409 if referenced by a published version; 409 MEDIA_IN_USE_ELSEWHERE {count} when
                                          another teacher's content uses it, naming none of it (R7); 200 → {id, bytes,
                                          url, usedIn, deleteAt}
GET    /teacher/assignments?status=&classId=&classId=&q=&page=&limit= | POST | GET /:id | PATCH /:id | DELETE /:id
                                        DELETE takes a draft, or a closed one nobody started;
                                        rows carry questionCount; classId repeats (any of them)
                                        PATCH 409 ASSIGNMENT_LOCKED while the assignment is open and the
                                        body changes testVersionId, durationMinutes or maxAttempts;
                                        PATCH 409 ASSIGNMENT_LOCKED for a change of mode while open or
                                        once any attempt exists (F1); an omitted mode is strict on a
                                        POST and the stored one on a PATCH;
                                        PATCH 409 ASSIGNMENT_CLOSED when the assignment is closed and
                                        the window would open it again (use /reopen);
                                        PATCH 400 VALIDATION_FAILED naming closeNow when closeNow is
                                        sent with opensAt still ahead (a POST ignores closeNow);
                                        gradebook {category test|homework, weight 0-100} (R9): omitted,
                                        test, 10 on a POST and the stored values on a PATCH; never locked
POST   /teacher/assignments/:id/extend  {minutes,notify?} → Assignment; 409 ASSIGNMENT_CLOSED when closed
POST   /teacher/assignments/:id/reopen  {closesAt, reason} → Assignment; 409 ASSIGNMENT_NOT_CLOSED while it is open
GET    /teacher/assignments/:id/answers?questionId=   (teaching.grading) → one question's answers from every attempt
                                          handed in, with its place on the paper and the ids of those graded by hand
POST   /teacher/assignments/:id/duplicate {classIds} → 201 Assignment, a draft (gradebook copied); 409 TEST_NOT_PUBLISHED
GET    /teacher/assignments/:id/item-analysis → {handedIn, items:[{questionId,number,type,promptExcerpt,
                                          answered,correctRate|null}]}, hardest first
GET    /teacher/assignments/results.csv?ids=  → text/csv, BOM; 404 for any id not reached; 422 over 20000 rows
GET    /teacher/assignments/:id/student-overrides   → {items}
PUT    /teacher/assignments/:id/student-overrides   {studentIds,extendBy?|closesAt?,durationMinutes?,
                                          extraAttempts?,reason,notify?} → {items}; 422 for a student
                                          who is not a target the caller reaches; 409 ASSIGNMENT_CLOSED
                                          for extendBy on a student whose close has passed
DELETE /teacher/assignments/:id/student-overrides/:studentId
GET    /teacher/assignments/:id/attempts  → rows incl. integrity + audio summary and activeSeconds (F1); a row carries extendedTo
                                          when the student's own override closes later than the assignment's
                                          effective close, and not otherwise
GET    /teacher/attempts?status=&flagged=&pendingGrading=&page=&limit=   (teaching.grading or
                                          teaching.attempts.intervene) → attempts across the caller's assignments
POST   /teacher/attempts/:id/flag       {flagged, reason?} → Attempt; audited; 409 ATTEMPT_VOIDED
PATCH  /teacher/attempts/:id/note       {note (≤ 2000)|null}: for the staff who grade, never on an /app/* answer
POST   /teacher/attempts/:id/extend     {minutes,reason}; a flexible attempt is then moved through
                                          each window scheduled ahead, and answered so (§13.9)
POST   /teacher/attempts/:id/reset      {reason}
POST   /teacher/attempts/:id/void       {reason}
GET    /teacher/attempts/:id | GET /teacher/attempts/:id/events
                                          the review carries activeSeconds, null before F1
POST   /teacher/attempts/:id/grade      {items:[{questionId,answerVersion?,points,comment}]}; 409 ANSWER_REMOVED
                                          {questionIds} for an answer the retention sweep removed (§13.3), or
                                          STALE_WRITE {questionIds} for one a late answer has replaced; nothing saved
POST   /teacher/attempts/:id/accept-late-answers
                                        {questionIds} → AttemptScore; `teaching.grading`; audited; 409 ATTEMPT_VOIDED |
                                          ANSWER_REMOVED (T-V11.2, below)
POST   /teacher/attempts/:id/finish-grading
GET    /teacher/grading/queue?mode=student|question&assignmentId=&studentId=
                                          → {groups,items,answersRemaining,studentsWaiting}; default student
GET    /teacher/students?q=&classId=&classId=&status=&mustChangePassword=&neverSignedIn=&accountStatus=&page=&limit=
                                          | POST | GET /:id; rows carry lastActiveAt and accountStatus (§5.7);
                                          accountStatus repeats (any of them)
PATCH  /teacher/students/:id            403 FORBIDDEN when disabled is sent without
                                          people.users.manage or the subset rule refuses; 403 STUDENT_SHARED
                                          for a new email when someone else also reaches the student (§5.4)
POST   /teacher/students/reset-passwords {studentIds (1-40)}
                                          → 200 {items:[{studentId,fullName,email,temporaryPassword}],
                                          failed:[{studentId,code}]}, each in the order asked, Cache-Control
                                          no-store; code NOT_FOUND | FORBIDDEN | STUDENT_SHARED | INTERNAL (§5.4)
POST   /teacher/students/:id/reset-password
                                          403 STUDENT_SHARED when someone else also reaches the student,
                                          403 FORBIDDEN when the subset rule refuses (§5.4)
GET    /teacher/classes?q=&page=&limit=&status=&withCodes=
                                          rows carry joinCode in full, its code opened only with
                                          withCodes=true for a holder of teaching.classes.write and
                                          only where getJoinCode would open it; Cache-Control no-store.
                                          Since R8 a Class and a row carry schedule {slots: [{weekday,
                                          startTime, durationMinutes}] (≤14), label} from the series active
                                          today or later, room derived (the class's own, else the one room
                                          every active series shares, else null) and ownRoom, the stored
                                          room an edit form reads; an archived class's schedule is its
                                          label and its own room
POST   /teacher/classes                 {name, description, scheduleLabel, room, selfJoinEnabled}
GET    /teacher/classes/:id
PATCH  /teacher/classes/:id             {name, description, scheduleLabel, room, selfJoinEnabled, archived};
                                          an omitted scheduleLabel or room keeps its value, null or blank clears it
DELETE /teacher/classes/:id             archived only, else 409 RESOURCE_NOT_ARCHIVED;
                                          409 RESOURCE_REFERENCED {referencedBy}, attendance for a class
                                          with a mark (R8); its series and sessions go with it
GET    /teacher/classes/:id/members?q=&page=&limit=   (people.students.read) → members with joinedVia and joinedAt
POST   /teacher/classes/:id/members     {userId} | DELETE /teacher/classes/:id/members/:userId
GET    /teacher/classes/:id/join-code   → {code, hint, legacy, expiresAt, maxUses, usesCount}
                                          Cache-Control no-store; code null for one sealed under a key
                                          the server no longer holds; legacy always false (R5);
                                          404 without an active code
POST   /teacher/classes/:id/join-code   rotate {expiresInDays, maxUses} → {code, expiresAt, maxUses};
                                          expiresAt is 23:59:59 of the last day in the caller's zone (§6.1);
                                          409 CLASS_ARCHIVED for an archived class, nothing written (§6.4)
DELETE /teacher/classes/:id/join-code   revoke, disable self-join

# teacher: timetable (R8, DG-92; writes teaching.classes.write; every write locks the class row, and
# a session of an archived class from its archiving on answers 404; every write takes notify, false when
# absent, a query parameter on DELETE, which tells the class: session.changed, T-V11.4)
POST   /teacher/classes/:id/sessions    {date, startTime "HH:MM", durationMinutes 15-480, room?|null, repeatWeekly,
                                          endsOn?, note?, notify?} → 201 ClassSession, the first; repeatWeekly makes a series on
                                          the date's weekday to endsOn, else the end of the term holding the
                                          date (at most 731 days), else open-ended, in the caller's zone; room
                                          left out is the class's own; 400 naming endsOn (without repeatWeekly,
                                          before date, past two years) or date (more than two years ahead);
                                          409 CLASS_ARCHIVED
PATCH  /teacher/sessions/:sessionId     {date?, startTime?, durationMinutes?, room?|null, note?|null, cancelled?,
                                          notify?}
                                          → ClassSession; on an occurrence it writes the date's row, keeping its
                                          scheduled date, and room null gives the series' room back; an
                                          occurrence edited back to its series keeps no row
DELETE /teacher/sessions/:sessionId?notify= a one-off → 204; 409 SESSION_IN_SERIES for an occurrence (cancel it
                                          instead), 409 SESSION_HAS_ATTENDANCE
PATCH  /teacher/session-series/:seriesId {fromDate, weekday?, startTime?, durationMinutes?, room?|null, note?,
                                          notify?}
                                          → {series, droppedChanges}; the old series ends before the change and a
                                          new one starts, never rewriting the past: fromDate is today or later in
                                          the series' zone, and the change starts after any later date the old
                                          series keeps (one with attendance, or moved earlier), so tomorrow when
                                          today's has attendance; the date rows it drops are counted; a series
                                          that has not begun changes in place; 400 naming fromDate
POST   /teacher/session-series/:seriesId/end {lastDate, note?, notify?} → SessionSeries, or 204 when it was removed (it had not
                                          begun and lastDate is before its first date); 400 naming lastDate
                                          before yesterday, after the current last date or past two years;
                                          409 SESSION_HAS_ATTENDANCE when a later occurrence has attendance;
                                          later date rows without attendance go
GET    /teacher/calendar?from=&to=&classId= → {sessions, assignmentEvents [{kind opens|closes, at, assignmentId,
                                          title, classNames}], terms}; workspace.teacher; dates in the caller's
                                          zone, to exclusive, 1 to 42 days (else 400 naming to); sessions of the
                                          classes in scope, cancelled included; events of the published
                                          assignments the caller reaches, on each assignment's own window (an
                                          early close is the close), without per-student overrides; terms that
                                          end on or after from; a classId outside scope 404
GET    /teacher/attendance/sessions?classId=&before=&since=&marked=&limit= → {items [{id, classId, className,
                                          room, startsAt, marked, studentCount, counts|null}], nextBefore,
                                          notMarked}; teaching.attendance; started (startsAt ≤ now), uncancelled
                                          sessions in scope, newest first, 20 a page, never splitting sessions
                                          that start at one instant; notMarked counts every started session
                                          without attendance in scope (and classId), whatever the page
GET    /teacher/sessions/:sessionId/attendance → {session, term|null, rateScope term|overall, counts {present,
                                          late, absent, unmarked}, students [{studentId, fullName, avatarUrl,
                                          status|null, note|null, rate|null}]}; teaching.attendance; the roster
                                          is the class's active student-role members plus anyone marked on the
                                          session; rate is a whole percent rounded half up, (present + late) over
                                          the marked, uncancelled sessions of the term holding today in the
                                          caller's zone, or of every session, null when none counts
PUT    /teacher/sessions/:sessionId/attendance {marks [{studentId, status|null, note?|null}] (1-200)} → the GET
                                          shape; status null unmarks and drops the note; note absent keeps, null
                                          or blank clears, 1-500; 422 SESSION_NOT_STARTED more than 15 minutes
                                          before the start, 409 SESSION_CANCELLED, 422 VALIDATION_FAILED naming
                                          the students off the roster or with a note and no status; one
                                          attendance.saved audit row, none when nothing changed

# teacher: gradebook and reports (R9; read models over the results, never written through; nothing
# polls; a classId outside the caller's class scope answers 404, as an unknown one does)
GET    /teacher/gradebook?classId=&termId=&allTerms=&page=&limit= → Gradebook {classes, class {id, name,
                                          archived}|null, term {id, name, startsOn, endsOn}|null, terms [{id,
                                          name}], categoryShares {test, homework}, columns [{assignmentId, title,
                                          category, weight, closesAt}], items [{student, cells, final}], page,
                                          pageSize, total}; teaching.grading. classes are the caller's classes
                                          by name, archived left out, and an archived classId still answers;
                                          without classId the first of them, class null when there is none.
                                          Without termId the term holding today in the caller's zone, else the
                                          latest past one, else every assignment (term null); allTerms=true
                                          ignores termId and makes every published assignment of the class a
                                          column, the Final renormalised over all of them; an unknown termId
                                          404. Columns are the published assignments targeting the class whose
                                          closesAt falls in the term, by closesAt; items the class's current,
                                          enabled members by name, limit 25 (at most 100); a cell is {assignmentId,
                                          state graded|pending|missing, percent, score, max, attemptId,
                                          submittedAt, awaitingGrading}, numbers null unless graded; final and
                                          categoryShares as §8, one decimal
GET    /teacher/gradebook/export?format=csv|xlsx&scope=class|all&classId=&termId=&allTerms=&comments=
                                        → the file, Content-Disposition attachment, Cache-Control no-store;
                                          teaching.grading. csv and class: UTF-8 CSV with a BOM; csv and all: a
                                          ZIP of one CSV per class; xlsx: one sheet per class, percentages as
                                          numbers. Named gradebook-{class or all}-{term}.{csv|zip|xlsx} in
                                          ASCII. scope=class takes classId or the first class, as the gradebook
                                          does; the term is chosen as the gradebook chooses it. Formula-like text
                                          escaped (§8); sheet names cut to 31 characters without []:*?/\;
                                          422 EXPORT_TOO_LARGE past 40 classes, 200 columns or 20,000 cells in a
                                          class, its message pointing to the per-class export; 10/min per user
GET    /teacher/reports?classId=&range=4w|8w|12w|term → TeacherReport {range {from, to}, previous {from,
                                          to}|null, kpis {averageScore {value, delta}, completionRate {value,
                                          delta}, activeStudents {active, total, delta}, attendance {rate,
                                          sessions, delta}|null}, weekly [{isoWeek, from, average|null}], skills
                                          [{skill, percent, answers}], watchList [{student, class, reason
                                          average_dropped|flagged_attempts|missed_assignments|never_signed_in,
                                          value}] (at most 10)}; people.students.read; range 8w by default; one
                                          class, or without classId every class in scope that is not archived;
                                          days in the caller's zone; definitions and the watch list's order as
                                          §8; value is the points dropped, the flagged attempts or the missed
                                          assignments, 0 for never_signed_in; 422 NO_CURRENT_TERM for range=term
                                          when no term holds today

# teacher: question sets (content.questions.write; R7)
GET    /teacher/question-sets           → {items}: the caller's own sets
POST   /teacher/question-sets           {name, description?, questionIds} → 201 QuestionSet; 404 for a question that
                                          is not the caller's own live standalone question
GET    /teacher/question-sets/:id | PATCH /:id {name?, description?} (owner or Can edit) | DELETE /:id (owner;
                                          soft, with its grants)
POST   /teacher/question-sets/:id/items {questionIds} → QuestionSet (owner; appended in order, held ones ignored;
                                          422 past 500)
POST   /teacher/question-sets/:id/items/remove {questionIds} → QuestionSet (owner or Can edit)
POST   /teacher/question-sets/:id/copy  {questionIds?} → 201 {setId, questionIds}: the caller's own copy of the set,
                                          or of the named questions, in set order

# teacher: vocabulary (content.questions.write; figures null without people.students.read; R10)
GET    /teacher/word-lists | POST       {name, level, description} → 201 WordList
GET    /teacher/word-lists/:id | PATCH | DELETE (owner; soft; 409 while a class that is not archived has it or a
                                          lesson uses it)
POST   /teacher/word-lists/:id/copy     → 201 WordList, the caller's own, with no class and no progress
POST   /teacher/word-lists/import | /teacher/word-lists/:id/import   pasted text, CSV or XLSX (2 MB, 2,000 rows) →
                                          {listId, added, skipped, rejected, rows}; with preview nothing is written
GET    /teacher/word-lists/:id/words?band= | POST → 201 Word; 409 for a term the list has
PATCH  /teacher/words/:id | DELETE      a deleted word takes its review state with it
POST   /teacher/word-lists/:id/words/bulk {action: move | reset_progress | delete, wordIds, targetListId?} → {done,
                                          failed}; a reset reaches the students of the caller's classes only
GET    /teacher/word-lists/:id/stats?classId=   (people.students.read) → the four bands and the hardest word
GET    /teacher/word-lists/:id/classes  → the caller's classes that have it, archived ones last
POST   /teacher/word-lists/:id/classes  (teaching.assignments.write) {classIds, newWordsPerDay, dailyReminder}; a
                                          class that has it is left as it is; 409 CLASS_ARCHIVED for the whole request
PATCH  /teacher/word-lists/:id/classes/:classId | DELETE   (teaching.assignments.write)
GET    /teacher/word-lists/:id/classes/:classId/students?practised=&q=   (people.students.read)
POST   /teacher/ai/words/generate       (ai.use) {text (40-8,000 characters), count: 8 | 12 | 20, level, meaningLanguage}
                                          → {items, usage}; a suggestion only, nothing is saved

# teacher: courses (content.tests.write; R10)
GET    /teacher/courses?status= | POST  {title, level, description} → 201 Course, a draft
GET    /teacher/courses/:id | PATCH | DELETE (owner; soft; 409 while a class that is not archived has it)
PUT    /teacher/courses/:id/outline     the units and lessons in their new order
POST   /teacher/courses/:id/publish     {withFinishedDrafts} → Course
POST   /teacher/courses/:id/copy        → 201 Course, the caller's own, with a copy of each list and test it uses
POST   /teacher/courses/:id/units       409 COURSE_FULL past 60 units (500 lessons)
PATCH  /teacher/units/:id | DELETE
POST   /teacher/units/:id/lessons | GET /teacher/lessons/:id | PATCH | DELETE   422 LESSON_INCOMPLETE {missing} for a
                                          published lesson without what its kind needs; 409 TEST_NOT_PUBLISHED
GET    /teacher/courses/:id/preview     → the published lessons, all open, as a student reads them
GET    /teacher/courses/:id/classes     → the caller's classes that have it, with their figures
POST   /teacher/courses/:id/classes     (teaching.assignments.write) {classIds, startsOn, pace: self_paced |
                                          unit_per_week}; 409 COURSE_NOT_PUBLISHED | CLASS_ARCHIVED
PATCH  /teacher/courses/:id/classes/:classId | DELETE   (teaching.assignments.write)
GET    /teacher/courses/:id/progress?classId=   (people.students.read) → {students, averageCompletion,
                                          currentUnitForMost, lastActivityAt, needAttention, lessons: [{id, done}]}
GET    /teacher/courses/:id/classes/:classId/students?attention=&q=   (people.students.read) → each student's lesson
                                          and why they need a look (§7.5), those who do first

# teacher: sharing (content.share, except Shared with me: workspace.teacher; R7)
GET    /teacher/directory/teachers?q=&limit= → {teachers}: at most 10 colleagues whose role opens the teacher
                                          workspace, disabled ones flagged, never the caller, a student or an
                                          anonymised account; q matches name and email without accents; 60/min
                                          per user
GET    /teacher/shares?kind=&resourceId= → {owner, grants}; owner or scope.all, else 403 SHARE_OWNER_ONLY (a
                                          grantee) or 404
POST   /teacher/shares                  {kind, resourceId, granteeIds (1-20), access, notify, message?} → 201 {grants,
                                          skipped: [{userId, code: SELF | NOT_A_TEACHER | ALREADY_SHARED | DISABLED}]};
                                          owner or scope.all; 30/h per user
PATCH  /teacher/shares/:shareId          {access} → ShareGrant | DELETE /teacher/shares/:shareId (Stop sharing) → 204
GET    /teacher/shared-with-me?kind=&q=&page=&limit= → {items, counts, page…}, newest grant first; a deleted
                                          resource left out
DELETE /teacher/shared-with-me/:shareId  → 204, the grantee only (Remove from my list)

# teacher: messages (workspace.teacher; announcements teaching.classes.write; R7, F2)
GET    /teacher/messages/threads?tab=all|direct|classes&q= → {threads}: channels of every non-archived class in
                                          scope and the caller's direct threads, newest first; with q, up to 20
                                          enabled students with no thread whose names or current class names
                                          match (candidate true); each direct row carries otherClassNames (F2)
GET    /teacher/messages/recipients?audience=students|colleagues&q=&classId=|mine=|inNoClass=&cursor=&limit=
                                          → {recipients, nextCursor} (F2): the New message picker; at most one
                                          students' filter, none for colleagues, else 400; by name, then id;
                                          30 by default, 50 at most; 60/min per user
GET    /teacher/messages/students/:studentId?before=|after=&limit= → {student, messages, contextEvents, nextBefore,
                                          latestId}; 30 by default, 50 at most; 404 for anyone who is not the
                                          caller's peer (since F2: a thread, or any student account), scope.all
                                          included
POST   /teacher/messages/students/:studentId {clientId, body?, attachmentId?} → 201 StaffMessage, or 200 with the
                                          message a repeated clientId made; 409 MESSAGING_NOT_ALLOWED when the
                                          student's account is disabled or no longer a student; 422 for a clientId
                                          used in another thread
GET    /teacher/messages/classes/:classId?before=|after=&limit= → {class, messages, nextBefore, latestId}; each
                                          post carries seenBy {seen, of}
POST   /teacher/messages/classes/:classId {clientId, body?, attachmentId?} → 201 StaffMessage; 409 CLASS_ARCHIVED;
                                          shares one budget with the direct posts: 30/min and 500/day per user
POST   /teacher/messages/students/:studentId/read | /classes/:classId/read {lastReadMessageId} → 204; the pointer
                                          only moves forward; 422 for a message of another thread
POST   /teacher/messages/attachments    multipart file → 201 {id, filename, bytes, mimeType, preview}, unsent until a
                                          post names it; a PNG or JPEG is decoded once for its preview
                                          ({width, height}, at most 640, or null past the decode budget);
                                          415 MEDIA_TYPE_UNSUPPORTED | IMAGE_DIMENSIONS | ATTACHMENT_HAS_MACROS;
                                          413 over 20 MiB; 20/h per user
GET    /teacher/messages/attachments/:id?variant=original|preview → {url, expiresAt}: a five-minute presigned GET,
                                          Cache-Control private, no-store; the thread's participants (a channel's
                                          readers, a colleague thread's two members), or the uploader while unsent,
                                          else 404; variant=preview signs the preview JPEG as {name}-preview.jpg,
                                          404 when there is none; 400 for another variant
GET    /teacher/messages/colleagues?q=  → {threads} (F2): the caller's colleague threads, newest first; with q, up to
                                          20 colleagues with no thread (candidate true); 60/min per user
GET    /teacher/messages/colleagues/:colleagueId?before=|after=&limit= → {colleague {id, name, avatarUrl, roleName,
                                          roleBuiltinKey, disabled, canPost}, messages, nextBefore, latestId};
                                          404 for a student, the caller, an account that opens only the Admin
                                          console, or a disabled colleague with no thread; 60/min per user
POST   /teacher/messages/colleagues/:colleagueId {clientId, body?, attachmentId?} → 201 StaffMessage, or 200 with
                                          the message a repeated clientId made; 409 MESSAGING_NOT_ALLOWED; 422;
                                          30/min and 500/day per user, apart from the other posts
POST   /teacher/messages/colleagues/:colleagueId/read {lastReadMessageId} → 204; 422 for a message of another
                                          thread

# teacher: Word imports (content.tests.write; the caller's own imports, §16)
GET    /teacher/imports/capabilities    → {intakeEnabled, processingEnabled, retention}
GET    /teacher/imports/limits          → {maxBytes, formats, pasteMaxCharacters}
POST   /teacher/imports                 {requestId, title, readWithAi?} → 201 WordImport, idempotent on requestId;
                                          422 VALIDATION_FAILED naming readWithAi when it is true and the server
                                          has no assistant or the caller lacks ai.use (§16)
GET    /teacher/imports?status=&status=&q=&page=&limit= → {items: [WordImportHistoryItem], facets}; every item
                                          carries reviewCounts {needsAction, toConfirm} or null
GET    /teacher/imports/:id             → WordImport with its current sources
POST   /teacher/imports/:id/sources     multipart .docx | .doc | .pdf → 201 ImportUploadReceipt
POST   /teacher/imports/:id/sources/text {uploadId, expectedRevision, text} → 201 ImportUploadReceipt (§16);
                                          400 over 100000 code points as sent, 413 over 100000 after NFC or 20000
                                          non-blank lines, 415 for a NUL or invalid UTF-8, 409 IMPORT_CONFLICT
GET    /teacher/imports/:id/sources/:sourceId/download → a 60-second URL; 410 IMPORT_FILES_REMOVED
POST   /teacher/imports/:id/process     → 202; 503 IMPORT_PROCESSING_UNAVAILABLE without a worker
POST   /teacher/imports/:id/cancel
GET    /teacher/imports/:id/review | PUT | POST /:id/review/adopt   the draft, the teacher's save, a newer machine draft
GET    /teacher/imports/:id/source?role= → one source's extracted blocks
POST   /teacher/imports/:id/commit      → one draft test

# teacher: AI assistant (ai.use; a suggestion only, nothing is saved; 501 AI_OFF without a provider)
POST   /teacher/ai/questions/generate   {source | testId + stimulusId, types (the five stored), count 1..8,
                                          level b1|b2|c1, explanations, language}
                                          → {items: [{type, prompt, options?, answerKey, explanation}], usage}
POST   /teacher/ai/tests/:id/check      {checks ⊆ key|clarity|giveaway|language, language?} → {findings: [{severity,
                                          questionId, number, type, title, issue, fix: {kind, description, label?,
                                          payload?}}], usage}; 422 for a draft with no question or over 120,000 characters
POST   /teacher/ai/tests/:id/variant    {changes ⊆ reword|reorder|distract, difficulty same|easier|harder} → {changes:
                                          [{questionId, number, kind, title, before, after, payload}], usage}; 422 as check
POST   /teacher/ai/questions/:id/explanation {language, length?} → {text, usage}; 422 without an answer key
POST   /teacher/ai/questions/:id/distractors → {items: [{text, why}] (up to 4), usage}; 422 unless a single or
                                          multiple choice question with a key
POST   /teacher/ai/gaps/distractors     {before, after, answers, options?} → {items: [{text, why}] (up to 4), usage};
                                          for a gap in a group's material as the builder holds it, saved or not: its
                                          sentence on either side of the gap, the answers it accepts (the word first)
                                          and its wrong options; reads nothing stored; 422 when the first answer holds
                                          no word
POST   /teacher/ai/attempts/:attemptId/answers/:questionId/score-suggestion
                                        → {score (0 to the points, steps of 0.5), confidence, reasons, comment, usage};
                                          also needs teaching.grading and the caller's readStudentAnswers (403
                                          AI_READ_OFF); 409 ATTEMPT_IN_PROGRESS | ATTEMPT_VOIDED; 422 for an answer the
                                          grader marked itself or the student left empty
POST   /teacher/ai/assignments/:id/insights → {basis, items: [{kind, title, body, action, questionNumbers, types}]
                                          (up to 4), usage}; the same gates; 422 when no paper is handed in
POST   /teacher/ai/bank/cleanup         {checks ⊆ duplicates|tags, language?} → {scanned, truncated, duplicates, tags,
                                          usage} over the caller's own questions only, even for scope.all; 3 an hour
GET    /teacher/ai/usage                → {month, used, allowance, left, paused, requests, pending, categories}
POST   /teacher/ai/credit-requests      {amount 1,000..100,000, reason} → 201 AiCreditRequest; 409 AI_REQUESTS_OFF |
                                          AI_REQUEST_PENDING; 5 an hour

# admin: roles (people.roles.manage unless noted)
GET    /admin/roles                     → {roles: [{id, builtinKey|null, name, description, icon, color, custom, userCount,
                                          permissions (without the hidden keys), revision, editable, inProgressAttempts}],
                                          catalogue: [{key, group, adminLocked}]}
POST   /admin/roles                     {name 1..60, description ≤300, copyFromRoleId?} → 201 RoleSummary (icon key-round,
                                          colour gray); 403 TARGET_ROLE_NOT_ALLOWED, 409 ROLE_NAME_TAKEN,
                                          422 ROLE_NOT_ASSIGNABLE (the Assistant as the source) | ROLE_LIMIT_REACHED (200 roles)
PATCH  /admin/roles/:id                 {name?, description?, icon?, color?, expectedRevision} → RoleSummary; 403
                                          TARGET_ROLE_NOT_ALLOWED, 409 STALE_WRITE | ROLE_NAME_TAKEN
PUT    /admin/roles/permissions         {changes: [{roleId, key, granted}] (1..200), expectedRevisions} → {roles}; one
                                          transaction, refused whole: 403 TARGET_ROLE_NOT_ALLOWED, 409 STALE_WRITE,
                                          422 ROLE_LOCKED | STUDENT_NEEDS_TAKE_TESTS | KEY_NOT_GRANTABLE | CANNOT_ACT_ON_SELF
GET    /admin/roles/assignable          (people.users.manage) → [{id, builtinKey|null, name, icon, color, studentTarget}]:
                                          roles within the caller's own permissions, without the Assistant

# admin: data export (system.data_export, Admin only; 501 EXPORT_OFF without import storage and the worker)
POST   /admin/data-exports              {includeAnswers} → 202 DataExport {id, status queued|running|ready|failed|expired,
                                          includeAnswers, bytes, createdAt, completedAt, expiresAt, downloadedAt, downloads 0..3}; 409
                                          EXPORT_IN_PROGRESS while any export is queued or running; 429
                                          RATE_LIMITED + Retry-After while the caller has an export from the last hour that
                                          has not failed (a failed export and a refused request do not count); 10 a minute per actor
GET    /admin/data-exports/:id          → DataExport; another admin's export is 404; a ready export past expiresAt reads expired
POST   /admin/data-exports/:id/download → {url, expiresInSeconds: 60}: a presigned attachment, `quizzivy-export-YYYYMMDD.zip`,
                                          up to three times, by the requester (each signing audited, DataExport.downloads
                                          counts them); 404 for another admin's export, 410 EXPORT_UNAVAILABLE unless it is
                                          ready, unexpired and signed fewer than three times; 10 an hour per actor

# admin
GET    /admin/users                     (people.users.manage) ?tab=all|teachers|students|admins|disabled
                                          &status=must_change_password|never_signed_in &q &email (exact)
                                          &page &limit (10, 20 or 50) → {items: AdminUserRow[], page, facets}
GET    /admin/users/:id                 (people.users.manage) → {user, createdBy|null, classes (≤ 20), ownedContent,
                                          inProgressAttempts, activity (≤ 8), can}; 404
POST   /admin/users                     (people.users.manage) {fullName, email, roleId, classId?, delivery: email_link |
                                          temporary_password} → 201 {user: AdminUserRow, temporaryPassword?} with
                                          Cache-Control: no-store; 403 TARGET_ROLE_NOT_ALLOWED, 404, 409 EMAIL_TAKEN,
                                          422 ROLE_NOT_ASSIGNABLE | PASSWORD_SIGN_IN_DISABLED
PUT    /admin/users/:id/role            (people.roles.manage) {roleId} → AdminUserRow; 403 TARGET_ROLE_NOT_ALLOWED, 404,
                                          409 LAST_ADMIN | USER_OWNS_CONTENT {classes, tests, questions, media, assignments}
                                          | STALE_WRITE, 422 CANNOT_ACT_ON_SELF | ROLE_NOT_ASSIGNABLE
POST   /admin/users/:id/disable         (people.users.manage) → AdminUserRow; 403 TARGET_ROLE_NOT_ALLOWED, 404, 409
                                          LAST_ADMIN | STALE_WRITE, 422 CANNOT_ACT_ON_SELF
POST   /admin/users/disable             (people.users.manage) {userIds 1..100} → {disabled: [id], failed: [{userId, code}]}
POST   /admin/users/:id/enable          (people.users.manage) → AdminUserRow; 403, 404, 409 STALE_WRITE
POST   /admin/users/:id/sign-out        (people.users.manage) → 204; 403, 404, 409 STALE_WRITE
POST   /admin/users/:id/reset-password  (people.users.manage) {delivery: email_link | temporary_password} →
                                          {temporaryPassword?} with Cache-Control: no-store; 403, 404, 409
                                          ACCOUNT_DISABLED | STALE_WRITE, 422 CANNOT_ACT_ON_SELF | PASSWORD_SIGN_IN_DISABLED,
                                          501 without sending
POST   /admin/users/reset-passwords     (people.users.manage) {userIds 1..100 (1..40 for temporary_password), delivery}
                                          → {items: [{userId, fullName, email, temporaryPassword?}], failed: [{userId,
                                          code}]}, no-store; 422 PASSWORD_SIGN_IN_DISABLED, 501
POST   /admin/users/:id/transfer-content (scope.all) {toUserId, notify?} → {moved {classes, tests, questions,
                                          questionGroups, media, assignments}, leftBehind {imports, students}}; 403
                                          TARGET_ROLE_NOT_ALLOWED, 404, 409 USER_NOT_DISABLED | STALE_WRITE, 422
                                          INVALID_RECIPIENT; 10 a minute per actor (§5.7)
DELETE /admin/users/:id                 (people.users.manage) a disabled student only, else 409 RESOURCE_NOT_ARCHIVED;
                                          403 FORBIDDEN when the subset rule refuses,
                                          409 RESOURCE_REFERENCED {referencedBy}
POST   /admin/docs-session              (system.api_reference) opens the API reference for fifteen minutes (§5.5)
GET    /admin/api-reference             (system.api_reference) → {openapi, version, endpointCount, groups [{tag, count}]}, read once per
                                          process; 60/min and 600/h per actor
GET    /admin/api-reference/openapi.json (system.api_reference) → api/openapi.yaml as JSON, an attachment, no-store;
                                          10/min and 60/h per actor
POST   /admin/user-imports/preview      (people.users.manage) multipart {file, defaultRole: student | teacher,
                                          delivery: email_link | sheet} → {rows, newAccounts, existingEmails {count,
                                          sample ≤ 5}, invalid [{row, field, code}] ≤ 50, invalidCount, classes
                                          [{id, name}], emailBudget {remainingToday, limit} | null}; writes nothing;
                                          10 a minute per actor; 403 TARGET_ROLE_NOT_ALLOWED, 413
                                          USER_IMPORT_FILE_TOO_LARGE, 422 USER_IMPORT_* | CSV_NOT_UTF8 | XLSX_MACROS |
                                          XLSX_ENCRYPTED | PASSWORD_SIGN_IN_DISABLED, 501
POST   /admin/user-imports              (people.users.manage) the same plus requestId → 202 UserImportJob {id, status,
                                          total, processed, created, skipped, invalid, delivery, sheet | null, errorCode?};
                                          the same requestId returns the same job; 5 an hour per actor; 422
                                          USER_IMPORT_NOTHING_TO_CREATE besides the preview's codes
GET    /admin/user-imports/:id          (people.users.manage) → UserImportJob; another user's job is 404
POST   /admin/user-imports/:id/sheet    (people.users.manage) the importer only → text/csv attachment, no-store,
                                          full_name,email,role,class,temporary_password; once: 410 SHEET_UNAVAILABLE
                                          afterwards, for an email job, before the job is done and after 24 hours;
                                          404 for another user's job; 5 a minute per actor; 501

# admin: classes across teachers (scope.all; T-R5.11)
GET    /admin/classes                   ?tab=active|archived&q&teacher=disabled&page&limit (10, 20 or 50) → {items: [{id,
                                          name, scheduleLabel, room (derived, R8), schedule, teacher {id, name, avatarUrl, disabled} | null,
                                          studentCount, joinCode {code, expiresAt, maxUses, usesCount} | null, createdAt}],
                                          page, facets {active, archived}, disabledTeacherClasses}; every code in full, so
                                          no-store and 60/min and 600/h per actor
POST   /admin/classes                   {name, teacherId, scheduleLabel?, room?} → 201 Class, self-join on, with a code
                                          issued as rotateJoinCode's defaults while joining by code is on; 422
                                          INVALID_RECIPIENT for a teacher who is not active or lacks workspace.teacher
PUT    /admin/classes/:id/teacher       {teacherId, notify?} → Class; members, code and assignments stay; 404, 422
                                          INVALID_RECIPIENT; naming the current teacher writes nothing

# admin: organization settings (system.settings.write)
GET    /admin/settings                  -> OrganizationSettings {organization, signIn, retention, limits, limitDefaults, revision,
                                          updatedAt, updatedBy}
PUT    /admin/settings                  {organization, signIn, retention, limits?, expectedRevision} -> OrganizationSettings; 400
                                          VALIDATION_FAILED per field | 409 STALE_WRITE | 422 SIGN_IN_POLICY_LOCKOUT; a save
                                          that changes nothing keeps the revision and writes no audit row
POST   /admin/settings/sign-in-impact   {signIn} -> {affectedUsers, affectedAdmins, activeAdmins, actorLocked}; writes nothing
POST   /admin/settings/retention-impact {retention} -> {answers {attempts, answers} | null, focusEvents, accounts {anonymise,
                                          skippedOwners} | null}: what tonight's sweep would do under it (§13.3); writes nothing
POST   /admin/settings/logo             multipart {file, variant light|dark} -> {sha256, type, width, height}; 413 | 415
                                          MEDIA_TYPE_UNSUPPORTED (not a PNG) | MEDIA_UNREADABLE | IMAGE_DIMENSIONS; 20 an hour

# admin: terms (system.settings.write; R8, DG-93)
GET    /admin/settings/terms            → {items [{id, name, startsOn, endsOn, state current|upcoming|past}]}, newest
                                          first, state on today in the caller's zone
POST   /admin/settings/terms            {name, startsOn, endsOn} → 201 Term | PATCH /:id {name?, startsOn?, endsOn?}
                                          → Term | DELETE /:id → 204; dates inclusive; 400 naming endsOn before
                                          startsOn, or a blank name; 409 TERM_OVERLAPS {termId, name}, from the
                                          exclusion constraint; audited term.created, term.updated, term.deleted

# admin: audit log (system.audit.read; §13.4)
GET    /admin/audit-log                 ?category=accounts|classes|attempts|tests|media|imports&q&range=today|7d|30d|all|custom
                                          &from&to&page&limit (default 10) → {items: [AuditEntry], page, pageSize, total, facets},
                                          newest first; 60/min and 600/h per actor
GET    /admin/audit-log/export          ?period=7d|30d|year&format=csv|json&category&q → an attachment, no-store, streamed;
                                          422 EXPORT_TOO_LARGE over 100,000 entries; audited as audit.exported; 5/min and
                                          30/h per actor

# admin: readings (R5, T-R5.18); a section is null without its key
GET    /admin/overview                  (workspace.admin) → {organizationName, people|null, classes|null, dailyActive|null,
                                          attention, recentChanges|null, storage|null}: people and dailyActive need
                                          people.users.manage, classes scope.all, recentChanges system.audit.read, storage
                                          system.settings.write; attention rows with a count of zero are left out
GET    /admin/summary                   (workspace.admin) → {mustChangePassword|null, newLeads|null}: null without
                                          people.users.manage and system.leads
GET    /admin/usage                     (system.settings.write) → {seats, teachers, storage, media, imports, email, database,
                                          attemptsKept, aiCredits|null, warnAtPercent}: each limit resolved as §5.6 says,
                                          null where there is none

# admin: consultation requests (system.leads, Admin only; R11, §9.1)
GET    /admin/leads?status=new|contacted|closed&q=&page=&limit=   → the requests, newest first; q matches the name without
                                          case or accents, or the number by its digits
GET    /admin/leads/:id                 → Lead
PATCH  /admin/leads/:id                 {status?, note? (≤ 1000)|null} → Lead; a new status records who and when. Audited as
                                          lead.updated: the status before and after and whether the note changed, never
                                          the note, the name or the number
DELETE /admin/leads/:id                 → 204, for good; audited as lead.deleted, without the person

# admin: AI credits (ai.credits.manage)
GET    /admin/ai/credits                → {month, pool, daysToGo, onPace, withinPool, allowances, active, idle,
                                          teachers, requests, rules}
PATCH  /admin/ai/rules                  {defaultAllowance?, warnPercent? 50..99, onTeacherLimit? pause|request}
                                          → {rules, rewritten}
POST   /admin/ai/credits/additions      {credits} → 201 AiPool; the approval to spend beyond the plan
PUT    /admin/ai/teachers/:userId/allowance {custom?, credits?, paused?} → AiTeacherMonth; 409
                                          AI_ALLOWANCE_BELOW_USE; the subset rule applies (FORBIDDEN)
POST   /admin/ai/credit-requests/:id/approve | /decline → {request, allowance}; 409 AI_REQUEST_DECIDED |
                                          AI_REQUEST_EXPIRED; the subset rule applies

# student
POST   /app/classes/join                {joinCode} → Class      (already-authed path)
GET    /app/classes                     → MyClass rows; since R8 each carries schedule and room, derived as
                                          the teacher's are, and no date, note or count
GET    /app/week?start=YYYY-MM-DD       → {start, end, days [{date, items}] (7)}; learning.take_tests (R8): start is
                                          moved to its ISO week's Monday in the student's zone, today's week by
                                          default; items are {kind: session, classId, className, startsAt,
                                          durationMinutes, room, note, cancelled} for the classes the student is
                                          a member of now, not archived, and {kind: due, assignmentId, title,
                                          closesAt, state not_started|in_progress, durationMinutes|null} for
                                          the assignments that close for them in the week, not handed in
GET    /app/grades?classId=&before=&limit= → StudentGrades {classes [{id, name}], average|null, skills [{skill,
                                          percent}], items, nextBefore|null}; learning.take_tests (R9): the
                                          caller's own results, one item per assignment handed in, newest
                                          first, before an instant (exclusive), limit 20 (at most 50); classes
                                          are the student's classes with results; an item is {assignmentId,
                                          attemptId, title, class|null, submittedAt, display score|pending|
                                          submitted} with score, max, percent and band present only with
                                          display score (§9); average and skills over those items only; a
                                          classId the student is not a member of 404
GET    /app/assignments                 → {dueNow,upcoming,completed}; a card with a live attempt
                                          carries liveAnsweredCount
GET    /app/assignments/:id
POST   /app/assignments/:id/attempts    → create or resume → Attempt + ordered questions + sessionId
                                          409 MAINTENANCE_SCHEDULED {startsAt, endsAt} for a strict
                                          start that would run into a window; a flexible start
                                          only while one is under way, and moved through each
                                          window scheduled ahead (§13.9)
                                          startOrResumeAttempt accepts resume; a Continue never
                                          starts an attempt (#237)
GET    /app/attempts/:id                → Attempt + questions + serverTime + audioPlays
                                       a question's audio and a group recording's policy are
                                       StudentAudioPolicy: maxPlays, allowSeek, showTranscriptAfterSubmit
                                       and allowPause, all present
                                       optional session names the tab's held session;
                                       a different session on a live attempt answers
                                       200 with superseded:true, that held session id,
                                       and an empty beacon token, without a write
PATCH  /app/attempts/:id/answers        {sessionId,answers:[...],events:[...],activeMs?} → {savedAt, serverTime, deadlineAt}
POST   /app/attempts/:id/late-answers   {sessionId, answers: {questionId: {answer, typedAt?}}} → {receivedAt, late, notKept};
                                          answers that missed the deadline (T-V11.2, below)
POST   /app/attempts/:id/events         standalone flush (sendBeacon path); takes activeMs? as a save does (F1)
POST   /app/attempts/:id/audio-play     {questionId,sessionId?} → {plays, maxPlays}; 409 SESSION_SUPERSEDED | ATTEMPT_CLOSED | DEADLINE_PASSED
POST   /app/attempts/:id/group-audio-play {recordingId, playId, sessionId} → the count of a recording a group shares
                                          (§11.5); a playId sent again counts once, and for another recording is 409
                                          PLAY_ID_CONFLICT; else as audio-play
POST   /app/attempts/:id/submit         idempotent; 409 if already closed; 409 DEADLINE_NOT_REACHED
                                          {deadlineAt} for timer_expired more than 5 s early
GET    /app/attempts/:id/result         → Attempt + review policy + sections + questions,
                                          each question naming its sectionId
GET    /app/media/:assetId/url          → short-lived signed URL
GET    /app/flashcards                  → {dueToday, minutes, nextDue, lists, streak} (R10)
GET    /app/flashcards/session?listId=|lessonId= → {cards (50 at most), remaining}; due words first, then new ones
POST   /app/flashcards/reviews          {reviewId, wordId, grade: again | hard | good | easy, lessonId?} → {dueAt,
                                          intervalDays, known}; a reviewId sent again changes nothing
GET    /app/courses                     → the courses of the student's classes, with what comes next (R10)
GET    /app/courses/:id                 → StudentCourse: units and lessons with their state, and what a closed unit
                                          waits for
GET    /app/lessons/:id                 → StudentLesson; 409 LESSON_LOCKED names what comes first and holds none of
                                          the lesson
POST   /app/lessons/:id/complete        → {done, total, next}; a reading, a video or a listening lesson, else 400
GET    /app/messages/threads            → {threads}: the student's direct threads and the channels of their current,
                                          non-archived classes that have a post (R7, learning.take_tests)
GET    /app/messages/teachers/:teacherId?before=|after=&limit= → {teacher {id, name, avatarUrl, classNames, former,
                                          canPost}, messages, nextBefore, latestId}; 404 for a teacher the student
                                          has no thread with and no current, non-archived class of
POST   /app/messages/teachers/:teacherId {clientId, body} → 201 StudentMessage (text only); 409
                                          MESSAGING_NOT_ALLOWED; 422; 10/min and 200/day per user
GET    /app/messages/classes/:classId?before=|after=&limit= → {readOnly: true, class, teacher, messages, nextBefore,
                                          latestId}; a POST to the path answers 405 with Allow: GET
POST   /app/messages/teachers/:teacherId/read | /classes/:classId/read {lastReadMessageId} → 204
GET    /app/messages/attachments/:id?variant=original|preview → {url, expiresAt}, for a file in a thread the
                                          student reads; variant as for staff
```

**Prefixes.** `/teacher/*` holds the teaching operations, `/admin/*` the platform's, `/app/*` the student's (the API keeps the prefix the web's addresses dropped, §5.8) and `/auth/*` the caller's own session and account; `/me/*` accepts only the `self` requirement. Every operation that requires a bearer token declares its permission as `x-permission` (§5). Under `/teacher/*` and `/app/*`, an id the caller does not reach answers exactly as a missing one does. The v0.7.0 paths under `/admin/*` that moved no longer answer (T-R5.36, T-R3.3): each gets the same `404` as any path the contract does not declare. `GET` and `POST /admin/classes` are the Admin's `listAllClasses` and `createClassForTeacher` (D-053), so a teacher's token gets `403` there.

**`User`** adds only optional `displayName` and `avatarUrl`; it never carries
phone, locale, timeZone or preferences. Student class/intro/join-preview teacher
names use the chosen display name, falling back to full name, without a new
private field. `CurrentUser.avatarUrl` is the caller's photo as a presigned GET valid 24 hours, set by `PUT /me/avatar` and cleared by `DELETE /me/avatar` (T-R4.8); `User` leaves it unset until a list that shows other people's photos has its own task.

**`CurrentUser`** adds optional private `phone`, `locale`, `timeZone` and
`preferences` to `User`'s fields, plus `permissions`, the keys the user's role holds in catalogue order, and `workspaces`, the consoles the user may open (`teacher`, `admin`, `app`). Only a response about the caller carries it: login, Google sign-in, `GET` and `PATCH /auth/me`, and `POST /auth/google/link`. A payload about someone else, such as the student on an attempt under review, carries `User`, so one user's permissions never reach another user's payload.

`deleteClass` and `deleteUser` answer `RESOURCE_REFERENCED` with `details.referencedBy`, which names what still references the row: `assignments`, `attempts`, `audit`, `members`, `owned_content` or `other`. Later releases add values, and a client treats one it does not know as `other`. The other permanent deletes (`deleteAssignment`, `deleteTest`, `deleteTestVersion`, `deleteQuestionGroup`) answer `RESOURCE_REFERENCED` without details.

**During a maintenance window**, every route answers `503 MAINTENANCE`, with `details {startsAt, endsAt}`, `Retry-After` (seconds until the end) and a vi/en message. The exceptions are `GET`/`HEAD` `/livez`, `/healthz` and `/public/status`. The 503 comes before authentication and rate limiting, so an expired token also gets it. A `POST /auth/logout` refused this way still clears the refresh and docs cookies when it carried the refresh cookie. The family is not revoked: the device is signed out, but a copy of the token held elsewhere stays usable for as long as it is rotated, because each rotation renews the lifetime and the cleared cookie can no longer trigger reuse detection; only a password reset, a disable or a password change ends it. The same holds for a logout the limiter refuses (429) and one whose revoke fails (500).

**A request the contract does not describe** is answered in the envelope, in the caller's language and with the request id. A path nothing serves answers `404 NOT_FOUND`, without the maintenance window being read. A path the router cleans (`//auth/me`, `/a/../b`) is first redirected to the cleaned path with 307, as before. A path under a method it does not serve answers `405 METHOD_NOT_ALLOWED` with an `Allow` header naming the methods it does serve; during a window it answers the 503 as every request to that path does. `HEAD` is answered as `GET` without a body on the operations that need no token (`GET /public/status`), and on `/livez` and `/healthz` as before; on a `GET` that needs a token it answers the same 405, with or without a token. Neither answer reaches a handler or spends a rate-limit bucket.

**Body readers and refusals.** The rate limiter's body key reads first on
login, Google sign-in, join preview and in-app join; the body-limit middleware
reads next, and the contract validator reads the buffered body last. A
non-streamed body the limit middleware cannot finish reading answers
`408 REQUEST_INCOMPLETE`: the request may be sent again. The earlier body-key
reader can swallow a read error on those four operations, so a declared body
that ends early can still answer 400 instead of 408. Streamed uploads have
separate handling. Every operation taking a JSON body declares the
validator's 400 response; malformed or schema-invalid bodies are
`400 VALIDATION_FAILED`, and so is a request that carries the character U+0000 in
a body string, a body member name, a query parameter or a path segment (v0.83).

**The AI assistant** (D4). With no provider (`ANTHROPIC_API_KEY` unset, so `Assembly.AI` is nil) every `/teacher/ai/*` and `/admin/ai/*` operation answers `501 NOT_IMPLEMENTED` with the code `AI_OFF`, before it reads anything, and `PublicStatus.ai` is false. Otherwise a suggestion operation, which needs `ai.use`, goes in this order: it reads what it will send through the caller's own scope (another teacher's id answers as a missing one), reserves its feature's ceiling in credits (generate 200, check 300, variant 300, explanation 20, wrong options 20, score 30, insights 60, bank clean-up 200), calls the provider, and ends the reservation with `Finish`, the one place that settles or releases. `Finish` settles what the provider billed, including the tokens of a refusal or of an answer that could not be used, and releases the rest, also when the handler panics or the caller goes away. The answer carries `usage {credits, left}`.

- **Refusals.** A paused teacher is refused before any lock: `403 AI_PAUSED`. An allowance or a pool that cannot cover the ceiling is `402 AI_CREDITS_EXHAUSTED` with `details.scope` `teacher` or `pool`, and nothing is held. `403 AI_READ_OFF` is a teacher whose `readStudentAnswers` is off asking for a feature that sends a student's answer. A provider that stays down after three retries, refuses, answers something no decoder can use, or rejects the request (a bad key or account, logged at ERROR for an operator) is `503 AI_UNAVAILABLE` with `Retry-After: 30`, and nothing is written. The other codes are `AI_REQUESTS_OFF`, `AI_REQUEST_PENDING`, `AI_REQUEST_DECIDED`, `AI_REQUEST_EXPIRED` and `AI_ALLOWANCE_BELOW_USE`.
- **The bank clean-up is one pass.** It reserves its 200 credits once, before the first call, and plans only the calls whose worst case at the configured prices fits that reservation. It makes at most five calls at the same time (up to four of 50 questions to tag, and one that judges the closest pairs of prompts) inside 45 seconds, which with the 10 seconds allowed to settle keeps it under the proxy's 60-second idle timeout, and ends with one `Finish` of the usage of every call the provider billed, on success, on a failed call, when the caller goes away and when a call panics. A call that fails, a call cut off by the time and a call the reservation could not cover leave what the other calls found in the answer with `truncated` true, and what was billed is settled; only a pass in which no call gave a usable answer is `503 AI_UNAVAILABLE`. A rewording that shares few words with the original is not found, and neither is a prompt typed without its diacritics next to its accented twin, because pairs are chosen by the words their prompts share, as typed; a duplicates call too long for its cap is cut to the best pairs that fit and the answer is `truncated`, never refused.
- **A variant is one pass.** It reserves its 300 credits once and asks about the questions 8 to a call, at most five calls at the same time inside the clean-up's 45 seconds, ending with one `Finish` of what every call was billed. The changes of the calls that answered usably are returned in paper order, and a question whose call failed or was cut off by the time gets no change; only a pass in which no call gave a usable change is `503 AI_UNAVAILABLE`.
- **What a suggestion is checked against.** A score is moved to the nearest multiple of 0.5 up to the question's points; a wrong option that repeats an option is dropped; a clean-up tag for a question the call did not ask about, and a duplicate pair the call did not offer, are dropped; a formatted question is read for its words and never rewritten.
- **What leaves the system (D20).** Each prompt carries only what its feature needs. Generate: the pasted or chosen passage, or a standalone run's topic (its first 8,000 characters), the types, count, level and language; a run fitted to a section also sends the section's title, instructions and the type and prompt of each of its questions, group members included (at most 8,000 characters, no key). Check and variant: the draft's prompts, options, keys, explanations and passages, up to 120,000 characters; a check and a variant read the members of the test's groups with their groups' passages. Explanation and wrong options: the one question. Bank clean-up: the prompts, types and tags of the caller's own questions, newest first, at most 2,000 read, named q1 to qN in every call so that no id is sent; no call carries more than 50 questions to tag (the first 200 that have no tags, with the tags the bank already uses so a suggestion reuses them) or more than the questions of the 100 closest pairs of prompts, and a question without a pair is never sent for duplicates. Score: the question, its accepted or sample answers and the student's answer text. Insights: per question the correct rate and the eight most frequent wrong answer texts with their counts. No operation sends a student's name, email, id or class, an attempt id, or who wrote what; `operations_test.go` and `ai_flow_test.go` assert it with a fixture whose student is named in every other field. The two features that carry a student's words also need `teaching.grading`, and the score suggestion only for a short answer waiting for a mark by hand. No AI response reaches a student payload.
- **The subset rule.** The three Admin writes that name one teacher (`setAiAllowance`, which also pauses and resumes, and the two credit-request decisions) call `access.CanActOn`; a target outside the subset answers `403 FORBIDDEN`. `cmd/maintenance ai-credits` runs the same handlers as System and is not asked.
- **Limits per signed-in user.** The seven suggestions and the console writes 10 a minute and 100 an hour, the bank clean-up 3 an hour, the credit request 5 an hour, and the two reads (`getAiUsage`, `getAiCredits`) 60 a minute and 600 an hour.
- **Notifications.** Three kinds join the nine, all for the teacher's bell and none with a switch: `ai.allowance_warning` (once a month, when use crosses the warning share), `ai.credit_request` (to every holder of `ai.credits.manage`) and `ai.credit_request.decided`. Their params are `used`, `allowance`, `credits`, `teacherName` and `decision`.

**Notifications** (R4). `GET /me/notifications`, `POST /me/notifications/read`, `GET /me/summary` and the switches (five in R4, seven since R7, eight since R10) are the caller's own and need only `self`. A notification is a `kind` and its `params`; the server sends no sentence and the reader's console words it. Fourteen kinds exist: for a teacher `attempt.submitted`, `attempt.flagged`, `assignment.closing`, `class.joined`, `join_codes.rotated`, the three AI kinds above, `content.transferred` (T-R5.10) and `class.teacher_changed` (T-R5.11), and for a student `assignment.opened`, `assignment.due_soon`, `assignment.extended` and `result.ready`. Five switches govern seven of them: `attempt.submitted`, `attempt.flagged`, `assignment.closing` and `result.ready` each their own kind, and `assignment.due_soon` the student kinds `assignment.opened`, `assignment.due_soon` and `assignment.extended`. `class.joined`, `join_codes.rotated`, the three AI kinds, `content.transferred` and `class.teacher_changed` have none. A switch that is off writes nothing. A list is newest first, 20 by default and 50 at most, and is the only keyset list in the contract (`before`); every other list is offset-paginated (O-20). `audience` (v0.79) narrows a list, a count and a marking to one console's kinds.

*Who is told, and when.* A notification is written after the change that caused it has committed, under a budget of its own that the end of the request does not cancel; a failure is logged and never fails the request. The teachers are the assignment's creator and the teachers of a target class the student belongs to (`visibility.PaperReaders`, the rule that lets a teacher see a paper, read the other way), each once, so a teacher of another class is told nothing about this student. `attempt.submitted` merges the papers handed in on one assignment into one notification per fifteen minutes, a timed-out paper being a hand-in; `attempt.flagged` is written once, when the integrity policy flags a paper, and never for a teacher's own flag or under `warn`; under a flexible assignment (F1) the first counted absence flags the paper, and each later counted absence on a flagged flexible paper writes the notice again with the new `focusLost`, under a key of its own for each quarter of an hour on the clock (`flagged:<attemptId>:<bucket>`), so a teacher holds at most one such notice per attempt for each quarter of an hour, which each later absence in it updates and marks unread again; `class.joined`, which has no switch, on a join by code; `join_codes.rotated` by the start-up rotation (§6.1), which R5 removed (T-R5.1): the kind stays so that what it wrote still reads, and nothing writes it now. The student is told `assignment.extended` when `notify` is true on an extension (everyone whose close it moved) or on an override that moves a close (those it gave time past the assignment's own close), and `result.ready` when a teacher finishes grading and the review policy shows the score at that moment; a `result.ready` notification carries the title and the attempt, never a score. *Due-time items.* `GET /me/summary` and `GET /me/notifications` first write what the passing of time has earned the caller, at most once in five minutes per caller in the serving process; there is no timer and no job. A moment older than seven days is not made up, a row the caller already holds is left as it is, read or not, and a switch that is off writes nothing. For a student: `assignment.opened` (when the assignment opened or was published, whichever is later), `assignment.due_soon` a day and an hour before the student's own close (an override and an early close included) while they have handed nothing in and have an attempt left and the test was available at that moment, and `result.ready` at the close of an `after_close` release for a paper with nothing waiting for a mark. For a teacher: `assignment.closing` an hour before the assignment's close, with the number of students they reach who have not handed in and whose own close is the assignment's. A close that moves earns its reminders again.

**Notifications and email in R7.** Five kinds join the fourteen: `content.shared` (to each new recipient of a share sent with "Send a notification": the sharer, the kind, the name, the access and the message) and `test.published_by_collaborator` (to a test's owner when a Can-edit recipient publishes), neither with a switch; `message.received` (a staff member's, per direct thread, a colleague thread's too since F2, with `colleagueId` in its target and no class) and `message.from_teacher` (a student's, per thread or channel, with the class's name for an announcement), both under the `message.received` switch; and `summary.weekly`, the teacher's Monday summary of the week before, under its own switch, off in the app by default. A message item is one per reader per thread: while the thread stays unread each new message adds to its count, changes its excerpt and gives it a new id and `createdAt`, so a client must not key it by id across polls; it is marked read when the reader's pointer leaves nothing unread. Each switch's `email` sends that event's email, and a student's one switch covers both channels (DG-82). The emails are the flagged attempt (under flexible, one more for each quarter of an hour that writes a repeat, F1), the announced extension, the immediate result, the share, the change of teacher (to both teachers), the 15-minute submissions digest, the new message (ten minutes after it, only while the thread is unread, at most once per thread per 30 minutes), the due-soon reminders a day and an hour before the student's close, the teacher's closing warning, the after-close result for a graded paper, the weekly summary, and the AI assistant's three, which have no switch. An email names the sender and the class and links to the page on its recipient's host; it never carries a message body, a code, a password or a score, and it ends with a link to the recipient's notification settings. Times are in the centre's zone (`APP_TIMEZONE`). `NOTIFY_EMAIL_EVENTS` turns any event's email off for everyone. An address on the suppression list gets nothing (`receiveEmailEvents`).

**Late answers** (T-V11.2, [`docs/plan/20-data-model.md`](Plan-20-Data-Model) §76). `sendLateAnswers` takes the answers a tab could not save before its paper's time ran out, from the session that holds the attempt, and keeps them in a table of their own that no mark, count or queue reads. A paper still open past its deadline is closed first, as the timer would have. `409` says why nothing was kept: `DEADLINE_NOT_REACHED {deadlineAt, serverTime}` when there is time left after all, because the deadline was extended meanwhile or the device's clock runs ahead; `ATTEMPT_CLOSED {questionIds}` for a paper handed in before its deadline, or that went on elsewhere and has ended there, naming the questions whose answer in the request is not the one that counts; `SESSION_SUPERSEDED` for one that went on elsewhere and is still open; `ATTEMPT_VOIDED`. The first answer to a question that arrives stands, so sending again changes nothing. An answer that is blank or equal to the one that counts is not kept, because nothing is missing. The reply names every other question of the request in one of two lists: `late` when this very answer is kept for the teacher and does not count, `notKept` when it neither counts nor is kept, because the device itself says it was typed after the deadline, another late answer to the question arrived first, or it does not fit the paper.

The teacher's review carries `lateAnswers` by question: the answer, `receivedAt`, `lastHeardAt` (the last sign of the paper before its deadline that the server still holds: an answer saved, time reported, an integrity event, or the start) and `resultReleased` (whether the student could already read something of this paper's result when it arrived: the score of each question, the correct answers, the explanations, or a recording's transcript; a result that was out counts even if the assignment was opened again since), which are the server's own, and `typedAt`, which is the device's word. `acceptLateAnswers` puts the late answers of the questions it names in the place of the ones that count and marks them as at hand-in; a mark given by hand to an answer that is replaced goes with it, a graded paper that now holds an answer waiting for a mark goes back to being graded, and what was replaced stays in `replaced`. A mark names the answer it is for: the teacher's three reads (the review, the grading queue and the answers to one question) carry `answerVersion`, 1 for the answer the paper closed with and 2 for a late one accepted in its place, and `gradeAttempt` takes it back with each item. When the answer that counts is another one by then, nothing of the request is saved and it is refused with `409 STALE_WRITE {questionIds}`. An item without `answerVersion`, as clients before v1.2.2 send it, is saved as before. The audit entry `attempt.late_answers_accepted` holds the questions and the score before and after, never the student's words. The student's result carries `lateAnswer` on a question, with `accepted`. The teachers of the paper get one `attempt.late_answers` per attempt, in the app only. The data export (T-R5.15) holds `late_answers.csv` beside `answers.csv`.

**Notifications in v1.1** (T-V11.4, T-V11.5, T-V11.14). Where the paragraphs above differ, this one holds.

*The switches* are eleven, and each governs the kind of its name and the kinds beside it:

| Switch | For | Also governs |
|---|---|---|
| `attempt.submitted` | a teacher | `attempt.late_answers` (T-V11.2) |
| `attempt.flagged`, `assignment.closing`, `summary.weekly` | a teacher | |
| `content.shared` | a teacher | `content.transferred`, `test.published_by_collaborator`, `class.teacher_changed`, `session.changed_by_colleague` |
| `assignment.opened` | a student | `assignment.extended`, `assignment.rescheduled`, `assignment.reopened`, `assignment.deleted`, `attempt.extended`, `course.assigned` |
| `assignment.due_soon` | a student | `assignment.missed` |
| `result.ready` | a student | `result.changed` |
| `session.changed` | a student | |
| `practice.reminder` | a student | |
| `message.received` | both | `message.from_teacher` |

`attempt.reset`, `attempt.voided`, `class.joined`, `class.enrolled`, `class.removed` and the three AI kinds have no switch. `session.changed` stops a student's email alone: the bell always has it. `practice.reminder`, `course.assigned` and `attempt.late_answers` have no email. `join_codes.rotated` is gone from the contract, since nothing wrote it.

*Due-time items* are written for every account by the scheduler that sends the email, at the moment they fall due; reading the bell still writes what is missing. `assignment.opened` is emailed. A due-soon moment that is the moment the test opens is dropped. A reminder that waited for the daily email limit is checked again when it is sent, says the time that is left then, and is not sent for a test that closed meanwhile.

*A class's sessions.* The first change sent with `notify` opens a notice for the class: `session.changed` goes to its enabled students at once, and one email ten minutes later says how things then stand. The changes of those ten minutes join it, one entry for each session or series with the time the class last knew and the time it is now, and one put back as it was leaves it; when none is left the item goes and no email is sent. A change without `notify` corrects an entry still waiting and tells nothing of its own. A repeating session is told once and never week by week, and a session that is over both as it was and as it would be is never told. The class's teacher gets the same as `session.changed_by_colleague` when somebody else made the change. The note is sent as written.

*A student's tests.* To the assignment's enabled students who have not handed in: `assignment.rescheduled` for a change of the window of a published assignment, compared to the minute, with the open and the close each student then has, at once in the bell and in one email ten minutes after the first change (not for `closeNow`, and not for a student whose own dates it does not change); `assignment.reopened`; `assignment.deleted`, only when it had opened; and `assignment.missed`, once, at 07:00 on the student's own morning after their close. A test of a course lesson is never `missed` or `rescheduled`. To the student of the attempt: `attempt.extended` with the minutes, `attempt.reset`, `attempt.voided`, and `result.changed`, the one kind that carries a score, with the old and the new mark, while the review policy shows them the score. A reason written for the activity log is never sent.

*Courses and classes.* `course.assigned` once for a student who is in several of the classes, and not for one who had the course; `class.enrolled` and `class.removed` when somebody other than the student does it, and not for an archived class. The units that the day itself opened are named in the evening's `practice.reminder`.

*Email to a student.* At most three of these emails on one of the student's own days. The rest wait for one email at 07:00 the next morning, which leaves out what was read in the app by then and counts as one of that day's three. One that would come too late there, for a session or a close before that morning, is sent at once.

**The review options and the note.** `review.release` is `on_submit` or `after_close`; `review.showClassAverage` and `studentNote` are the teacher's other two choices. On `createAssignment` an omitted field takes its default (`on_submit`, false, no note); on `updateAssignment` an omitted one keeps what is stored, every other field is replaced, and `studentNote: null` clears the note. The note is trimmed by the server and stored as NULL when nothing is left; the contract counts its 500 characters before trimming. It is plain text everywhere it is drawn and is carried to a student on the assignment's detail only.

**The live lock.** While the derived status is `open` (from `opensAt` up to, not including, `closesAt`, and before an early close), `updateAssignment` refuses a change to `testVersionId`, `durationMinutes` or `maxAttempts` with `409 ASSIGNMENT_LOCKED`, whether or not anyone has started; sending the stored value is not a change. A change of `mode` (F1) answers the same while the assignment is open and also, whatever its status, once any attempt exists, so an attempt never changes mode under a student. The check precedes the version check, so a scheduled or closed assignment that has attempts still answers `VERSION_LOCKED` for a changed version, and its timing stays editable.

**The closed rule.** An assignment that is closed (its window has ended, or it was closed early) stays closed under `updateAssignment`. A `window` that would make it scheduled or open again, or that opens after the early close it keeps, answers `409 ASSIGNMENT_CLOSED`: that is a reopening, and `reopenAssignment` does it with a reason and an audit row. The two operations take complementary sets, as `extendAssignment` and `reopenAssignment` do. A save that leaves it closed is unaffected: the stored window, an earlier close, `closeNow` (while the window has opened: with `opensAt` ahead of now it is `400 VALIDATION_FAILED` naming `closeNow`, for every status), any other field, and a later close on an assignment closed early (a save never lifts an early close).

**Release after the close.** The effective close of an assignment is the earlier of its early close and `closesAt`. Until `now` reaches it, a result whose assignment releases `after_close` is read as if the policy hid the score, the marks, the answer key and the explanations, and its grader's comments are not sent: the result's `review.showScore`, `showCorrectAnswers` and `showExplanations` are false, `review.release` and `review.showClassAverage` are as stored, and `releasesAt` is that close. A pending manual answer and a transcript keep their own gates. The student's assignment card shows no score before the same moment.

**`classAverage`** on a result is the mean, over the students who qualify, of each one's best graded attempt as earned over total, as a percent (0 to 100, rounded to two decimals). A student qualifies when they are targeted (through a class or by name) and enabled and have a graded attempt; voided, submitted-but-ungraded and timed-out-but-ungraded attempts count for nothing. It is present only when `review.showClassAverage` is on, this result is released, the assignment has closed and at least 3 students qualify, and no student is named.

**`liveAnsweredCount`** on a student's assignment card is the number of the live attempt's saved answers that say something, by the rule the engine's navigator applies (`web/src/features/take-test/answered.ts`): a choice with an option picked, a true/false with a value, a text that is not blank, and a fill-in with every blank of the frozen question filled. Blank means empty after removing the whitespace JavaScript's `trim()` removes. An answer that exists only in the browser's draft is not counted. The field is absent when there is no live attempt. The teacher's monitor applies the same rule to a row's `answeredCount`, so a saved answer the student has since cleared counts on neither screen.

**`classIds`** on a student's assignment card is every class the assignment targets that contains the student and is not archived, empty for a student targeted only by name, so a paper given to two of the student's classes can be next on both class cards; `classId` and `className` are set only when it holds exactly one class.

**The result's `sections`** are the paper's parts in test order, and every result question names its `sectionId`. Both are present under every review policy, because the attempt already showed the student its parts; the page sums a part's score from its questions' `earned`, which the policy still gates.

**A removed answer** (R5, T-R5.17b). An answer the retention sweep removed (§13.3) carries `answerRemoved: true` and no `answer` on a `ResultQuestion`, in `getAttemptForReview`'s answers and on a `QuestionAnswerRow`; its scores stand. One that never had a manual mark no longer waits for one, in the grading queue, the counts and the badges, and grading it is `409 ANSWER_REMOVED`.

**Question types (R6).** Every change is additive (D-062), so R6 adds no contract step for R7. `QuestionType` gains `tfng`, `matching` and `essay`. The bank's `QuestionInput` takes `selectCount` (a multiple choice), `maxWords` (a short answer), `matchAllowReuse` and `matchItems` (`{text, correctOption}`, the option by its index in the same request; matching) and `rubric` (`{label}`, at most six; an essay), and refuses each on any other type with `400 VALIDATION_FAILED`; the teacher reads them back with ids and, for an item, its `key` and `correctOptionId`. Keys are labels the server derives from the stored ordinal (`shared/matchkey`: choices i to xii, items A to T; D-063). The student projection (`StudentQuestion`) carries `selectCount`, `maxWords` and `matchAllowReuse` as rules, and `matchItems` as `{id, key, text}` only: no `correctOptionId` and no rubric before submission. `tfng` and `matching` options keep their authored order whatever `shuffleSeed` says. A matching answer is `{type: 'matching', pairs}`; the autosave refuses it on another type. `ResultQuestion` adds `correctMatches` (`{itemId, optionId}`, under `review.showCorrectAnswers`), and `band` and `criteria` (`{id, label, band}`, under `review.showScore`, once the essay is graded), each absent otherwise; `AttemptScore` adds `band` (every scored question a graded essay) and `gradedBy {name}` (the student's result only, D-072, D-074). `POST /teacher/attempts/{id}/grade` takes, for an essay, a `band` or `criteria` (`{criterionId, band}` for each criterion) and no `points`, and answers a mark that does not fit its question with `422` `GRADE_NEEDS_BAND`, `GRADE_CRITERIA_INCOMPLETE`, `GRADE_NEEDS_POINTS` or `GRADE_BAND_NOT_ALLOWED`. Images and audio inside a prompt or an explanation (DG-109, D-064): `StudentQuestion.promptAssets` and `ResultQuestion.promptAssets` sign a prompt's images, `ResultQuestion.explanationAssets` an explanation's media only under `review.showExplanations`, and no other student operation signs them. An engine older than R6 shows a question of a type it does not know as the reload block, so an old tab is asked to reload.

**Sharing (R7).** A grant is a `ShareGrant`, its grantee and access; a recipient sees the content's `access` and `owner` on `Test`, `QuestionSet`, `AdminQuestion` and `SharedWithMeItem`. Another teacher's content without a grant answers exactly as a missing id, on every operation and in every body slot the contract names (`resourceId`, `setId`, `forTestId`, `questionIds`). The actions by level: read (detail, builder, versions, preview, diff, the test's own groups, assign) for Can use; also autosave, questions and groups, restore as draft, make default and publish for Can edit; delete, archive and restore, duplicate by reference, delete a version and share for the owner and `scope.all` only. A Can-edit publish is recorded as the publisher's (`publishedBy`) and tells the owner. A revoked grant leaves every read that starts from an assignment working (monitor, grading, results, export, item analysis, the student's result), because an assignment reaches its version through its own scope. An AI operation answers a reader's shared test or question as missing. `transferUserContent` moves question sets with the questions (`moved.questionSets`) and deletes the grants whose grantee now owns what they name; `AdminUserDetail.ownedContent` names no set (O-R7.13).

**Sharing in R10.** `word_list` and `course` join the kinds of a grant. A grant on a course also lets the recipient read and assign what its published lessons use: its word lists, its files and the published versions of its tests. A test's draft stays a 404 through a course, and a write to a test or a list still needs a grant on it. Ending the grant changes no class that has the course. A copied course holds the drafts of its tests, so a copied test lesson is a draft until its test is published.

**The practice reminder (R10).** `practice.reminder` is an item in the student's app, with no email: from 19:00 in their time zone, when one of their classes has a list with the reminder on, the student keeps the switch on, words are due and none was graded that day. It is written when the student reads their notifications, and not by the scheduler, since the count is of that moment. Since v1.1 it is also written when a unit of a course given to one of their classes opened that day, and names it (`unitCount`, `unitName`).

**Messages (R7, F2).** A direct thread is addressed by its counterpart (`students/{studentId}` for staff, `teachers/{teacherId}` for a student, `colleagues/{colleagueId}` between two staff members, F2) and has no id of its own; its row is created by the first post. Since F2 a staff member may read a thread with a student they have a thread with, or with any account that passes the student predicate and is not anonymised, and write to one while it is enabled (`messaging-peer`); teaching the student, a tie and having created the account no longer decide it, `scope.all` plays no part, and anyone else (a disabled account or a staff account with no thread, an anonymised account, the caller) answers as a missing id. Naming a student opens the caller's own thread with them, never another staff member's, the Admin's included (D17). `StudentRow.canMessage` and `ClassMember.canMessage` give the same answer per row, true for every enabled student. `otherClassNames` on a staff thread row, its peer and a recipient names the student's current classes that are not archived and that the caller does not teach, never an id. A student may write first only to the teacher of a class they are in now that is not archived, and replies in any thread a staff member started. A thread that exists stays readable and open to both after the student leaves the class. A colleague (`messaging-colleague`) is a staff member the caller has a thread with, or any enabled account that opens the teacher workspace (`limits.TeacherRole`) and is not a student, an anonymised account or the caller; an account that opens only the Admin console is not one. A colleague thread is one per pair, readable by its two members only, with no attempt cards and no "Seen by"; a post needs the colleague enabled and still in the workspace, else `409 MESSAGING_NOT_ALLOWED`, and a colleague who left the workspace while enabled reads `disabled: false` with `canPost: false`. `listColleagueThreads` answers under `threads` and `getColleagueThread` under `messages`, as R7's list and thread do, not `items`: a thread is in both members' lists, so neither declares `x-resource-list`. The client merges the two lists in All. `listMessageRecipients` (the picker) lists the students a post would reach, or the colleagues, by name then id, with at most one students' filter; its cursor names a row and reads it again only while the audience lists it. A colleague row and a colleague's thread carry the name, the photo, `roleName` and `roleBuiltinKey` (so a built-in role is shown by its localised name, as `CurrentUserRole`'s is) and `disabled`; never an email, which is narrower than `searchTeacherDirectory`. The recipients finder and the colleague list and thread are limited to 60 reads a minute per user, and colleague posts to 30 a minute and 500 a day of their own. A class channel is readable by anyone whose class scope reaches the class and by its current members; only `postClassAnnouncement` posts there. Pages are keyset by message id (`before` for older, `after` for the poll, never both), returned oldest first; `latestId` is the thread's newest message whatever the page. A post locks its thread before its id is made, so a thread's ids follow commit order. A student's answers are their own schemas (`StudentMessage`, `MessageSender`): no `side`, `seenBy`, `contextEvents`, member count or email, which the web's and the API's contract tests assert. `StaffDirectThread.contextEvents` are the student's flagged attempts on assignments whose papers the reader sees, from 24 hours before the thread's first message. A file is named by the post that sends it (`attachmentId`, a file the sender uploaded and nobody has sent); its type comes from its content, a Word file with macros is refused, and an image over 10000 × 10000 pixels is refused before decoding. Either member of a colleague thread attaches a file as a staff member does in a student's thread; the staff download decides by the thread's kind, and the student download never opens a colleague thread's file. A colleague's message rings the other member as `message.received` (`msg:{conversation}`, target `colleagueId`) and emails them under the same switch, wait and dedupe, naming no class and linking to `/teacher/messages/colleagues/{colleagueId}`. Nothing in messaging writes an audit row. The data export's `messages_summary.csv` holds counts and dates per conversation (`staff_id`, `student_id` for a direct thread, `class_id` for a channel, and, appended at the end of the row since F2, `colleague_a_id` and `colleague_b_id` for a colleague thread), never a message. D16's anonymisation deletes an account's direct and colleague threads.

The teacher's lists return `{ items, page, pageSize, total }` with the list's own facets, and are offset-paginated by `page` and `limit` so a client can draw numbered pages (O-20 overrides §13.8's keyset rule for them); `GET /me/notifications` returns `{ items, nextBefore }` (keyset). Student payloads never include `isCorrect`, `sampleAnswer`, `acceptedAnswers`, or `transcript` (the last only per `showTranscriptAfterSubmit`, on the result endpoint).

---

_Section of [Quizzivy — Frontend Portal & Data Model Specification](Spec-v0-3) · [Previous](Spec-14-Testing-and-Definition-of-Done) · [Next](Spec-16-How-It-Was-Delivered)_


---
<sub>Generated from [`docs/quizzivy-spec-v0.3.md`](https://github.com/Quizzivy/docs/blob/develop/docs/quizzivy-spec-v0.3.md) in Quizzivy/docs. Edit that file in its repository; changes made on this page are overwritten.</sub>
<!-- generated by scripts/wiki/build.py; edit the source file in the repository -->
